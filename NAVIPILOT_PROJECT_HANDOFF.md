# NaviPilot Taiwan 專案接續資料

更新日期：2026-12-23（Asia/Taipei）。本文件是跨對話的工作索引，不是實車驗證或安全認證。請先核對 GitHub 最新提交與 Actions，不要把此文件的待驗證狀態當成完成。

## 專案位置與交付規則
- Repository: thomas791122-spec/navipilot
- 既有建置分支：latest-snapshot
- 最近已確認的工作基線：4.9.23.21，workflow `.github/workflows/NaviPilot_v492321_Full_Test.yml`，blob 10c01e147cc937c56c4867d0c1f2ffb66ee6addb。
- 本次新版本：4.9.23.22，workflow `.github/workflows/NaviPilot_v492322_Full_Test.yml`。目前正確建置 commit 4d0707f91d3ddd60ab1456470e6c9846bf3efce6，blob ea166f0e3864e386b98d9511c153fd0894d85e73，Actions https://github.com/thomas791122-spec/navipilot/actions/runs/51297504477 （已觸發，結果待查；不要下載較早的 51297238490）。
- 使用者偏好 Android APK（車機），不另做 iOS app；完整功能要沿用，不重做已完成版本。版本、Actions 標題、artifact 名稱、APK 內顯示要一致。新功能另升版本；保留最近可回退版本及被重建步驟引用的舊 workflow，勿任意刪除依賴。
- 原版 ajouatom/openpilot carrot-wip，C4，Hyundai Tucson L 2022 1.6T DCT；使用者希望保留原版 C4，不刷自製 fork。NaviPilot 優先在 APK 顯示／診斷層解決問題。不能根據車友 Kia EV6 的設定直接推斷 Tucson L 支援度。
- 實車控制（轉向、煞車、最低速、跟車）、CAN、C4 參數不由本次功能修改；不能把未經驗證的速限、車道或雷達資料用於控制。先做唯讀 shadow、模擬與安全驗證。
- 工作流程透過 GitHub Actions 重放歷史 source patches 建立 APK；不假設 repo 已存在完整 app/src。修改前 fetch 最新 workflow、確認 SHA，檢查歷史 anchor、版本碼、簽署及測試。保存單一可下載的完整 YML 比只有 patch 可靠。

## 保留的歷史功能與狀況
- 影像／胎壓、原本實景和 3D、TPMS、BSM 左右 OEM 訊號、方向燈、橫直向自適應與懸浮隱藏選單、拖曳分割、螢幕保持、C4 斷線自動退出。
- AI Vision 使用 MediaPipe 0.10.21 CPU、EfficientDet-Lite0 INT8；2026-12-19 v4.9.23.11 白天 964x604→640x401，多數約 1.4–2.2 完成/秒，最新推論 109ms、端到端 170ms；非影像 FPS。機車被判為行人、無距離／車道定位、低光未充分實測。保留未知雷達目標，不可強制改成車或機車。
- OSM 台灣離線速限：v4.9.23.11 匯出 roads 647071、tagged 22173、segments 5657173，常見 matched_road_no_maxspeed、gps_stale、no_nearby_road，導航源 none、CarrotMan inactive；未知不要顯示假速限或套用自動控制。實際交流道、一般道路仍需補資料／驗證道路身份。
- C4 讀取 AutoCurveSpeedLowerLimit=60、AutoCurveSpeedFactor=125、MapTurnSpeedFactor=100 是使用者當次 readback，不應作為其他版本或車型預設。4.9.23.20 已加路線前方轉向提示／Apple Maps 分享、車道和速限 shadow diagnostics。4.9.23.21 改原版 Carrot GET-only health，無導航 session 替換、無 C4 寫入。最低速即時控制是後續獨立研究，不是已實現功能。
- 已知問題：上一份 Log liveTracksFresh=false、rearUnprojected=0、surrounding=0；BSM 有訊號但 capability_not_verified。收到 BSM boolean 不代表有後方雷達個別位置。旧 3D helper 將 x<-12 過濾，負距離只統計不投影（因前向鏡頭幾何）。
- 參考影片：車友 Kia EV6 的 5 秒直式與 11 秒橫式影片，後者看見 Mapbox attribution、車道和多車雷達呈現，前者可能看到正後方兩個模型；未提供實景對照、原始軌跡、車型雷達/線組設定，不能證實距離或資料來源。Library 檔名 FKN-okZesWEnubSHqWs8iCXmQaT3ZCnWcHjzPTMxuyY.mp4 / eBBnaaK-rGIKlPYHTsHyMLnXMQMWWCpoBy8H-ca5p5M.mp4。舊 log 無 GPS、目的地、影像，不寫 C4。

## 4.9.23.22 變更與注意事項
- 設定選單「360° 雷達／Mapbox 3D」可開啟獨立本機環車圖；保留原先實景、3D、離線地圖及導航。
- 透過既有 CarrotDriveDataActivity 獨立唯讀資料訂閱，關閉／逾時釋放，不需先打開舊 3D；直接在原有 C4 WebView 中以唯讀 exporter 擷取 raw liveTracks，避免 null→0；900ms 新鮮度、保留 -100 到 +130 m 有效 x、左右±25m；同雷達來源＋ID 重複去除，不會以空間鄰近直接合併兩個車輛。顯示通用雷達標記而非未經驗證車種／方向；本機畫面兩軸同一公尺尺度。使用來源既有方向設定，左右仍待實車確認。
- 本機車道取 C4 modelV2 有效前向線／路徑；無資料不虛構後方車道。C4 校正／模型座標尚需確認，車身尺寸目前是示意。並未新增 on-road 自動訓練。
- Mapbox 選用：獨立 WebView 不帶 C4 JavaScript interface，公開 pk. 金鑰於車機自行輸入、留本機；無金鑰使用本機。網路／WebGL／金鑰錯誤會回本機；線上 Mapbox 程式會得到 GPS 及唯讀顯示資料，先同意；不將座標、金鑰、目的地寫入診斷。Mapbox GL JS v3.37.0，Mapbox Standard style、地理公尺換算 GeoJSON layers；既有導航 250m 鄰近路段和轉向提示唯讀、未替換路徑服務。停車或 GPS/航向精度不符不疊加雷達／車道。
- 新增報告 05 環車雷達最近一次觀測（歷史）包含 tracksFresh、targets、rear、corner、raw、modelFresh、mode、lease、orientation；不代表全速率記錄或車輛能力驗證。沒有角雷達資料時不生成假車。
- 已通過本機 Node 兩組測試：signed rear coordinates, two distinct targets, equal meter conversion, expired/invalid rejection；raw null validation, source+ID duplicate, explicit sign. YML parsing/all Bash syntax、既有步驟不變、版本一致。真正 Android build 及 APK artifact 請以 Actions 為準；Mapbox WebGL、網路、車機渲染、C4 liveTracks 是否實際發布、真實正後方感測能力仍須驗證。
- Mapbox 官方： https://docs.mapbox.com/mapbox-gl-js/guides/get-started/use-with-cdn/ 、 https://docs.mapbox.com/mapbox-gl-js/guides/pricing/ 。金鑰與付費由使用者自行決定，不能預設無限制免費；GitHub 不存金鑰。
- 原版角雷達說明：https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/radar.md 。有 EnableCornerRadar 不代表車型/線組可取得，不能因顯示需求自行修改該設定。

## 下一次對話的接續步驟
1. 使用這份 GitHub 檔案作為專案入口；讀 latest-snapshot 中的最新 workflow 與 Actions 最新 run 結果，不直接套用舊版。
2. 完整保留歷史功能；先檢查使用者目前實際安裝版本及日誌。若 v22 建置失敗，修 build 後再給新版本；上路前停車確認顯示、GPS、金鑰與離線回退。
3. 若取得測試 Log，先核對真實 liveTracks 是否更新、有無 corner source、負 x、兩個獨立目標、方向左右與實景一致；必要時只讀原版 C4 可公開資料。不能把兩個 BSM boolean 畫成兩台車。
4. 再改善比例、校正和影像分類；不將未驗證資料接入車控。持續更新本文件：版本、工作流、最新 run URL/結果、已完成/未完成、實測證據、待驗證與回退方案。

## 4.9.23.23 — 原版 Carrot Mapbox 優先（2026-12-23）
- 最新 workflow: `.github/workflows/NaviPilot_v492323_Full_Test.yml`，commit e51aed5d0f2b9db7f87ee579fa6e9eb97312389e，blob 7e4c52f52a9ae97028aaf988241dbe10e7088788，Actions https://github.com/thomas791122-spec/navipilot/actions/runs/51318128165。
- 4.9.23.22 原正式 run 51297504477 已確認 failure；失敗在新增 patch 的 JavaScript dollar-sign 檢查，未產出可用 APK。4.9.23.23 從已核對的 v21 基底重建，替換原本 v22 的單一新功能步驟；歷史步驟與既有功能不刪除。
- 原版 carrot-wip 官方設定：Carrot Web → Settings → Network → Mapbox，Public Token（pk.）一組即可；Tools → Nav Map 選擇目的地。官方文件 https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/settings.md 、預覽服務 https://github.com/ajouatom/openpilot/blob/carrot-wip/openpilot/selfdrive/carrot/server/features/navigation.py 、原版預覽 UI https://github.com/ajouatom/openpilot/blob/carrot-wip/openpilot/selfdrive/carrot/web/src/features/drive/contents/mapbox/content.js 。
- 環車視圖新增優先選項「原版 C4 Mapbox ＋ 360° 雷達（建議）」，只向已驗證同一 LAN C4 的 http:7000/api/navigation/map.png 送 GET，保持 native PNG 比例 FIT_CENTER，與本機公尺雷達圖分開並排／上下呈現，不對未取得地理座標做虛假配準。HTTP 204 及 X-Nav-Map-Status 顯示等路線、GPS、offroad 等；逾時隱藏原地圖，仍可用本機雷達。不擷取或複製 C4 Token，不呼叫 destination POST/DELETE、不啟動另一導航 session、不調整車控。原版地圖服務會在收到 GET 時提出地圖渲染需求，仍可能發生原版 Mapbox API 用量；APK 獨立 Mapbox 選用模式及金鑰保留但不自動啟動，離線、本機 360° 也保留。
- 已確認本機 Node 雷達與座標測試、YML/Bash 語法、舊步驟保存，GitHub blob 回讀一致；GitHub Actions 51318128165 已完成 success：v23 source patch、Android 正式簽署 APK 編譯、原版 Carrot health protocol/privacy unit tests 與上傳均成功。實車／C4 預覽介面相容性仍待驗證。下載： https://github.com/thomas791122-spec/navipilot/actions/runs/51318128165/artifacts/17657066565 （NaviPilot-Taiwan-v492323-Full-Test-signed，125228823 bytes，期限 2027-01-06 19:17 台灣時間）。

