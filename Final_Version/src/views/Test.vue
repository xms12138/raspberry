<template>
  <div class="map-page">
    <nav>
      <div class="logo">ECOVISION MATCH TEST</div>
      <ul class="nav-links">
        <li><router-link to="/">BACK TO MAIN</router-link></li>
      </ul>
    </nav>

    <div class="main-container">
      <div class="page-header">
        <h1 class="page-title">3D Road Visualization & Map Matching</h1>
        <p class="page-subtitle">
          Draw busiest streets, snap to real roads, and see them in 3D style!
        </p>
      </div>

      <div class="map-container-wrapper">
        <div ref="mapContainer" class="map-container"></div>

        <div class="overlay-box">
          <div>🖊 左上角线段工具：沿着目标道路点几个节点，双击结束。</div>
          <div>🗑 删除工具：修改错误的线。</div>
          <button class="btn" @click="onSnapAndExport" :disabled="snapping">
            {{ snapping ? "Snapping..." : "Snap & Export" }}
          </button>
          <div class="hint">
            完成后在控制台查看
            <code>busiest_streets_snapped.geojson</code> 输出。
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import mapboxgl from "mapbox-gl";
import "mapbox-gl/dist/mapbox-gl.css";
import MapboxDraw from "@mapbox/mapbox-gl-draw";
import "@mapbox/mapbox-gl-draw/dist/mapbox-gl-draw.css";
import { ref, onMounted, onBeforeUnmount } from "vue";

mapboxgl.accessToken = import.meta.env.VITE_MAPBOX_TOKEN;

export default {
  setup() {
    const mapContainer = ref(null);
    const snapping = ref(false);

    let map = null;
    let draw = null;

    const initMap = () => {
      if (map || !mapContainer.value) return;

      map = new mapboxgl.Map({
        container: mapContainer.value,
        style: "mapbox://styles/mapbox/standard",
        center: [-0.1276, 51.5072],
        zoom: 10.2,
        pitch: 60,
        bearing: -20,
        antialias: true,
      });

      map.addControl(new mapboxgl.NavigationControl(), "top-right");

      map.on("load", async () => {
        // 绘制工具
        draw = new MapboxDraw({
          displayControlsDefault: false,
          controls: { line_string: true, trash: true },
        });
        map.addControl(draw, "top-left");

        // 1️⃣ 加载伦敦 33 Borough 边界（深色 + 标签）
        try {
          const resBoroughs = await fetch("/london_boroughs.geojson");
          if (!resBoroughs.ok) {
            console.error("[Boroughs] 加载失败:", resBoroughs.status);
          } else {
            const boroughsGeo = await resBoroughs.json();

            // 分配更深色的调色板
            const palette = [
              "#1d4ed8",
              "#9333ea",
              "#dc2626",
              "#16a34a",
              "#0891b2",
              "#b45309",
              "#7e22ce",
              "#2563eb",
              "#ea580c",
              "#047857",
              "#0f766e",
              "#be185d",
              "#c2410c",
              "#166534",
              "#3b82f6",
              "#6d28d9",
              "#9d174d",
              "#b91c1c",
              "#15803d",
              "#0e7490",
              "#78350f",
              "#312e81",
              "#991b1b",
              "#1e40af",
              "#5b21b6",
              "#9a3412",
              "#14532d",
              "#134e4a",
              "#831843",
              "#7c2d12",
              "#064e3b",
              "#0f172a",
              "#701a75",
            ];

            if (boroughsGeo.features?.length) {
              boroughsGeo.features.forEach((f, i) => {
                f.properties = f.properties || {};
                f.properties._color = palette[i % palette.length];
                // 优先选择 name/NAME/borough 字段作为显示名
                f.properties._label =
                  f.properties.name ||
                  f.properties.NAME ||
                  f.properties.borough ||
                  `Area ${i + 1}`;
              });
            }

            if (!map.getSource("london-boroughs")) {
              map.addSource("london-boroughs", {
                type: "geojson",
                data: boroughsGeo,
              });
            }

            // 填充层：更深一点的透明度
            if (!map.getLayer("london-boroughs-fill")) {
              map.addLayer({
                id: "london-boroughs-fill",
                type: "fill",
                source: "london-boroughs",
                paint: {
                  "fill-color": ["get", "_color"],
                  "fill-opacity": 0.35,
                },
              });
            }

            // 边界线层：更粗更亮
            if (!map.getLayer("london-boroughs-outline")) {
              map.addLayer({
                id: "london-boroughs-outline",
                type: "line",
                source: "london-boroughs",
                layout: {
                  "line-cap": "round",
                  "line-join": "round",
                },
                paint: {
                  "line-color": ["get", "_color"],
                  "line-width": 2.2,
                  "line-opacity": 0.95,
                },
              });
            }

            // 名称标签层
            if (!map.getLayer("london-boroughs-label")) {
              map.addLayer({
                id: "london-boroughs-label",
                type: "symbol",
                source: "london-boroughs",
                layout: {
                  "text-field": ["get", "_label"],
                  "text-font": ["Open Sans Bold", "Arial Unicode MS Bold"],
                  "text-size": 12,
                  "text-offset": [0, 0],
                  "text-anchor": "center",
                },
                paint: {
                  "text-color": "#f1f5f9",
                  "text-halo-color": "#020817",
                  "text-halo-width": 1.2,
                },
              });
            }
          }
        } catch (e) {
          console.error("[Boroughs] 加载出错:", e);
        }

        // 2️⃣ 加载已有 busiest_streets（如果有）
        try {
          const res = await fetch("/busiest_streets.geojson");
          if (res.ok) {
            const geo = await res.json();
            if (!map.getSource("busiest-streets")) {
              map.addSource("busiest-streets", {
                type: "geojson",
                data: geo,
              });
            }
            if (!map.getLayer("busiest-streets-line")) {
              map.addLayer({
                id: "busiest-streets-line",
                type: "line",
                source: "busiest-streets",
                layout: {
                  "line-cap": "round",
                  "line-join": "round",
                },
                paint: {
                  "line-color": "#ff3b30",
                  "line-width": 8,
                  "line-blur": 2,
                  "line-opacity": 0.95,
                  "line-offset": 1.5,
                  "line-translate": [0, -1.5],
                },
              });
            }
          }
        } catch (e) {
          console.warn("[Busiest] No existing busiest_streets.geojson");
        }

        window._matchMap = map;
        window._draw = draw;
      });
    };

    // Map Matching
    const matchLineString = async (coords) => {
      const maxPoints = 100;
      let pts = coords;
      if (coords.length > maxPoints) {
        const step = Math.ceil(coords.length / maxPoints);
        pts = coords.filter((_, i) => i % step === 0);
        const last = coords[coords.length - 1];
        const lastPts = pts[pts.length - 1];
        if (lastPts[0] !== last[0] || lastPts[1] !== last[1]) {
          pts.push(last);
        }
      }

      const coordStr = pts.map((c) => `${c[0]},${c[1]}`).join(";");
      const url =
        `https://api.mapbox.com/matching/v5/mapbox/driving/` +
        coordStr +
        `?geometries=geojson&overview=full&access_token=${mapboxgl.accessToken}`;

      const res = await fetch(url);
      const data = await res.json();
      if (!data.matchings || !data.matchings.length)
        throw new Error("No matchings returned");
      return data.matchings[0].geometry;
    };

    // Snap & Export
    const onSnapAndExport = async () => {
      if (!draw) return;
      const all = draw.getAll();
      if (!all.features || !all.features.length) {
        alert("请先画几条线再导出");
        return;
      }

      snapping.value = true;
      const snapped = [];
      for (const f of all.features) {
        if (f.geometry?.type === "LineString") {
          try {
            const snappedGeom = await matchLineString(f.geometry.coordinates);
            snapped.push({
              type: "Feature",
              properties: f.properties || {},
              geometry: snappedGeom,
            });
          } catch (e) {
            console.error("Snap failed:", e);
          }
        }
      }
      snapping.value = false;

      const out = { type: "FeatureCollection", features: snapped };
      console.log(
        "✅ Snapped GeoJSON (save as busiest_streets.geojson):",
        JSON.stringify(out, null, 2)
      );

      alert("贴合完成！控制台已输出 GeoJSON。");

      if (map.getSource("busiest-streets")) {
        map.getSource("busiest-streets").setData(out);
      } else {
        map.addSource("busiest-streets", { type: "geojson", data: out });
      }

      if (!map.getLayer("busiest-streets-line")) {
        map.addLayer({
          id: "busiest-streets-line",
          type: "line",
          source: "busiest-streets",
          layout: { "line-cap": "round", "line-join": "round" },
          paint: {
            "line-color": "#ff3b30",
            "line-width": 8,
            "line-blur": 2,
            "line-opacity": 0.95,
            "line-offset": 1.5,
            "line-translate": [0, -1.5],
          },
        });
      }
    };

    onMounted(initMap);
    onBeforeUnmount(() => {
      if (map) map.remove();
    });

    return { mapContainer, snapping, onSnapAndExport };
  },
};
</script>

