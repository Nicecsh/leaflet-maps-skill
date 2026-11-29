---
name: leaflet-maps
description: 用 Leaflet 生成可交互行程地图：底图可切换（OSM/ArcGIS 街道/ArcGIS 地形/深色/Mapy 户外）、Nominatim 地理编码、OSRM 真实路线、Overpass 查 POI，输出独立 HTML。
license: MIT
version: 1.1.0
---

# Leaflet 行程地图

给用户做可交互的行程/路线地图：一个独立 HTML 文件，浏览器打开就能缩放、点标记看说明。

## 何时使用

- 用户要一张行程地图、路线图、点位图（旅游、探店、跑步、骑行等）。
- 用户说"地图"、"路线"、"行程"并希望在图上直接看。

## 数据来源（只用 OSM 生态，不编造坐标）

1. **地理编码**：Nominatim `https://nominatim.openstreetmap.org/search?q=<地名>&format=json&limit=1`，请求头带 `User-Agent: HermesAgent/1.0`。返回的 lat/lon 即坐标。查不到就换写法（加区县/路名），不要猜坐标。
2. **真实道路路线**：OSRM `https://router.project-osrm.org/route/v1/driving/<lon>,<lat>;<lon>,<lat>?overview=full&geometries=geojson`，返回 GeoJSON 画 polyline。步行用 `foot`，骑行用 `bike`。
3. **POI**：Overpass API `https://overpass-api.de/api/interpreter`，按名或按类查。
4. **底图**：模板自带切换器（右上角图层控件），默认 OSM 标准瓦片 `https://tile.openstreetmap.org/{z}/{x}/{y}.png`。另有 ArcGIS 街道、ArcGIS 地形、深色（CARTO）、Mapy 户外四种可选，见下节“底图切换器”。所有底图都必须保留各自的 attribution。

## 底图切换器

模板右上角有图层控件，用户点一下就能换底图；URL hash 可预选，如 `map.html#basemap=arcgis-topo`。

- **OSM 标准**（默认）：通用，加载稳，国内细节一般。
- **ArcGIS 街道**：`World_Street_Map` 瓦片，无 key 可用，样式比 OSM 精致，城市行程首选。
- **ArcGIS 地形**：`World_Topo_Map` 瓦片，无 key 可用，带等高线与地形晕渲，适合山地、徒步。
- **深色**：CARTO `dark_all`，夜间、截图好看。
- **Mapy 户外**：需 Mapy.com API key，mapset=outdoor，等高线、步道、骑行道俱全。瓦片地址：`https://api.mapy.com/v1/maptiles/outdoor/256/{z}/{x}/{y}?apikey=KEY`。当前 Hermes 优先用本机 `~/.config/mapy/api_key`（0600；不要打印内容）；Muse 的 `custom.mapy` 是独立连接器，不推断 Hermes 能访问它。需要录入时，Discord 普通消息和澄清表单都不是秘密输入；本机已具备 `~/.hermes/scripts/mapy-key-card.py`，只可经 Tailscale Serve 前台、同账号、限时单次使用，不开 Funnel。展示给用户前验证精确链接及失效条件；提交后只查文件权限和用 Mapy `X-MAPY-API-KEY` 请求头验证户外瓦片，不回显内容。如果把密钥嵌入 HTML，任何获得该文件的人都能读取它；禁止公开分享含密钥的文件，不要仅因预览链接私有就认为文件不含秘密。模板用 `{{MAPY_KEY}}` 占位，生成时读本机 `~/.config/mapy/api_key` 去掉首尾空白后替换；文件不存在就保留占位符，图层自动隐藏。

选底图只看用途：城市行程用 ArcGIS 街道，山地徒步用 ArcGIS 地形或 Mapy 户外，夜间/截图用深色，默认 OSM 兜底。

不走 Tailscale 时，按用户要求选 [在线 HTTPS 卡片](references/mapy-online-card.md) 或 [离线密文卡片](references/mapy-offline-card.md)。在线链接仅私信给当前请求者；Discord 不接收原始密钥。

## 生成步骤

1. 确定全部点位坐标（Nominatim）。
2. 需要路线时用 OSRM 拿真实路线几何；不需要时用直线 polyline，并在 popup 里注明"示意连线，非实际道路"。
3. 复制 `map-template.html` 为输出文件，按占位符填入标题、中心点、缩放、标记、路线。
4. 默认用 CDN 引用 Leaflet 1.9.4（unpkg）；用户要求离线时，把本 skill 的 `vendor/` 目录随 HTML 一起发，改成相对路径引用。
5. 输出到 `~/.hermes/workspace/maps/<名字>.html`，通过 file-delivery 发给用户。