## 4.9.23.24 — 原版付費 Mapbox 導航整合測試版（2026-12-23）
- 最新 workflow: `.github/workflows/NaviPilot_v492324_Mapbox_Full_Test.yml`；正確 commit e2f1d070595d6fd42a3920d8ecdd6528f1900072、blob 89c86f920aaf33531adb4a08a8db76ecee3979c0。前一個同版中間 commit b2536c427332dbcf7cded087887ffc8500a745b9 已被修正，勿將它當成新版交付。
- 從成功 v23 全部建置步驟增量新增：選單「原版 Mapbox 導航・付費」、導航來源切換、360°/原版圖內目的地按鈕；APK 預設付費原版模式。Google/Apple 分享及手動選點接入原版目的地確認；名稱使用原版 C4 Mapbox 搜尋。既有獨立 OSRM／離線資料庫仍可選。金鑰在 C4 原版 Web Settings → Network 設定一次，搜尋與路線可能計費。
- 依原版 carrot-wip 最新 navigation.py 實作 GET /api/navigation/destination、GET /api/navigation/search、確認後 POST destination、確認後 DELETE destination。僅私有 IPv4 LAN HTTP 7000、無 redirect、單次請求不自行重送；POST 後 GET readback 核對座標，通過才清除獨立路線。C4 原版目前將目的地置於 RAM，行程結束／重啟可能清除；不用 APK 偽造 Navi v2 session。只操作目的地，不改車控、最低速、ATC/NOO 參數。外部導航可能優先；實際 ATC/NOO、減速與車型支援仍待確認。
- 保留 v23 原版 PNG 比例、環車雷達、AI、TPMS、BSM、車道、獨立地圖及診斷。匯出新增第 06 節，不含目的地、座標、金鑰；key_configured 不代表金鑰有效，map_ready 不代表 NOO 或控制啟動。舊 C4 若沒有同 API，切回原有獨立導航或原版 Web 操作。
- 已通過本機 YAML／Bash/Python 語法、既有步驟保留及 GitHub blob SHA 核對；Android 編譯、新增 Kotlin protocol/privacy unit tests、簽章／版本／AI 與離線 DB assets 檢核、APK 和獨立 DB artifact 上傳全部通過。正確 run：https://github.com/thomas791122-spec/navipilot/actions/runs/51355310943 （success）；不要下載舊 run 51355137060。下載 APK 壓縮包：https://github.com/thomas791122-spec/navipilot/actions/runs/51355310943/artifacts/17672507285 （125243617 bytes，2027-01-06 22:27 台灣時間到期）。v23 是已成功的回退版本。實車驗證不可省略。

## 4.9.23.27 — Tony 版 Formosa 座艙作為主畫面（2026-12-26）
- workflow `.github/workflows/NaviPilot_v492327_Formosa_Main_Test.yml`，由 v24 的步驟重建，最後一步加入本版；取代 4.9.23.26（同日、獨立 Activity 的初版，建置成功、未實車驗證）的做法，不需要先套 26。未包含 4.9.23.25「保留分享目的地」修正（該檔未進 repo）。
- 需要 C4 為 `TonyBinheWu/sunnypilot` carrot-wip（以 79bbc5e 的 `/cockpit` 介面 23 為準）；原版 carrot-wip 沒有 `/cockpit`，會顯示說明並可返回傳統畫面。
- `NpCockpit492327.kt`：座艙網頁疊在 `TaiwanDashActivity` 上，Activity 留在前景，GPS、語音、地圖分享與 C4 斷線計時照常運作。只允許私有 IPv4、埠 7000。座艙開啟時原 Carrot WebView 為 about:blank，因此 AI 辨識與本機 360° 雷達要回傳統畫面使用。
- `assets/np_cockpit_signs27.js`：在座艙頁加入 3D／鏡頭與地圖並排、可拖曳比例、左右對調、胎壓、盲點提示、未知速限隱藏，以及設定內的 NaviPilot 分頁。只讀取頁面已收到的資料，不新增連線、不寫 C4 參數。分頁按鈕以 `navipilot://名稱` 交給 App，僅接受座艙主頁的實際點按。
- 導航目的地沿用 v24 的確認流程與 `/api/navigation/destination`，座艙地圖讀同一目的地。
- 開啟 App 預設進座艙，可在「設定 → NaviPilot → 開啟 App 時顯示」改回傳統畫面。
- GitHub 拒絕超過 512 KB 的 workflow（26 的第一次提交因此失敗）。27 將 9 個舊步驟改為 gzip+base64 存放，內容以 SHA-256 核對、文字不變。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/51932468119 已 success：編譯、單元測試、簽章／版本／AI 與離線 DB 檢核、artifact 上傳全部通過；簽章憑證與 v24 相同。
- 已驗證：本機重放全部步驟、單元測試、以 Tony 原始網頁和模擬車況測試版面。待驗證：Android 車機顯示與觸控、C4 鏡頭串流交接、實車胎壓與盲點資料、長時間執行的記憶體與溫度。

## 4.9.23.28 — 配合 Tony 12/27 新座艙、修正畫面消失、Google 地點接上 C4 導航（2026-12-27）
- workflow `.github/workflows/NaviPilot_v492328_Formosa_Navi_Test.yml`，同樣由 v24 的步驟重建，取代 27 的最後一步。類別名稱與偏好鍵沿用 27（`NpCockpit492327`、`np_cockpit_auto_27`、`np_cockpit_state_27`），舊設定會保留。
- C4 端：Tony 在 2026-12-27 重寫座艙網頁與導航（carrot-wip `0d248e3`，以 `a992480` 測試）。他的 APK 原始碼仍為 0.8.7／versionCode 23。27 的外掛是依 `79bbc5e` 寫的。28 兩種頁面都支援。
- 找到的「畫面消失又出現」來源與修正（未能在車上重現，無法確定使用者遇到的是哪一個）：
  1. Activity 未宣告 `uiMode`、`density`、`fontScale`、`screenLayout`、`keyboard` 等，車機切換日夜模式時會整個重建 → 已加入 `configChanges`。
  2. Activity 為 standard，從 Google 地圖分享會再開一個 NaviPilot → 改為 `singleTask`。
  3. 所有 WebView 共用一個 renderer，只有座艙處理 `onRenderProcessGone`，其他未處理時 Android 會關閉 App → 全部處理並自動重建；10 分鐘內 3 次則先回傳統畫面。
  4. 27 在鏡頭畫面並排地圖，點影像時地圖會消失 → 鏡頭／實況不再分割，完全照 Tony 原樣。3D 與地圖並排、可拖曳比例保留。
- 診斷 Log 新增 `ACTIVITY_RECREATED`、`CONFIG_CHANGED`、`WEB_RENDERER_GONE`、`COCKPIT_LOAD_ERROR`、`COCKPIT_HTTP`、`COCKPIT_RENDERER_GONE`、`COCKPIT_OPEN`、`SHARE_TO_COCKPIT`，再次發生時用來判斷原因。
- 導航：新版 `/api/navigation/destination` 不再回傳 `key_configured`（改為離線 OSM 的 `route_state`、`data`），27 以前因此拒絕送出目的地 → `NpPaidNav492324.status` 支援新舊兩種。新版座艙的搜尋框唯讀、只接受自己的鍵盤，無法貼上 → 導航頁加入「從 Google 地圖選」「貼上地址或連結」。
- 分享或貼上的地點交給座艙的導航頁（`window.__npGo`）：座標直接比較路線，文字依「地址優先、名稱其次」用 C4 的離線搜尋。必須按該頁的「開始導航」才會設定目的地。行駛中保留目的地，停車後才開啟。舊頁面或傳統畫面仍用原本的確認視窗。C4 需先下載一次導航資料（約 200 MB）。
- 胎壓：新版頁面已有胎壓卡片，27 會重複顯示 → 預設只在左上角顯示一份，可改用卡片；修正外掛會中斷「編輯卡片位置」的問題，拖曳過胎壓卡片後自動改用卡片位置。盲點改用 Tony 自己的顯示。
- 不寫入 C4 車輛參數，不改速度、轉向或限速來源。
- 12 個舊步驟以 gzip+base64 存放並核對 SHA-256，檔案 505,069 bytes。
- 已驗證：本機重放全部步驟、單元測試、以 Tony 新舊兩版原始網頁和模擬資料測試（鏡頭畫面與原版逐像素相同）。待驗證：Android 車機上的分享、剪貼簿、日夜切換、長時間執行，以及實車。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52047059566 已 success；簽章憑證與 v27 相同，可直接覆蓋安裝。APK SHA-256 `c773754bbe0dcada7f866c6c704d25132c4cecab39b6072886364babc1a4ff24`。