<style scoped>
.map-page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background: #020817;
  color: #e5e7eb;
}

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 32px;
  background: #020817;
}

.logo {
  font-weight: 700;
  letter-spacing: 1px;
}

.nav-links {
  display: flex;
  gap: 16px;
  list-style: none;
}

.nav-links a {
  color: #9ca3af;
  text-decoration: none;
}

.main-container {
  padding: 16px 32px;
}

.page-header {
  text-align: center;
}

.page-title {
  color: #a855f7;
  font-size: 24px;
  font-weight: 700;
  margin: 0;
}

.page-subtitle {
  font-size: 13px;
  color: #9ca3af;
  margin-top: 4px;
}

.map-container-wrapper {
  position: relative;
  height: 500px;
  margin-top: 18px;
  border-radius: 14px;
  overflow: hidden;
  border: 2px solid #a855f7;
  box-shadow: 0 14px 32px rgba(148, 27, 255, 0.35);
}

.map-container {
  width: 100%;
  height: 100%;
}

.overlay-box {
  position: absolute;
  left: 16px;
  bottom: 16px;
  padding: 10px 12px;
  border-radius: 10px;
  background: rgba(2, 8, 23, 0.94);
  border: 1px solid #4c1d95;
  font-size: 12px;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.btn {
  padding: 6px 10px;
  font-size: 12px;
  border-radius: 6px;
  border: none;
  cursor: pointer;
  background: linear-gradient(90deg, #9333ea, #a855f7);
  color: #fff;
  font-weight: 600;
}

.btn:disabled {
  opacity: 0.6;
  cursor: default;
}

.hint {
  font-size: 11px;
  color: #9ca3af;
}
</style>
