# leaflet-maps-skill

给 AI agent 用的行程地图技能：用 Leaflet 生成可交互的行程/路线地图，一个独立 HTML 文件，浏览器打开就能缩放、点标记看说明。

最初为 [Hermes](https://github.com/NousResearch/hermes) agent 编写，已在 Hermes 上验证通过。

## 能做什么

- 用户报一串地名，生成一张带标记和真实道路路线的行程地图
- 旅游、探店、跑步、骑行等路线图、点位图
- 输出独立 HTML，可直接在浏览器或手机上打开

## 数据来源（只用 OSM 生态，不编造坐标）

| 用途 | 服务 |
|---|---|
| 地理编码 | Nominatim（`nominatim.openstreetmap.org`） |
| 真实道路路线 | OSRM（`router.project-osrm.org`，支持 driving / foot / bike） |
| POI 查询 | Overpass API |
| 底图 | 模板自带切换器：OSM 标准、ArcGIS 街道、ArcGIS 地形、深色（CARTO）、Mapy 户外（需自备 API key，见 SKILL.md），右上角图层控件切换，URL hash 可预选（如 `#basemap=arcgis-topo`），各底图署名见 `map-template.html` |

## 安装（Hermes）

```bash
cp -r leaflet-maps-skill ~/.hermes/skills/maps/leaflet-maps
```

已打开的 Hermes 会话里执行 `/reload-skills` 即可使用，新会话直接可用。

也可以不装 Hermes：直接拿 `map-template.html` 当模板，按占位符填入标题、中心点、标记和路线 GeoJSON 就能用。

## 文件结构

```
leaflet-maps-skill/
├── SKILL.md            # 技能说明：何时使用、数据来源、生成步骤、模板约定
├── map-template.html   # 地图模板（占位符：标题、中心点、缩放、标记、路线）
└── vendor/             # Leaflet 1.9.4 完整 dist，供离线场景使用
    ├── leaflet.js
    ├── leaflet.css
    └── images/
```

默认用 CDN 引用 Leaflet 1.9.4（unpkg）；需要离线时，把 `vendor/` 随 HTML 一起发，改成相对路径引用。

## 已验证的例子

昆明一日：翠湖 → 云南省博物馆新馆 → 海埂大坝，三处标记、OSRM 真实道路路线（28.2 km），无头 Chrome 截图验证渲染正常；底图切换器已验证（OSM 与 ArcGIS 地形两张截图）；Mapy 户外底图已验证（2026-11-29，同一路线截图，key 由本地文件读取填入，不进仓库）。

## 注意事项

- Nominatim 请求必须带 `User-Agent` 请求头，并遵守其用量政策
- 底图必须保留 OpenStreetMap 署名
- 离线打包底图时不要批量下载 `tile.openstreetmap.org` 的栅格瓦片（违反用量政策），详见 `SKILL.md` 的离线底图一节

## 许可

- 本技能（`SKILL.md`、`map-template.html`）采用 MIT 许可
- `vendor/` 中的 Leaflet 1.9.4 采用 BSD 2-Clause 许可，版权归 Leaflet 作者所有
- 地图数据 © OpenStreetMap contributors