## 4.9.23.29 — 座艙依位置顯示速限（2026-12-27）
- workflow `.github/workflows/NaviPilot_v492329_Formosa_Limit_Test.yml`，由 v24 的步驟重建，取代 28 的最後一步；28 的功能全部保留。
- 原因：C4 只有在設了目的地（`navInstruction` 的 maxspeed）、外部導航送出速限，或 formosa10 鏡頭確認限速牌時才有 `limitKph`。其餘時間網頁會退回 `nRoadLimitSpeed`（上一條路或預設 30），27 起已隱藏這個數字，因此常常空白。
- 做法：`NpRoadLimit492329.kt` 讀取 App 既有的離線道路庫（Geofabrik／OSM，ODbL），依位置和行進方向比對道路。C4 有速限時一律以 C4 為準；沒有時才由外掛補進網頁讀到的 `/api/planner/status`，只影響畫面。**不傳給 C4，不影響巡航、減速或任何車輛參數。**
- 位置優先使用頁面已收到的 C4 定位（`/api/navigation/scene`，不新增請求），沒有時使用車機 GPS（精度 15 m 內、3 秒內）。
- 顯示：「地圖」是該路段有標示；「約」加虛線圈是推估，條件是同一條路 1 公里內最近的 2–3 段標示一致；其餘空白。可在「設定 → NaviPilot → 依位置顯示速限」關閉。
- 規則：所有可能性接近的道路速限相同才顯示；匝道與主線需要更明確的差距；更低的速限或匝道出現時立即撤下舊數字。
- 資料涵蓋（有速限標示的里程）：國道 99%、快速道路 57%、省縣道 primary 41%、secondary 22%、tertiary 8%、巷弄約 2%。推估多補 primary 7%、secondary 6%。沒有標示時不顯示法定 50／30（道路交通安全規則第 93 條），因為可能高於現場標誌。
- 驗證：以真實道路資料模擬行車（車速 1 Hz 取樣、定位誤差 4 m），App 程式對 23,209 個位置的結果：有標示的國道快速道路正確 88.5%、錯誤 0.09%；一般道路正確 96%、錯誤 0.2%；匝道正確 63%、錯誤 0；其餘為空白。「正確」是指與 OSM 標示相同，不是與現場標誌相同。推估規則以隱藏已知標示的方式驗證，約 98–99% 相同，約 1% 偏高。另有單元測試，並以 Tony 新舊兩版網頁和模擬資料測試顯示。待驗證：車機與實車。
- 診斷 Log 第 03 節新增 `cockpit_limit`、`near`、`position`（c4／device_gps／no_position），不含座標。
- 12 個舊步驟和本版步驟改用 xz+base64 存放並核對 SHA-256，檔案 507,494 bytes。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52053346290 已 success；簽章憑證與 v28 相同，可直接覆蓋安裝。APK SHA-256 `affb741b579ffe3a4f731c69d4e9031fcfac959bd4e80b024552be0547bbbcc8`。

## 4.9.23.30 — Google 地址先查座標、搜尋框可輸入座標（2026-12-27）
- workflow `.github/workflows/NaviPilot_v492330_Formosa_Google_Test.yml`，由 v24 的步驟重建，取代 29 的最後一步；28、29 的功能全部保留。
- 原因：C4 的搜尋是離線 OSM（`places.py`），沒收錄的門牌與店家找不到，或只列出同側最近的號碼；搜尋文字會去掉逗號與小數點，因此座標變成一串數字，一定找不到。另外 iPhone 分享的 Google 短網址展開後是 `/maps?q=地址&ftid=…`，沒有座標，28、29 只能把文字交給同一個離線搜尋。
- 分享／貼上：連結沒有座標時，先把地址交給 Android 系統地理編碼（`Geocoder`，限臺灣範圍，8 秒逾時）。`sameHouse` 核對區、路、段、巷、弄、號、之號全部相同才視為同一戶，直接進路線比較；否則列成清單讓使用者選，不自動選。C4 自己有完全相符的門牌時以 C4 為準。裝置沒有服務或查詢失敗時，照 28 的方式用 C4 搜尋。
- 圖釘連結 `/maps/search/緯度,+經度` 現在讀得到座標。
- 座艙搜尋框：可直接輸入座標（小數或度分秒，順序相反、全形也可；限臺灣範圍）。C4 沒有完全相符的結果時，搜尋框下方出現「用 Google 再找」，按下後才把文字送出；輸入 Google 連結時改為「開啟這個 Google 連結」。外掛：`assets/np_cockpit_signs30.js`，網頁與 App 之間用 `navipilot://google`、`window.__npAsked()`、`window.__npFound()`。
- 仍須按導航頁的「開始導航」才會設定目的地；不寫任何 C4 車輛參數。
- 隱私：分享、貼上，或按下「用 Google 再找」的文字會交給 Android 的地理編碼服務（有 Google 服務的裝置由 Google 回答）。一般搜尋不外送。診斷 Log 只記錄筆數（`SHARE_GOOGLE`、`SEARCH_GOOGLE`），不含地址與座標。
- 檔案大小：15 個舊步驟和本版步驟改用 xz+base85 存放並核對 SHA-256，內容不變，檔案 506,430 bytes。
- 已驗證：單元測試、Tony `33d702f` 導航頁的操作測試（輸入座標、Google 按鈕、清單、七種分享情況、四種畫面尺寸）、28／29 的畫面回歸測試、本機重放全部步驟。**待驗證：** Android 車機上的 `Geocoder` 是否可用與結果準確度、從 Google 地圖分享、實車導航。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52067865255 已 success；簽章憑證與 v29 相同，可直接覆蓋安裝。APK SHA-256 `1fe0c8363ced79dd0dde541996ec11956ca037ad52bdf03f58e1ddf5960350a6`。

## 4.9.23.31 — 3D 畫面消失後自動恢復（2026-12-27）
- workflow `.github/workflows/NaviPilot_v492331_Formosa_3D_Test.yml`，由 v24 的步驟重建，取代 30 的最後一步；28–30 的功能全部保留。
- 使用者影片（12/27 14:26）：駕駛視覺只剩深藍色底，切到地圖再切回就恢復。在 Tony 的網頁上強制收回 3D 的 WebGL 畫面後，得到相同畫面（底色 `#0b1622`）。28 列出的四個來源不包含這一個。
- 原因（`scene_3d.js`、`cab.js`，`33d702f`）：WebGL 被收回或繪製時出錯，網頁只把 3D 的 canvas 藏起來；沒有收到 `webglcontextrestored` 就不會恢復，出錯則永久停用，直到重新開啟該頁。另外每次離開 3D 只呼叫 `dispose()`，沒有釋放 WebGL 上下文：實測切換 20 次後留下 16 個（瀏覽器上限），之後系統會強制收回最舊的一個。Android 的上限較低，NaviPilot 其他地圖也共用同一個額度。
- 修正（外掛 `assets/np_cockpit_signs31.js`）：
  1. 3D 的 canvas 隱藏超過 0.8 秒就讓座艙重建該畫面，中途不會看到地圖；連續失敗時間隔加倍，最長 30 秒。
  2. 3D 頁關閉時釋放舊的 WebGL 上下文（切換 20 次後由 16 個降為 2 個）。
  3. 從背景回到前景時重建一次 3D，因為 Android 可能不通知就丟掉畫面（Tony 舊版座艙也有同樣處理）。
- 胎壓：Hyundai 尚未回報時為 255，30 以前會直接顯示 255；現在 0–120 psi 以外視為沒有資料，四輪都沒有時不顯示。
- 診斷 Log 新增 `COCKPIT_3D_REBUILT count=… why=lost／failed／return`、`COCKPIT_MAP_SURFACE_LOST`（需已同意道路資料，沿用同一個 0.75 秒查詢）。
- 已驗證：Tony 新舊兩版網頁各 11 項測試（強制收回、繪製出錯、進出背景、其他頁面不受影響、沒有 WebGL 時不會一直重試）、28–30 的回歸測試、單元測試、本機重放全部步驟。**待驗證：** 使用者手機上的長時間使用；影片無法分辨是被收回還是繪製出錯，要看 Log 的 `why`。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52070442692 已 success；簽章憑證與 v30 相同，可直接覆蓋安裝。APK SHA-256 `2a2c852f5e662d12309a6fc72d06ac2e0fbf3947966057d63440e5f625dee141`。

## 4.9.23.32 — 3D 反覆消失的根源、介面切換、紀錄集中（2026-12-27）
- workflow `.github/workflows/NaviPilot_v492332_Formosa_3D_Fix_Test.yml`，由 v24 的步驟重建，取代 31 的最後一步；28–31 的功能保留。
- 使用者影片（12/27 14:5x，v31）：53 秒內 3D 不見兩次，至少 11.6 秒和 24.5 秒；使用者的 Log 全部是 `why=lost`，地圖也同時或輪流被收回，約每 14–78 秒一次。
- **根源在本 App**：舊地圖頁 `tw_dashboard_map.html` 的 `npMapDiag49910` 每 2 秒新建一個 canvas 並取得 WebGL，只為了在地圖紀錄寫「WebGL=true」。所有 WebView 共用一個 renderer，Android 的 WebGL 上下文數量有上限，滿了就收回最舊的，也就是座艙的 3D 和地圖，要等垃圾回收才還回來。
- 重現（Chrome，上限 8 個，Tony `33d702f` 座艙＋App 的舊地圖頁）：修正前 75 秒內 6 次收回／恢復，瀏覽器訊息 `Too many active WebGL contexts. Oldest context will be lost.`；修正後 120 秒 0 次。
- 修正：
  1. WebGL 檢查只做一次，做完立即釋放。
  2. 31 的重試間隔會加倍到 30 秒，造成「一大下」；現在 0.4 秒開始，被收回時最長 3 秒。繪製出錯或沒有 WebGL 時仍最長 30 秒。
  3. 沒有 3D 超過 0.7 秒時顯示「3D 畫面恢復中，請看前方」，底色改用道路顏色。
