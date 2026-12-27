# ATC4 HND Route Viewer

羽田机场（RJTT / HND）周边 `.ard` 航路与跑道可视化网页，使用 Leaflet 和 Esri World Imagery。

## Cloudflare Pages 部署
1. 将本文件夹内的文件上传到 GitHub 仓库。
2. Cloudflare Dashboard → Workers & Pages → Create application → Pages → Connect to Git。
3. 选择仓库，Framework preset 选 `None`。
4. Build command 留空，Build output directory 使用项目根目录（通常填 `/`）。
5. 点击 Save and Deploy，部署完成后使用 `*.pages.dev` 网址访问。

## 使用
选择一个或多个 `.ard` 文件；文件在浏览器本地解析，不上传。可载入示例、开关/定位/删除图层，并调整旋转角度。

## 坐标重要说明
当前按 `X, altitude, Z[, heading, name]` 解析 POINT，暂假设 X=东、Z=北、单位米；HEADER 的 x/z 暂按经度/纬度解释。这些是基于样本的工作假设，尚未通过真实航点或跑道端点校准。旋转滑块仅是初步辅助，不能保证地图定位精确。精确使用前还需验证轴方向、比例、旋转和偏移。

地图需联网加载 Leaflet CDN 和 Esri 卫星瓦片。请保留 Esri attribution，并遵守 Esri 服务条款。