## 私有浏览器预览（本机）

用户要在浏览器直接打开时，用 `~/.local/bin/hermes-publish-download <HTML绝对路径>` 发布指定文件，把返回 URL 路径的 `/download/` 换成 `/preview/`，保留主机、token 和文件名。`/download/` 与 Discord 附件以 attachment 下发，不能当预览。`/preview/` 复用同一个导出文件、约一天的保留期及 Tailscale 账号检查；只允许 `.html`，以隔离沙箱渲染，CSP 仅放行当前模板用的 unpkg Leaflet 1.9.4 与 OSM 瓦片。不开放 Funnel、不向导出目录复制整棵工作区。

发链接前验证预览 `200`、`Content-Type: text/html`、`Content-Disposition: inline`，并比较回读与源文件字节。仅 HTTP 检查不能证明底图显示：若浏览器可用，验证画布/瓦片实际渲染、弹窗、路线和控制台。服务器若不解析自己的 MagicDNS 名，可用 `curl --resolve <完整主机名>:8765:$(tailscale ip -4)` 走真实 Serve；不要把用户链接改成 IP。浏览器测试可通过仅回环、只转发该预览 URL 并保留生产 CSP 的临时转发器回读，完成后关闭。提醒同一 Tailscale 账号设备联网后打开。

## 不走 Tailscale 的临时预览

用户明确要普通网页链接、地图已确认只含可分享内容、且没有现成授权预览域名时，可用 Cloudflare Quick Tunnel 提供限时 HTTPS。只用官方发行二进制，校验 GitHub Release 的 SHA-256；不要把工作区或现有私有下载服务作为源站。启动只读内存中的目标 HTML、绑定 `127.0.0.1` 的单文件 HTTP 服务：仅高熵路径可 GET/HEAD，其他路径 404，并发送 `inline`、`no-store`、`noindex`、`no-referrer` 和禁同源的 CSP 沙箱；以有明确 `RuntimeMaxSec` 的用户 transient systemd unit 同时管理源站和隧道，避免后台进程留存。外部 HTTPS 读取要逐字节匹配最新版并检查错误路径返回 404。说明链接持有者可访问、有效期有限；仅需下载时直接用 Discord 附件，不必开隧道。

## 客户端底图不可达时

内置 Leaflet 的 JS、CSS 和图标只能解决 CDN 依赖，不能让在线瓦片离线。要交付自带底图的单 HTML，从 OpenFreeMap 的当前 TileJSON 获取少量覆盖行程的 OpenMapTiles 矢量瓦片，按其离线条款控制用量和并发（见 <https://openfreemap.org/tos/>），发送独立应用 User-Agent。用 `mapbox-vector-tile` 以 `y_coord_down=True` 解码，按瓦片包络裁剪，Web Mercator 反算经纬度；保留道路、水体等必要图层，按样式聚合成 GeoJSON 并内嵌到 `L.canvas` 渲染的底图 pane。内联 `vendor` 的 JS/CSS 和 `data:` 图标，确保页面无外部资源请求，保留 OpenStreetMap、OpenMapTiles 和 OpenFreeMap 署名，明确内置底图覆盖范围。不要提前下载、归档或离线打包 `tile.openstreetmap.org` 标准栅格瓦片。用 Chromium 检查非空底图像素、标记与路线，并区分服务器可复测结果与用户端未验证原因。

## 模板约定

- Leaflet 坐标顺序是 `[纬度, 经度]`。
- 每个标记都要有 popup：名称 + 时间/顺序 + 一句话说明。
- 路线用 polyline，颜色 #3388ff，权重 4。
- 生成后 `map.fitBounds()` 让全部点位可见。
- 改样式只改用户指定的 HTML。先检查实际文件是否已有内嵌底图；保留原始坐标、线路几何和署名，不要用在线模板覆盖离线版。
- 给多站路线分色、加方向箭头时，优先按路由返回的路段边界切分；若已有单条有序折线且边界已丢失，先核对中途站附近的最近路点再分段。将箭头按屏幕像素间距沿折线布置，用投影后局部线段的切向旋转；缩放后重算。往返重合处可将两段各自向行进方向右侧微移几像素，保持端点和原始几何不变，箭头跟随绘制线，避免颜色互相遮盖。用浏览器检查桌面/窄屏的标签、弹窗及箭头朝向。

## 本地 Leaflet 文件

本 skill 的 `vendor/` 里有 Leaflet 1.9.4 的完整 dist（leaflet.js、leaflet.css、images/），供离线场景使用。