- 舊 NaviPilot 畫面沒有 C4 影像：C4 從 12/23（`de936ae`）起，根網址沒有指定起始頁時開簡化首頁（`management_route.js`），影像區是隱藏的。改開 `/?np=1` 後與以前相同。
- 介面切換：座艙下方工具列最右邊新增「介面」；Tony 舊座艙和 NaviPilot 畫面的左側有「☰ 介面」。三個畫面共用同一個選單 `npHub32`：新座艙、Tony 舊座艙（`/cockpit?classic=1`）、NaviPilot，加上紀錄、Google 地圖、貼上地址、C4 位址、開 App 進哪個畫面、退出。
- 紀錄與診斷集中在 `npRecords32`：分享全部紀錄（一個檔案，新增程式紀錄、GPS 精度、地圖載入、裝置與 WebView 版本）、看最近紀錄、行程紀錄開關、清除、各單項檢查。控制中心原本分散的六個診斷項目併入這裡。
- 程式紀錄由 6,000 字增為約 40,000 字，匯出時顯示日期時間；有良好 GPS 時不再每 20 秒記一次網路定位。新增 `COCKPIT_3D_LOST`、`COCKPIT_3D_BACK … after_ms=`、`COCKPIT_GL`（瀏覽器自己的 WebGL 訊息）、`SCREEN 0／1／2`。
- 旁車顯示（查證結果，未改）：座艙的旁車來自雷達和 C4 自己 CPU 執行的 `sceneobjectd`，不是外接 GPU。C4 的「車機顯示」（`DrivingSceneView`）設為「攝影機」時該程序不執行，座艙就沒有鏡頭辨識的旁車；CPU 忙時約 1–2 秒才更新一次。
- 檔案大小：8 個原本用 gzip+base64 存放的舊步驟改用 xz+base85，腳本內容與原本的 SHA-256 不變，檔案 503,732 bytes。
- 已驗證：上述重現測試、Tony 新舊兩版網頁的 3D 恢復測試、四種畫面尺寸的「介面」按鈕測試、28–31 回歸測試、單元測試、本機重放全部步驟。**待驗證：** 使用者手機上的長時間使用、原生選單的外觀、舊畫面影像、Tony 舊座艙的內嵌頁面。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52075925896 已 success；簽章憑證與 v31 相同，可直接覆蓋安裝。APK SHA-256 `08b0953f66384cbe628b69f1d3e7c631767824f538f94d0d4bf7401700f3ffd9`。

## 4.9.23.33 — 分割線不再切過按鈕（2026-12-27）
- workflow `.github/workflows/NaviPilot_v492333_Formosa_Divider_Test.yml`，由 v24 的步驟重建，取代 32 的最後一步；32 的功能全部保留，只改外掛的畫面層次。
- 使用者回報 32 的 3D 顯示「不錯」，但分割線切到「設定」按鈕。原因：線的 z-index 是 1，畫在下方按鈕列上面。
- 修正：線改放在兩個畫面之上、按鈕與數字之下；分割時按鈕列和行程列用不透明底色，不會透出兩側不同的底圖。中間的拖曳把手不變。
- Tony `98129fa`（12/27 15:49）新增「座艙 APP 有新版」提示，只對他自己的 APP（頁面有 `#carrot-cockpit-viewport`）顯示，本 App 不會出現。
- 使用者確認（12/27）：C4「車機顯示」由「攝影機」改為 3D 類畫面後，座艙出現旁車。兩者共用 `DrivingSceneView`，要分開只能由 Tony 改 C4 端。
- 已驗證：Tony 新舊兩版網頁、三種畫面尺寸、左右兩種配置、九個分割位置（同一測試在 32 會失敗）、28–32 的回歸測試、本機重放全部步驟。**待驗證：** 使用者手機。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52081045048 已 success；簽章憑證與 v32 相同，可直接覆蓋安裝。APK SHA-256 `27e9ca347af9b4751ebe6556ea67af0669bba42e795e96e19979110b55734984`。
- **使用者指定保留的版本（2026-12-27 16:36）**：4.9.23.33 作為可回退的基準。不要刪除此 workflow；Actions 的 APK 於 2027-01-10 到期，永久保存由使用者自行建立 GitHub Release（與 4.9.23.24、4.9.23.27 的草稿相同做法）。

## 4.9.23.34 — 記錄車速被什麼壓住（2026-12-27）
- workflow `.github/workflows/NaviPilot_v492334_Formosa_SpeedLog_Test.yml`，由 v24 的步驟重建，取代 33 的最後一步；33 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 起因：使用者在快速道路定速 100、前方看似沒車，車速只到約 84，儀表有小車符號。原本的紀錄看不出原因。
- 資料來源（全部唯讀）：C4 `GET /api/planner/status` 的 `speed`（Tony 規劃器自己回報的限制原因）、`profile`、`longitudinalMode`；座艙頁面原本就收到的車速、定速、要求加速度、駕駛風格、前車距離／車速／偏離路線距離／雷達或鏡頭。**不改車速，不寫 C4 參數。**
- 每秒看一次，只在巡航啟用時詢問 C4。紀錄種類：
  - `原因`：限制原因改變並持續 3 秒。
  - `停住`：車速比定速低 5 km/h 以上，且 8 秒內變化不超過 4 km/h。之後 `持續` 每 10 秒一筆，一分鐘後每 60 秒一筆。
  - `結束`：共幾秒、車速範圍、各原因占比、前車出現比例與最近距離。
  - `減速`：實際減速度達 1.5 m/s² 以上。
- 畫面：車速上方顯示目前原因，例如「前車 62 m」「模型決定」；自動放在沒有卡片的那一側，實況畫面不顯示。可在座艙「設定 → NaviPilot → 壓住速度的原因」關閉，關閉後仍會記錄。
- 查看：介面 → 紀錄與診斷 → 速度為什麼上不去；「分享全部紀錄」的第 11 節有完整內容。存在本機 `np_speed_34.txt`，超過約 400 KB 刪最舊的；「清除紀錄」會一併清除。
- 限制：只有新座艙在前景時才記錄。Tony 舊座艙、NaviPilot 畫面、切到其他 App 或關螢幕時沒有。原因是 C4 回報的名稱；若「前車」其實是隔壁車道的車，要看「偏離路線」距離判斷。
- workflow 大小：另外兩個舊步驟（4.9.8、4.9.23.20 導航預覽）改用較省空間的打包，腳本內容不變並核對 SHA-256；目前約 505 KB。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52106898982 已 success；簽章憑證與 v33 相同，可直接覆蓋安裝。APK SHA-256 `f63b5c829a3163c8d5f3622f8bf9c83a99e0fd776319f45ec068560fb8b45bf1`。已驗證：Tony 新舊兩版網頁、五種畫面與四種車速配置、28–33 的回歸測試、單元測試、本機重放全部步驟。**待驗證：** 使用者手機與實際行車。

## 4.9.23.35 — 車速紀錄修正：風格、前車、隧道（2026-12-28）
- workflow `.github/workflows/NaviPilot_v492335_Formosa_SpeedLog_Test.yml`，由 v24 的步驟重建，取代 34 的最後一步；34 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 34 的實車紀錄（12/28，約兩小時）證實功能可用，也找到三個錯誤：
  - 風格全部記成「不明」：頁面收到的是數字，程式卻當成名稱比對；當時的測試資料也用了名稱，所以沒抓到。
  - 只寫「模型決定」會讓人以為前面沒車。現在顯示「模型決定・前車 43 m」或「模型決定・前方沒車」，統計也分開。
  - 雷達前車 189 筆都沒有側向距離：來源是原車雷達（SCC），C4 固定填 0。改寫「側向不明」。**34 說明裡「用偏離路線判斷隔壁車道」對雷達前車不成立。**
- 新增：C4 顯示實景 3D 且判斷在隧道時，紀錄加註「隧道中」，統計加隧道占比。
- 新增：`加速`（低於定速又沒停住時每 5 秒一筆）與 `到達`（從最低速回到定速花幾秒）。34 只記停住的時候，漏掉換車道後慢慢加速的過程。
- 提示的左右兩側都被卡片占住時，改放在卡片上方。
- 這次紀錄的結論：
  - 前面沒車也上不去：11:09:35–11:10:35，定速 110→100，車速 86–95，100% 是模型決定。
  - 前車很遠就慢下來：12:42:02–12:43:15，定速 90，前車從 106 m（71 km/h）縮到 39 m，車速 73–83，93% 是模型決定。
  - 換車道後加速慢（使用者描述：隧道內被前車擋住，出隧道換車道）：12:39:33 起被 28–43 m、55–64 km/h 的前車壓住；12:40:07 雷達換成 66 m、88 km/h 的車，58→77 花約 16 秒，最晚 12:40:48 回到定速 90。
    Tony `upstream_planner.py`：風格的加速加成只在完全沒有前車時生效；有前車時只有 `opening_lead_boost`，最多 +0.35，合計到 0.6 m/s² 為止。
  - Tony 12/28 08:15 `3dac9bd` 處理同一個現象（未開實驗模式時由定速與前車決定，模型的輕微減速不再壓低車速），但只對 `HYUNDAI_CUSTIN_1ST_GEN` 生效，Tucson 不在內。
  - 動態實驗模式控制（DEC）只在前方淨空，或前車沒有比較慢時改用定速；接近較慢的前車時仍由模型決定。
- 測試改用 Tony `d349757`（12/28 12:33）的座艙頁面。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52240200256 已 success；簽章憑證與 v34 相同，可直接覆蓋安裝。APK SHA-256 `84d58494bffccb1c8a928780b1c499546da29c8bfbd813b67ce5844ed571cefa`。已驗證：Tony 新舊兩版網頁、五種畫面與四種車速配置（平板直立、車速在右時，提示會貼到分割把手，不影響觸控）、28–33 的回歸測試、單元測試、本機重放全部步驟。**待驗證：** 使用者手機與實際行車。

## 4.9.23.36 — 紅綠燈與停車紀錄（2026-12-28）
- workflow `.github/workflows/NaviPilot_v492336_Formosa_SignalLog_Test.yml`，由 v24 的步驟重建，取代 35 的最後一步；35 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 起因：使用者希望黃燈能提早減速，並回報紅燈停好時剛好壓線；要求把燈色加進紀錄，之後給 Tony 建議。
- 紀錄（全部唯讀，巡航啟用時才記）：
  - `號誌`：C4 認到黃燈或紅燈的當下，含燈距、車速、前車、要求加速度。時速 15 以上才算。
  - `路口`：一行總結。燈色順序與秒數、認到後幾秒開始減速（要求低於 -0.3 m/s²）、最大減速、結果（停下／變綠燈／燈離開畫面／駕駛接手）、時間與距離。
  - `停車`：前方沒有要停的車時，在時速 30、20、10 記下模型預計再走幾公尺，停下後與實際距離比較。多走是煞車反應慢，差不多就是模型本來要停在那裡。
