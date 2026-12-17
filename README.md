# ASTRA ｜ 臺灣公路計時賽

**[開始遊戲](https://captain-balung.github.io/3d-racing/)**　·　[下載離線版](https://github.com/captain-balung/3d-racing/raw/refs/heads/main/index.html)

選一條路線直接出發，也可以在選車畫面換線。

| 路線 | 全程 | 沿途地標與路段 |
|---|---:|---|
| [北海岸山線](https://captain-balung.github.io/3d-racing/#coast) | 21.987 公里 | 國立臺北藝術大學東側 → 復興崗 → 小坪頂 → 101 縣道 → 北 7 大湖路 → 三芝淺水灣 |
| [北市大雙校區](https://captain-balung.github.io/3d-racing/#campus) | 10.437 公里 | 博愛校區 → 總統府前 → 臺北車站西側 → 承德橋 → 劍潭 → 天母校區 |
| [凱道景觀線](https://captain-balung.github.io/3d-racing/#scenic) | 10.936 公里 | 博愛校區 → 總統府前右轉 → 凱達格蘭大道 → 景福門 → 中山橋、圓山大飯店一帶 → 天母校區 |

兩條市區線都從臺北市立大學博愛校區愛國西路校門外出發，終點在忠誠路二段 207 巷的天母校區地下停車場入口前。雙校區線依靜態汽車路網選最短距離，景觀線多約 500 公尺。

## 第一次試駕

選 Subaru BRZ、Porsche 911 Carrera 或 BMW M2，按「沿線巡覽」自動行駛，拖曳進度條探索路段，再按 W 接手。市區線另可按「看總統府」直接巡覽府前。巡覽與途中接手都不計時。

想拚成績就按「開始計時賽」。點「選擇賽段」可以更換起點，例如從復興崗、小坪頂、北新路或大湖路出發，跑到淺水灣。

| 按鍵 | 操作 |
|---|---|
| W / S 或 ↑ / ↓ | 加速、煞車 |
| A / D 或 ← / → | 轉向 |
| C | 切換視角 |
| Q / E | 手動降檔、升檔 |
| R | 回到路中央，加時 2 秒 |
| Esc | 暫停、開啟所在位置的 Google 街景連結 |

建議使用支援 WebGL 的電腦瀏覽器。若想離線遊玩，下載本專案的 `index.html` 後直接開啟即可。最佳成績保存在自己的瀏覽器中。

## 場景與限制

山線依 850 個地圖節點重建。各線參考道路中心線與數值高程，路口和坡度經過平滑處理。路幅、地標與建築外觀、車輛及聲浪採近似模擬。賽段省略車流、行人與停等紅燈，僅供遊戲，請勿作為導航。Google 街景在另一個分頁開啟，遊戲未使用街景照片作為貼圖。

## 資料與授權

- 臺北市政府工務局公園路燈工程管理處提供[臺北市行道樹及公園樹木分布圖](https://data.taipei/dataset/detail?id=7a49d00c-a5ff-4a6b-be9e-aaa6dc1ff7e8)與[臺北市路燈位置分布圖](https://data.taipei/dataset/detail?id=262e80cf-579c-4bfb-ba73-31621bc84616)，依[政府資料開放授權條款第 1 版](https://data.taipei/rule)使用。遊戲將點位換算到沿線，依車道邊界及密度篩選，僅呈現部分樹木與路燈。
- 天母終點參考[臺北市停車管理工程處停車場資料](https://data.taipei/dataset/detail?id=d5c0656b-5250-4179-a491-c94daa56ef2c)，府前模型參考[總統府建築介紹](https://www.president.gov.tw/Page/91)。

- 路網及建物資料來自 [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)、[OSRM](https://project-osrm.org/)、[Geofabrik](https://download.geofabrik.de/asia/taiwan.html)、[OpenFreeMap](https://openfreemap.org/) 與 [© OpenMapTiles](https://openmaptiles.org/)。OpenStreetMap 衍生資料庫依 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 提供。[下載地理資料與處理說明](OpenData.zip)。
- Mapzen Terrain Tiles (Skadi). Global GMTED2010 and SRTM terrain data courtesy of the U.S. Geological Survey. Global ETOPO1 terrain data courtesy of the U.S. National Oceanic and Atmospheric Administration.
- Three.js r160（MIT）、Barlow Condensed（SIL OFL）。完整授權文字附於遊戲 HTML 內。