- 查看：介面 → 紀錄與診斷 → 紅綠燈與停車；「分享這頁」只含這些紀錄，可直接給 Tony。完整內容仍在「分享全部紀錄」第 11 節。
- 查過 Tony `a407a05`（12/28 14:09）的程式：
  - 使用者的規劃器（`SunnyCruisePlanner`=0，`upstream_planner.LongitudinalPlanner`）沒有任何號誌規則，紅綠燈由駕駛模型決定。`signal_hold.py` 註明只供顯示，規劃器不讀。
  - `signal_stop_prepare.py` 只認紅燈，只接在舊的 `longitudinal_planner.py`，目前不會用到。
  - `StopDistanceCarrot`、`StoppingAccel`、`VEgoStopping` 不在選單，現用規劃器也不讀；跟車停止距離固定 `STOP_DISTANCE = 6.0`。
  - `tools/signal_analysis/YELLOW_COAST.zh-TW.md` 已有「黃燈預備收油」與「紅燈停止位置」的離線工具，沒有控制輸出。
- 限制：C4 每 1–2 秒才看一次畫面，燈色會晚、會漏，也可能認到別的車道的燈。C4 不知道停止線位置，是否壓線仍要由使用者說明時間。
- workflow：另外兩個舊步驟（4.9.23.20 車道診斷、4.9.23.21 健康診斷）改用較省空間的打包，腳本內容不變並核對 SHA-256；目前約 506 KB。
- 不做：由 App 發出減速，或黃燈時加速通過。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52246691871 已 success；簽章憑證與 v35 相同，可直接覆蓋安裝。APK SHA-256 `68b36242b64c5bb5bd469791bbc764aff77a07bace58e824cd52d4846c4f8ee6`。已驗證：Tony 新舊兩版網頁的模擬路口（黃轉紅停下、通過、駕駛接手、跟車停下、C4 沒有燈色）、28–35 的回歸測試、單元測試、本機重放全部步驟。**待驗證：** 使用者手機與實際路口。

## 4.9.23.37 — 起步紀錄（2026-12-28）
- workflow `.github/workflows/NaviPilot_v492337_Formosa_SignalLog_Test.yml`，由 v24 的步驟重建，取代 36 的最後一步；36 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 起因：使用者回報紅燈後車子不會自己起步。v36 的紀錄看不出停著時 C4 要求多少，也分不出是 C4 自己走還是駕駛踩油門。
- 12/28 下午的紀錄：前面沒車的 4 次紅燈，3 次看起來是 C4 自己起步（推論，1 秒內的輕踩看不出來）；16:04:04 那次 C4 已放開煞車，但只要求 +0.07 m/s²，車沒有動。4 次在時速 10 之後都比模型預計少走 3–4 公尺，壓線不是煞車太慢造成的。
- 新增紀錄（全部唯讀）：
  - `等待`：綠燈超過 2 秒、前車離開超過 2 秒，或 C4 要求前進超過 1.5 秒，車還沒動時記一行，每 5 秒最多一行、每次停車最多 4 行。內容為誰控制（C4／駕駛踩油門／停車保持／原車 AUTO HOLD／C4 未啟用）、要求加速度、模型 10 秒內想走幾公尺、前車、燈色。
  - `起步`：誰起步、停了幾秒、停時與現在的前車、燈色順序、綠燈後幾秒、C4 幾秒前開始要求前進。
- 限制：網頁資料沒有油門訊號，「駕駛踩油門」是由 C4 仍啟用、但縱向控制讓出來判斷。停住期間 C4 從未控制過，或停不到 1.5 秒，都不記。
- 查看位置不變：介面 → 紀錄與診斷 → 紅綠燈與停車，可用「分享這頁」。
- 查過 Tony `a407a05` 的程式：沒有綠燈起步規則。前方沒車時，駕駛模型不再要求停車後才會放開煞車；Hyundai 的 `startingState` 為關，放開後沒有額外的起步力道。DEC 與風格加速在停住時不作用。`3dac9bd` 的定速規則只給 Custin，不含 Tucson。
- 不做：由 App 代為起步或送出加速。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52259529340 已 success；簽章憑證與 v36 相同，可直接覆蓋安裝。APK SHA-256 `de7a9e6eba4a59592d3a4b1c5f1b11897849bc3529e0777089a475c2ddde06a9`。已驗證：Tony 新舊兩版網頁的模擬起步（綠燈不動、力道太小、C4 自己起步、駕駛踩油門、前車離開、原車 AUTO HOLD、C4 未啟用）、28–36 的回歸測試、單元測試、本機重放全部步驟。**待驗證：** 使用者手機與實際路口。

## 4.9.23.38 — 傳 rlog 給 Tony（2026-12-28）
- workflow `.github/workflows/NaviPilot_v492338_Formosa_Rlog_Test.yml`，由 v24 的步驟重建，取代 37 的最後一步；37 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 起因：Tony 用 C4 自己錄的 rlog 找問題，和手機 App 的紀錄不同。使用者希望把這個獨立出來方便分享，自己看的紀錄維持不變。
- 入口：介面 → 紀錄與診斷 → 傳 rlog 給 Tony。原有按鈕、內容與「分享全部紀錄」都不變。
- 流程（`NpRlog38.kt`）：
  1. 讀 C4 的 `GET /api/dashcam/routes`，列出最近的片段（一段約 1 分鐘），並用手機紀錄標出「沒起步、停車、重減速、上不去定速」。最近一次「等待」和前一分鐘會先勾好。
  2. `POST /api/dashcam/upload/summary` 取得大小，確認畫面寫明內容與去處。
  3. 按「傳送」才呼叫 `POST /api/dashcam/upload/start`，每秒查一次 `upload/job`，可取消，也可先收起來。
  4. 完成後把手機紀錄的幾行、目前設定（`GET /api/params_bulk`，唯讀）和 C4 回傳的 `# Carrot Dashcam Upload` 原文合成一段，用系統分享。最後一次結果會留著，可再分享。
- 限制：一次最多 10 段；GPS 車速高於約 5 km/h 時不能用；設定是傳送當下的值，不是事件發生時的值。
- 隱私：檔案含前方影像、行車位置與識別碼，由 C4 傳到它設定的伺服器；Tony 的程式會同時通知開發者 Discord。App 不會自動上傳。
- 另外：C4 走「照定速開」的新規則時（`longitudinalMode` 為 `acc`），車速紀錄每行最後會多「照定速開」，方便比較。
- workflow：再把六個舊步驟改用較省空間的打包，腳本內容不變並核對 SHA-256；目前約 506 KB。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52287289454 已 success；簽章憑證與 v37 相同，可直接覆蓋安裝。APK SHA-256 `bd5793dedeba6c1958c282b7a2c25930f8caa1573f83f44ae8813cd20add2854`。已驗證：用 Tony `ce2ed4d` 的錄影清單與上傳程式在電腦上架假 C4，跑過選片段、傳送、取消、額度用完、沒有網路、別人正在傳、片段還在錄、舊版 C4、連不到 C4（對外上傳換成替身，沒有真的送出）；28–37 的回歸測試、單元測試、本機重放全部步驟。**待驗證：** 使用者手機上的畫面，以及真的 C4 上傳。

## 4.9.23.39 — YouTube Music 與導航王並排（2026-12-28）
- workflow `.github/workflows/NaviPilot_v492339_Formosa_Music_Test.yml`，由 v24 的步驟重建，取代 38 的最後一步；38 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 音樂（`NpMusic39.kt`、`np_cockpit_signs39.js`）：
  - 座艙「音樂」頁最上方顯示封面、歌名、歌手、進度，以及上一首、播放／暫停、下一首、選歌。播放中時，下方「音樂」按鈕的圖示換成封面。
  - 資料來自 Android 的 `MediaSession`，用 App 原本就會要求的「通知存取」權限。沒有權限時顯示按鈕帶去設定。
  - 正在播的 App 優先；都沒在播時以 YouTube Music 優先。歌曲仍由 YouTube Music 播放，背景播放需要付費方案。
  - 選歌和歌單要到 YouTube Music 裡選，這版沒有做歌單。
  - 原本的「本機音樂」保留在下方，沒有更動。
- 導航王（`npNaviKing39`）：介面 → 導航王左右並排，用 Android 分割畫面開啟已安裝的導航王 TM、全3D Pro 或全3D。
  - 沒有找到官方提供給其他 App 的介面，地圖無法放進座艙，路線與速限也不會給本 App 或 C4。
- workflow：再把六個舊步驟改用較省空間的打包，內容不變並核對 SHA-256；目前約 502 KB。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52317647324 已 success；簽章憑證與 v38 相同，可直接覆蓋安裝。APK SHA-256 `bdbf3802617b7b8210a8e6f50abbdbdf595daef181b251c7640a4d0c2b12687e`。已驗證：Tony `f9cc5de` 與較舊的網頁，在手機橫式、直式、平板上的音樂頁（用假的歌曲資料）、28–38 的回歸測試、單元測試、本機重放全部步驟。**待驗證：** 使用者手機上真的 YouTube Music（封面、按鈕），以及導航王的左右並排。

## 4.9.23.40 — 導航王並排認得 3D Plus（2026-12-29）
- workflow `.github/workflows/NaviPilot_v492340_Formosa_NaviKing_Test.yml`，由 v24 的步驟重建，取代 39 的最後一步；39 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 原因：使用者的導航王是 3D Plus（A5i 3D+，車機版），不在 Google Play，也查不到公開的套件名稱；4.9.23.39 只找三個固定名稱，會找不到。
- 做法（`NpNaviKing40.kt`、`npNaviKing39`、`npNaviKingOpen40`）：看手機上每個 App 的圖示名稱與套件，名稱有「導航王」或 naviking 就算；都沒有時才退回同廠商（kingwaytek）的 App。只有一款直接開，兩款以上跳出選單。找到的套件名稱寫進程式紀錄 `NAVIKING_FOUND`。
- 找不到時說明：要跟 NaviPilot 裝在同一支手機；裝在車機裡的 App，手機打不開。
- 官方頁面寫 A5i 系列授權給車機廠商使用，不能移到一般手機，使用者說明：3D Plus 裝在車用安卓盒子上，盒子之後才會裝到車上（10.25 吋中控螢幕）。
- 座艙外掛內容與 39 完全相同，只有檔名改成 `np_cockpit_signs40.js`。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52415686686 已 success；簽章憑證與 v39 相同，可直接覆蓋安裝。APK SHA-256 `d509ee3bcde5a8c3b2099e542370fa95f3e428451e30a676ff55fe0162f8838d`。已驗證：3 項新的單元測試與原有單元測試、本機重放全部步驟、座艙外掛與 39 內容相同。**待驗證：** 使用者手機上的 3D Plus 能否找到、能否進入左右並排。

## 4.9.23.41 — 車機版面與介面卡片（2026-12-29）
- workflow `.github/workflows/NaviPilot_v492341_Formosa_Car_Test.yml`，由 v24 的步驟重建，取代 40 的最後一步；40 的功能全部保留，預設畫面不變。4.9.23.33 仍是使用者指定的保留版。
- 使用者要求：車用安卓盒子上像 CarPlay 的版面；主要導航用導航王，但每種版面都要看得到 Tony 的小地圖，隨時能改目的地；做成一份介面清單，用卡片顯示。
- 車機版面（`np_cockpit_signs41.js`，只在 12/27 以後的新版座艙頁）：
  - 獨占螢幕：按鈕 6%、大畫面 60%、右欄 34%（小畫面＋音樂卡）。點小畫面就跟大畫面互換，中間的線可拖（45–75%），點兩下恢復。
  - 跟導航王各半：按鈕、駕駛畫面、下方音樂列；Tony 小地圖是一張卡片，可拖到駕駛畫面的任何位置，位置會記住。
  - 只剩三分之一：上方車速、限速、定速與小地圖，中間駕駛畫面，下方按鈕。
  - 三種由視窗比例自動換，不用重選。點小地圖開整張地圖，可改目的地；「駕駛視覺」回來。
  - 實況、搜尋頁、編輯卡片位置維持 Tony 原樣。
- 介面清單（`NpLook41.kt`、`npScreens41`、`npChoose41`、`npLook41`）：新座艙、車機：駕駛為主、車機：地圖為主、車機：導航王並排、Tony 舊座艙、NaviPilot，各一張有縮圖的卡片。
- 只改顯示，不寫 C4 參數，不影響車速或轉向。導航王的路線不會進入 C4；要讓 C4 知道路線，目的地要設在 Tony 的地圖。
- workflow：再把十一個舊步驟改用較省空間的打包，內容不變並核對 SHA-256；目前約 502 KB。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52423635458 已 success；簽章憑證與 v40 相同，可直接覆蓋安裝。APK SHA-256 `fdc32d77a3e6ee942ec87d34e54f8c5b73226141bfdd76d698b689f0f6164828`。已驗證：Tony `f9cc5de` 的座艙頁在 1920×720、1280×480、1280×720、960×720、640×480、640×720、427×480 與手機、平板尺寸，日夜配色、每個頁面不互相遮擋、互換、拖曳、分割線、視窗大小改變、關閉後完全還原；28–39 的回歸測試、單元測試、本機重放全部步驟。測試環境沒有地圖圖資，地圖卡片只確認位置與路線提示。**待驗證：** 使用者的安卓盒子與車機螢幕、真的導航王並排、並排時的 3D 流暢度。

## 4.9.23.42 — 配合 Tony 12/31 的座艙頁（2026-12-31）
- workflow `.github/workflows/NaviPilot_v492342_Formosa_Car_Test.yml`，由 v24 的步驟重建，取代 41 的最後一步；41 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 原因：使用者把 C4 更新到 Tony 12/31 的版本後，「3D 加地圖」的地圖那一半會變空白，車機版面的小地圖也一樣；4.9.23.41 以前的版本都會。Tony 的新網頁在 3D 畫出前四張後，會把地圖藏起來（`showMap`、`SCENE_READY`）。
- 修正（`np_cockpit_signs42.js`）：左右分割和車機版面時，地圖一被藏起來就在畫面更新前還原，不會閃。
- 新網頁在 3D 畫面多了出口、紅綠燈、測速的提示；在直式分割、車機各半、平板比例會蓋到胎壓、車速或小地圖。改成自動移到同一畫面的空位（`placeHints`），太窄時不畫出口車道。
- 41 的測試沒抓到，是因為遮擋檢查會略過隱藏的地圖；已新增直接檢查地圖有沒有顯示、換頁後還在、不會閃的測試。
- 只改顯示，不寫 C4 參數。
- Tony `860f329`（12/31 16:18）：安裝時斷電可能留下空白的模型檔，畫面一直停在校準 0%；新版開機時會自己重建。使用者安裝時斷過電，回報沒有卡在校準。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52935970317 已 success；簽章憑證與 v41 相同，可直接覆蓋安裝。APK SHA-256 `883b87294165521f29f7984f7cd8395b7c47470e07953838281d36236bb4ca35`。已驗證：Tony `860f329` 與 `f9cc5de` 的座艙頁，手機橫式、直式、平板與車機比例；地圖在開啟時和從每個頁面回來後都在，沒有閃；新提示不遮擋；28–41 的回歸測試與本機重放全部步驟。測試環境沒有地圖圖資。**待驗證：** 使用者手機上的真地圖。

## 4.9.23.43 — 車機：全景、導航王浮動視窗（2026-12-31）
- workflow `.github/workflows/NaviPilot_v492343_Formosa_Car_Test.yml`，由 v24 的步驟重建，取代 42 的最後一步；42 的功能全部保留，預設畫面不變。4.9.23.33 仍是使用者指定的保留版。
- 使用者看到另一位車友的車機畫面覺得好看，想要同樣的感覺，並問導航王能不能也放進去。這裡是自己的版面，沒有使用對方的程式或圖。
- 「車機：全景」（`main=pano`）：3D 鋪滿整個螢幕；左上是車速、速限、定速、路名、日期時間、轉向／定速／跟車風格（只讀）；右上浮著 Tony 小地圖，點一下開整張地圖；有放歌時下面是音樂卡；最下面一排按鈕。跟別的 App 並排時自動改用原本的並排版面。
- 「全景＋導航王」（`spot=king`、`NpFloat43`、`npNaviKingFloat43`）：右上角留給導航王，用 Android 浮動視窗開在那個位置。**裝置不一定支援**；3.5 秒後若導航王蓋滿整個螢幕，回來時說明三星的彈出式檢視與安卓盒子的自由形式視窗，也可以一鍵改左右並排。紀錄 `NAVIKING_FLOAT`、`NAVIKING_FLOAT_RESULT`。導航王的路線不會進入本 App 或 C4。
- 停車：Tony 新座艙在 P 檔會把道路淡掉、轉成車子的展示角度，全景版面同樣有效。C4 回報車門開著時，左上角顯示「車門開著」（現代 CAN-FD 只有駕駛座車門）。
- 開門／後尾門的 3D 動畫在 Tony 舊座艙的「Kia 環車儀表」，是手動預覽，不跟車子同步；其他車門在 DBC 有訊號但 C4 沒有往外傳，後車廂沒有找到訊號。
- 只改顯示，不寫 C4 參數。workflow 約 507 KB，下一版要先再壓縮舊步驟。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52943728523 已 success；簽章憑證與 v42 相同，可直接覆蓋安裝。APK SHA-256 `88565ee7969bd73cb79eb9c284360fb1d757fc400789af8860743cf9e74c22fa`。已驗證：全景在 1920×720、1280×480、1280×720、1280×800、1024×600、914×411、800×360，日夜配色、每個頁面、小地圖與導航王位置、P 檔展示角度、車門文字、關閉後完全還原；Tony `860f329` 與 `f9cc5de` 的座艙頁；28–42 的回歸測試、單元測試、本機重放全部步驟。**待驗證：** 真的地圖、使用者手機與安卓盒子能否用浮動視窗開導航王、盒子上 3D 鋪滿整個螢幕是否流暢。

## 4.9.23.44 — 自己查方向燈撥桿訊號（2026-12-31）
- workflow `.github/workflows/NaviPilot_v492344_Formosa_Car_Test.yml`，由 v24 的步驟重建，取代 43 的最後一步；43 的功能全部保留，預設畫面不變。4.9.23.33 仍是使用者指定的保留版。
- 原因：Tony 版的方向燈功能（12/31 的箭頭、導航自動打燈）只認 0x3C1 這種撥桿訊號，有些 Tucson NX4 用的是 0x417。使用者問能不能自己查是哪一種。
- 做法（`np_cockpit_signs44.js` 的 `findLever`、`readLever`）：座艙 → 設定 → NaviPilot →「方向燈撥桿訊號」→ 查一下。停妥才能查。
  - 從 C4 讀最近一段錄好的 rlog（`/api/dashcam/recent`、`/api/dashcam/download/<片段>/rlog`），在網頁的 Worker 裡用 C4 自己的 `fzstd.js` 解壓，只看 CAN 裡的四種訊號：撥桿 0x3C1、0x417（都是 8 bytes，且檢查碼要符合）、停車輔助電腦 0x165（24 bytes）、0x16A（32 bytes）。第一段沒找到就再看前一段。
  - 顯示是哪一種、Tony 12/31 版讀不讀得到、有沒有停車輔助電腦的訊號、那一分鐘撥了幾次。詳細數字寫進「壓住車速的原因」同一份紀錄，不含座標。
  - 只讀取：不送任何訊號到車上，不改 C4 設定，檔案不會離開手機。
- 查證：
  - 官方 Carrot（ajouatom/openpilot carrot-wip）在 2026-12-11 的 9f212fa 已支援 0x417，當時是在 Carnival 上查到；撥桿的位元與檢查碼規則依該次更新（MIT）。Tony `d79df31` 沒有 0x417。
  - 韓國車主 TUNAISGOD 的 TUNA-RUST 分支是給 Tucson NX4 HEV PE（小改款油電）用的，發行說明寫他的車是 0x417。使用者的車是 2022 汽油版，是哪一種要實際查過才知道。
  - Tony 版的方向燈輸出（`CanfdBlinkerKick`）還需要改裝 SCC 線束與停車輔助電腦的訊號，預設關閉；標準方式打燈時會先請停車電腦暫停，尚未在 Tucson L 驗證。App 不會去開這個設定。
- Tony 12/31 18:06 的座艙頁把方向燈箭頭列也放進駕駛視覺，在車機版面會跟按鈕、音樂卡重疊；`placeArrows` 改放到大畫面最低的空位，太窄時只留左右箭頭，離開車機版面就還原。只有開了方向燈輸出的車才看得到這一列。
- workflow：壓縮過的步驟改成共用一個解壓程式（新步驟 `Write down the unpacker of the packed steps`），再壓縮八個舊步驟；每個腳本執行前仍核對 SHA-256，內容與 43 相同。約 488 KB，之後有空間再加功能。
- Tony `07294be3`（12/31 19:28）與 `dafb6a9c`（19:15）：座艙頁沒有變，撥桿仍只認 0x3C1。變的是行車：CAN-FD 車款（含 Tucson 2022，C4 控制加減速時）停車最後幾公尺會跟著規劃放鬆煞車，條件是跟前車至少留 2 公尺；前車急停時煞車提早加重；方向盤按鍵短暫沒訊號時不再退出。Tony 用 EV6 紀錄測試，Tucson L 待實車確認。沒有前車時不檢查停止線距離，紅燈停車的位置可能略往前（推估）。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/52956901635 已 success；簽章憑證與 v43 相同，可直接覆蓋安裝。APK SHA-256 `e55a08b0415d52574a85c7e0e3156e44e8ca3d084e45fbf51e9655a37faa965a`。已驗證：用照 C4 格式自製的行車記錄（撥桿位元組取自官方 Carrot 測試裡的實車資料，格式以 C4 網頁自己的讀取程式核對）查出 0x3C1、0x417、兩種都有、都沒有、假訊號、沒有停車電腦訊號；連線中斷、C4 沒回應、檔案損壞、行駛中不可用；Tony 12/31 18:06（與 19:28 的座艙頁相同）與 `f9cc5de` 的頁面；方向燈箭頭在各車機比例不重疊且按得到；28–43 的回歸測試、本機重放全部步驟、舊步驟腳本與 43 相同。**待驗證：** 使用者 C4 上真的行車記錄。

## 4.9.23.45 — 接手提問預設關閉，配合 Tony 1/1 的座艙頁（2027-01-01）
- workflow `.github/workflows/NaviPilot_v492345_Formosa_Car_Test.yml`，由 v24 的步驟重建，取代 44 的最後一步；44 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 原因：Tony `3de00e7e`（1/1 00:31）起，駕駛踩煞車或轉方向盤接手後，座艙會在下方問一次「剛才為什麼接手？」，最多 8 秒。車機版面會蓋到音樂卡片，按鈕列也會跟著消失。使用者說應該用不到，可以移開。
- 做法（`np_cockpit_signs45.js`）：
  - 設定 → NaviPilot →「接手後詢問原因」，預設關：不顯示提問，按鈕列不會消失。C4 仍會記下接手，停車時可在「行程 → 接手」查看或填寫。舊版 C4 網頁沒有這個功能，就不顯示這一列。
  - 打開後，車機版面把提問放在大畫面最下方（`placeAsk`），只會暫時蓋到小卡片，不蓋音樂、按鈕、車速和轉彎。
  - 「顯示周圍佔用」的車道數小格（`#laneCount`）在全景版面會壓在小地圖上，改成跟其他提示一樣找空位。
  - 倒車提示「請看後方和倒車影像」（Tony `a8f57cfe`，1/1 02:02）最先排位；車機版面倒車時不顯示出口提示。
- 只改顯示，不寫 C4 參數，不影響車速或轉向。
- Tony 12/31 21:03 – 1/1 02:15 的更新，跟 Tucson 2022 有關的：
  - `04e59d7d`：台灣標線規則（變道車道判斷 = 3）、顯示周圍佔用，都預設關；後方來車先不換車道只用於 EV6。Tucson 的原廠鏡頭有沒有傳標線種類，尚未確認。
  - `296c4550`：速度分段的方向盤出力，40 km/h 以下增加得更快，CAN-FD 預設開啟。`15802746`：路口轉彎不會中途放掉。Tony 只用紀錄重播與模擬，尚未實車驗證。
  - `b51d58b0`：發動時向車子讀一次油箱、里程、胎溫，只讀取，要有 OBD 接線；Tucson 是否有回答，尚未確認。
  - `ed832d0e`：配對過 FormosaLink 的車預設加入維護者的「車隊」總覽，送出車型、版本、狀態、錯誤種類與設定值，不含位置、VIN、影片；車機會通知一次，可在車機 FormosaLink 的「車隊」退出。App 不讀也不改這個設定。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/53063012398 已 success；簽章憑證與 v44 相同，可直接覆蓋安裝。APK SHA-256 `125848bb05f37d59c4663226bbcfd508afbdced8a5642860418d345ef350e4c9`。已驗證：Tony `b8f7beb`（1/1 02:15）的座艙頁，提問關與開、車道數小格、倒車提示在一般、左右分割、三種車機版面與六種以上螢幕尺寸；舊頁面不出現新選項；28–44 的回歸測試與本機重放全部步驟。平板直式 820×1180 的一項標籤測試仍偶爾不過，44 也一樣，只碰到分隔把手。尚未驗證：實車、真實地圖與 C4 真的提問時的畫面。

## 4.9.23.46 — P 換 R 時 3D 鏡頭連續轉過去（2027-01-01）
- workflow `.github/workflows/NaviPilot_v492346_Formosa_Car_Test.yml`，由 v24 的步驟重建，取代 45 的最後一步；45 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 原因：使用者問換檔的銜接有沒有特效。實測 Tony `b8f7beb` 的座艙頁：D→P、P→D、D→R、R→D、R→P 都是連續的；P→R 與 P→N 會在一格內跳 61 度，從展示角度直接切回車後方。使用者希望用 3D 轉視角接起來，不要淡入淡出。
- 做法（`np_cockpit_signs46.js` 的 `ride`、`sayBehind`）：Tony 的網頁只有換到 D 時才會把鏡頭沿原路轉回來。P 換 R 或 N 時，只在繪製 3D 的那一刻讓它先走這段（約 1.4 秒），轉完再接倒車畫面拉高（約 1 秒）。
  - 車速旁的檔位、警示、換頁用的都是真實檔位，換檔當下就顯示 R。
  - 「請看後方和倒車影像」不等鏡頭，換檔 0.25 秒就出現。
  - 轉到一半換回 P 或換 D 會從當時的角度接下去。Android 開了「移除動畫」時直接切換，不等待。
  - Tony 以後改了繪製方式，最多回到原本直接切換的樣子。
- 配合 Tony 1/1 上午的座艙頁（`4bf5493f`，09:26）：
  - `e0e3a622`（08:25）倒車畫面加上原車停車雷達的警示（讀 0x165，六個方向）。雷達有感應時不轉鏡頭，警示字立刻顯示，實測不比 Tony 原本的頁面晚。Tucson 2022 有沒有送這個訊號尚未確認（4.9.23.44 的「方向燈撥桿訊號」查詢會一起看）。
  - `d5ef3104`（08:56）停車教學：D 檔低速經過畫線車格時出現「帶我停這格」「換一格」，按下後整頁一步一步提示，只顯示、不控制車子。按鈕移到 3D 畫面內的空位；教學進行時車機版面、小地圖、音樂卡、分割線全部讓開，結束後回來。
  - `65083812`（10:00）遙控移車演練只讀資料、車子不動；`c1196c55`（10:14）停車自動打方向盤的測試只限 EV6。兩者都不影響 App。
  - 使用者的車前方沒有原廠停車雷達，另裝的前雷達不在車輛網路上，C4 讀不到。Tony 的程式沒有分辨「沒裝」，前方三格可能一直顯示沒反應（推估，尚未實車確認）。
- 沒有改的：倒車畫面拉高到一半時，車道線和藍色路徑直接消失，是 Tony 原本的做法。剛打 P 不到 1 秒就換 R 時仍會有小跳動（最多 18 度，原本 47 度）。
- 只改顯示，不寫 C4 參數，不影響車速或轉向。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/53077722991 已 success；簽章憑證與 v45 相同，可直接覆蓋安裝。APK SHA-256 `61a00316e8ae2d957ae438193a3127fa470c1b5d27d5ece0fb029363f3037231`。已驗證：用兩種方法量鏡頭移動，P→R 每格最多轉 1.4 度（原本 61 度）；檔位字樣與倒車提醒換檔後馬上出現；雷達警示不比原頁晚；停車教學的按鈕與整頁提示在四種版面、七種螢幕尺寸；28–45 的回歸測試（Tony `4bf5493`）與本機重放全部步驟；`c1196c5` 的頁面重測換檔與雷達。平板直式 820×1180 的一項標籤測試仍不過，44 起都一樣。尚未驗證：實車、真實雷達訊號與 Samsung／安卓盒子上的流暢度。

## 4.9.23.47 — Tony 導航的目的地一鍵帶去導航王（2027-01-01）
- workflow `.github/workflows/NaviPilot_v492347_Formosa_Car_Test.yml`，由 v24 的步驟重建，取代 46 的最後一步；46 的功能全部保留。4.9.23.33 仍是使用者指定的保留版。
- 原因：使用者在全景先用 Tony 導航設目的地，再改用導航王帶路，原本要在導航王再打一次地址。目的地也可能是從 Google 地圖分享進來的。
- 做法：
  - 三個入口：Tony 地圖下方行程列的「導航王」（裝置裡有導航王才出現；實況畫面不顯示）、全景右上角卡片的「帶目的地過去」、「介面」選單的「帶 C4 的目的地去導航王」。
  - App 讀 C4 的 `GET /api/navigation/destination`，搜尋、貼座標、Google 分享來的都一樣。C4 的目的地不變，C4 仍照 Tony 的路線；導航王的路線不會進 C4。有中途停靠點時只帶最後的目的地，並提示。
  - 寬螢幕會切到「全景＋導航王」，在右上角開啟；分割畫面開在旁邊；直立畫面直接開啟。
  - 交給導航王的方式（`NpGoal47`）：A5i 3D+（`com.kingwaytek.a5i_3d.plus`）和 A6 有接收分享的入口 `com.kingwaytek.ui.OutsideSharedActivity`，傳「緯度,經度」；其他版本用 `geo:` 連結；都沒有才複製地址。套件名稱和入口查自公開工具 https://github.com/Amap-tools/gmap-to-king （Apache-2.0，說明文件列出支援 A5i 3D+），程式是自己寫的。
  - 第一次會問「導航王有收到目的地嗎？」，答有就記住這個方式，答沒有就換下一種，最後是複製貼上。行駛中不問。
  - A5i 3D+ 的官方手冊有「設定 → 其他設定 → 鍵盤設定 → 系統內建鍵盤」，沒有寫到貼上；複製時會提示先改這個設定。
  - 「紀錄與診斷」多一個「測試導航王能不能收地點」，用台北車站測試，不需要 C4，也不改 C4 的目的地。
- 紀錄寫 `NAVIKING_TAKES`（版本與入口）、`NAVIKING_GIVE`（方式）、`NAVIKING_GIVEN`（有沒有收到），不寫地名和座標。
- 只讀 C4，不寫 C4 參數，不影響車速或轉向。
- 待實機確認：A5i 3D+ 收到座標後會不會直接開始導航、浮動視窗裡能不能用。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/53088196209 已 success；簽章憑證與 v46 相同，可直接覆蓋安裝。APK SHA-256 `1872eff985da2ddc5f26cb8a2ee012cfce67edc15377c3cb97e47232f11830eb`。已驗證：新按鈕在八種螢幕尺寸、各種版面不擋其他按鈕；從 Google 分享進來、開始導航後可以帶過去；Tony `4bf5493f` 與 `c1196c55` 的座艙頁；28–46 的回歸測試與本機重放全部步驟。平板直立的分隔線標籤碰到把手是 43 起就有的已知小事。沒有導航王可用，真正交給導航王那一步未驗證。

## 4.9.23.48 — App 內比較 GPS、音樂不跳出畫面、一鍵回 NaviPilot（2027-01-02）
- workflow `.github/workflows/NaviPilot_v492348_Formosa_Car_Test.yml`，由 47 重建，最後一步加入本版。沒有新增或寫入任何 C4 參數，不控制車速，不發 CAN，不把位置送給 C4。
- 起因：使用者的 C4 地圖有時偏掉或不動，懷疑是 iPad 的 USB 干擾；另外從座艙選歌會跳到 YouTube Music，還要自己切回來。
- 設定 → NaviPilot → 「GPS 準不準」：停妥時按，讀 C4 前幾趟（每種最多 4 趟，共最多 14 趟）各兩分鐘的 rlog，分「有接 iPad」「沒接 iPad」列出誤差、GPS 衛星訊號強度、地圖不採用的比例（誤差超過 15 m 或沒定位），再寫一句判斷。可以中途停止。結果寫入紀錄（`GPS比較`），不讀、不記經緯度。分辨 iPad 的欄位 `actionModelSource` 是 Tony 12/29 加的，更早的行程一律算沒接。
- 行駛中 C4 的地圖超過 3 秒沒有可用 GPS，會在速度紀錄寫一行 `定位`，恢復時寫推算了幾秒、幾公尺。
- 音樂：還沒有歌時也有播放鍵，用系統的媒體鍵叫回上次的音樂 App，畫面不動；沒有回應才提示按「選歌」。
- 「回 NaviPilot」按鈕（`NpBack48.kt`）：從 NaviPilot 打開 YouTube Music、導航王或 Google 地圖，而 NaviPilot 不在畫面上時出現，可拖曳、可關。需要「顯示在其他應用程式上層」，只問一次；設定 → NaviPilot → 「選好歌自動回來」可再開啟。換了新歌並播放 1.5 秒後自動回來，歌曲自己接下一首不算。
- 切換介面多了「導航王全螢幕」：給 ETION 盒子用，那台的浮動視窗會卡在左上角並擋住觸控，左右並排按鈕也沒有作用。
- 已測：單元測試（選歌判斷、版面圖）、Tony 1/2 13:35（12ce67e1）網頁的座艙、車機、全景、導航王、檔位與音樂測試；GPS 比較用自製紀錄測干擾、正常、兩種都差、只有一種、舊紀錄、停車、檔案不見、停止與真實連線。GPS 欄位另用 Tony 網頁自己的讀取程式核對。
- 未測：真實 C4 的紀錄、ETION 盒子與手機上的返回按鈕和背景播放。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/53267723918 已 success；簽章憑證與 v47 相同，可直接覆蓋安裝。APK SHA-256 `f1f87fa3282400e3d0b6ec5f25adf0cd94406875fccda8170f353b1257b5740d`。

## 4.9.23.49 — C4 音量與 iPad 名單放進設定頁（2027-01-02）
- workflow `.github/workflows/NaviPilot_v492349_Formosa_Car_Test.yml`，由 48 重建，48 的功能全部保留。只改座艙外掛 `np_cockpit_signs49.js`，Kotlin 沒有新功能。
- 起因：使用者找不到 C4 的音量（在 設定 → 全部設定 → 系統 → 聲音），也擔心 C4 更新後 iPad 的 Neural Engine Only 又不能用。
- 設定 → NaviPilot → 「C4 的聲音」：語音音量（轉彎、減速、倒數，5–300%）、倒數聲音開關、提示音音量（App 內最小 30%）、啟用和解除的音量（重新開機後生效）。顯示的是 C4 存回來的值。倒數開關只影響聲音與數字；C4 每次啟動會恢復，App 會再關掉。
- 設定 → NaviPilot → 「iPad 的 Neural Engine Only」：檢查 → 補上 → 重新開機。檢查只讀檔；補上用 C4 自己的終端機執行使用者 1/2 已手動裝過的同一份 `np_ane.sh`；重新開機要再按一次，C4 不在 P 檔會拒絕。
- 這是第一版會改 C4 的外掛，只限上面兩件事，都要使用者按。車輛控制參數仍不寫。
- 已測：以 Tony 1/2 15:32（e51b16e4）的檔案、他的終端機程式與真的 tmux 跑完整流程：缺少→補上→git 看不到變更→重新開機→更新後仍在；寫法改變時原檔不動；終端機打不開、舊版 C4、行駛中都會說明。音量的讀取、上下限、倒數重設與各螢幕尺寸。
- 未測：真的 C4。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/53270831318 已 success；簽章憑證與 v48 相同，可直接覆蓋安裝。APK SHA-256 `d4a8dd6dbffda431a40c52e4accf81d0ba3f26a68349eb99c6d17c8a0c66c40b`。
- 另以 Tony 1/2 16:08（d9395bdf，貼膜中心、FormosaLink、軟體更新頁）重跑整套頁面測試，三個新頁面在並排、車機、全景、地圖為主都不會被外掛遮住。

## 4.9.23.50 — C4 電源、等待畫面、設定分組、移除用不了的項目（2027-01-02）
- workflow `.github/workflows/NaviPilot_v492350_Formosa_Car_Test.yml`，由 49 重建。
- 起因：使用者要 C4 重新開機／關機按鈕、好操作的設定、拿掉他自己設計但用不了的項目（Tony 原本的全部保留），以及斷線後不要關閉 App、改成好看的等待畫面。
- C4 電源：座艙設定、介面選單、全部功能都有入口。重新開機由 C4 檢查 P 檔；關機的 API 只擋啟用中，所以 App 先問 `can_restart`，車子在開就不送。
- 等待畫面：時鐘、網路—C4—座艙三段進度、目前位址，找到別的位址會提示「改用」，也能開 Wi-Fi、導航王、音樂。用電池的手機等五分鐘後讓螢幕可以休眠，接電源的安卓盒子保持亮著。要舊的自動關閉可在設定選「90 秒後關閉」。
- 設定頁：C4／導航和音樂／畫面／檢查四組。「iPad 的 Neural Engine Only」改名「C4 支援 Neural Engine Only」。
- Tony 16:26（f69b7a89）把設定鍵改成一頁大按鈕，NaviPilot 放在第一個。同時修正：在左右分割或車機版面按「貼膜中心」會立刻被外掛切回駕駛視覺而打不開（v49 在該版上有這個問題）。
- 移除：導航王左右並排、全景＋導航王浮動（使用者的 ETION 盒子開不了，浮動視窗還會擋住觸控）、360° 雷達／Mapbox 3D（車上沒有後方與角雷達資料，Mapbox 需另外申請金鑰）、導航來源 C4／獨立與語音提醒（只屬於舊的獨立導航）、AI Vision 入口（只在舊影像頁能用）。程式碼仍在重放步驟內，需要時可恢復入口。
- 建置檔：57 段壓縮腳本改放同一個封存檔，504 KB → 387 KB；每段仍以 SHA-256 核對，內容未變。
- 已測：Tony 1/2 17:21（b64f27a3）與 16:26 的頁面上，設定頁六種尺寸、貼膜中心、C4 音量與 iPad 流程、導航王按鈕、音樂、並排、全景、倒車鏡頭；較舊的 16:08 頁面也能開。等待畫面看過五種尺寸。新增的單元測試通過，本機重放 64 步全過且原始碼一致。
- 未測：真的 C4 重新開機／關機、安卓盒子上的等待畫面與自動搜尋。
- Actions https://github.com/thomas791122-spec/navipilot/actions/runs/53279262398 已 success；簽章憑證與 v49 相同，可直接覆蓋安裝。APK SHA-256 `6740656d597a04550cd65880dd81e00cea8ba929d3ab4a4919163a940cd0ffff`。
