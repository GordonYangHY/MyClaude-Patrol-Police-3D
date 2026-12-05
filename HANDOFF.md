# 警車小巡邏 — 交接說明

## 專案概況
- 單檔 `index.html`，Three.js r128（cdnjs CDN 載入），無建置流程，直接用瀏覽器開啟即可。
- 風格：可愛卡通（MeshToonMaterial + 3 階 gradientMap、反向外殼描邊、粉彩色）。
- 主要為手機直向操作設計，也支援鍵盤（方向鍵/WASD、空白鍵警笛、H 喇叭）。
- 正式網址（GitHub Pages，HTTPS）：https://gordonyanghy.github.io/MyClaude-Patrol-Police-3D/ ，`main` 更新後約 1～2 分鐘自動部署；測試新版可在網址後加 `?v=N` 繞過快取。
- 另有 claude.ai artifact（警車小巡邏）預覽頁，但沙盒會擋動作感測器，重力方向盤在那裡不能用。

## 已完成
- 5x5 街區小鎮：道路網格（路中心 RC = ±24, ±72, ±120）、建築（canvas 窗戶貼圖 + 金字塔/平頂屋頂）、樹、花、公園與池塘、雲、邊界樹籬、中央警察局。
- 警車：藍白車身、車頂警示燈（開警笛時紅藍交替 + PointLight）、引擎蓋上的大眼睛（瞳孔隨方向盤移動）、笑臉、輪子轉動、車身傾斜/彈跳。
- 操作：畫面上的方向盤（拖曳旋轉、放開自動回正）、油門/煞車（可倒車）、自動前進開關、警笛、喇叭。
- 物理：簡化車輛模型，圓形對 AABB/圓形碰撞（建築、樹、池塘），撞擊有擠壓動畫與音效。
- 追車視角：平滑跟隨、被高建築擋住時自動拉近。
- 巡邏任務：金色星星 + 光柱，開到即得分並撒花；HUD 箭頭指向目標與距離。
- NPC 彩色小車：沿道路右側車道行駛，路口隨機轉彎，碰到玩家會暫停。
- 抓小偷任務：小偷車（面罩、錢袋、紅色倒三角標記）定時出現，路口選擇離玩家較遠的方向逃跑；開警笛會讓小偷變慢（16→10）；靠近 4.6 單位即抓到（撒花、計數 🦹）；80 秒或距離過遠 8 秒會逃走。
- 音效：WebAudio 合成（喇叭、警笛、提示音、碰撞聲），首次點擊後才初始化。

- **重力方向盤**（橫向手機）：🎮 開啟，轉動手機＝轉方向盤，逆時針＝左轉；手機轉 30° 打滿（`GYRO_FULL`），±2° 死區（`GYRO_DZ`）加平滑；開啟/進入橫向後的第一個有效感測器讀數當作正中，⟲ 可重新歸零。橫向版面：左下煞車、右下油門、中間小方向盤顯示，預設自動前進（關閉重力模式時恢復原設定）。細節：
  - 用 `deviceorientation` 的 beta/gamma 算「世界上方」在螢幕平面的方向，再取轉角（避開歐拉角奇異點），螢幕角度在進入橫向時固定（`gyro.refA`），轉彎途中 iOS 自動轉成直向也不會中斷或重新歸零。
  - iOS 需點按鈕授權 `DeviceOrientationEvent.requestPermission()`；沒有感測器（1.5 秒內無事件）會提示並維持觸控方向盤；手機平放讀不到角度時也維持觸控方向盤，直到有有效讀數才切換（`gyro.fresh`）。
  - 優先順序：鍵盤 > 重力方向盤（橫向且有有效讀數）> 觸控方向盤。
- 車輛不互相穿透：`slowFactor()` 跟車/禮讓（同車道前車必停、路口編號小的優先、卡 3.5 秒放行、玩家車也算障礙），`separateVehicles()` 兜底推開；玩家撞建築/樹/池塘有碰撞，撞 NPC 會被推開。
- 追車視角沿整段視線檢查被擋（用建築含屋頂的 `top` 高度比對），被擋就拉近；視窗失焦時清除按住的鍵盤狀態。
- 橫向短螢幕（高度 < 520px，例如手機橫向加瀏覽器網址列）開始畫面自動縮小；有 `apple-mobile-web-app-capable` 等 meta，用 Safari「加入主畫面」可全螢幕；已關閉 iOS 文字自動放大。

## 程式結構（index.html 內 `<script>`）
- `scene / toon materials / helpers`：`M(color)` 材質快取、`box()` `ball()` 含描邊。
- `ground & roads`、`facade textures`、`town pieces`、`blocks`：場景建立（用種子亂數 `rnd()` 讓小鎮固定）。
- `buildCar(opts)`：玩家、NPC、小偷共用的車輛模型。
- `updateNpc(n, dt)`：NPC 與小偷共用的道路行駛邏輯（`n.flee` 為真時走逃跑策略）。
- `thief`：`TH` 狀態機（idle → flee → caught/escape）、`spawnThief()`、`updateThief()`。
- `checkpoint`、`confetti`、`audio`、`UI / input`、`gyro steering`、`collisions`、`update(dt)`（主迴圈）。

## 可調參數
- 車速：`MAXF`（前進最高）、`MAXR`（倒車），轉向靈敏度在 `update()` 的 `yaw`。
- 小偷：`TH.timer`（首次出現秒數）、`speed`（16 / 開警笛 10）、`life`（80 秒）、抓捕距離 4.6。
- 世界邊界：`B = 128`。
- 重力方向盤：`GYRO_FULL`（打滿所需手機轉角，目前 30°，越小越靈敏）、`GYRO_DZ`（死區 2°）、`update()` 內平滑係數 `dt*18`。
- 車輛間距：`slowFactor()` 的 `LOOK`（偵測距離 10）、`GAP`（停車間距 4.8），`separateVehicles()` 的 3.7。

## 已知限制 / 待確認
- 效能與觸控手感：重力方向盤已在 iPhone 實機試玩過，手感確認 OK；其餘效能未做系統性實測。
- NPC 之間、NPC 與小偷之間的碰撞是「跟車/禮讓 + 推開」的簡化處理，不是真正的物理（沒有擠壓、反彈）。
- iOS 網頁無法鎖定橫向；轉彎途中的自動旋轉靠上述機制補救，若要完全免疫需做成原生 app 或請使用者開啟直向鎖定。
- GitHub Pages 需 repo 為 public（免費方案）。
- 單檔 HTML 較長，之後可拆成多個模組。

## 開發流程備忘
- 修改走分支 + PR，Codex 會自動 review 並留 inline comment；回應完修正後再合併（squash）。
- 本機/無頭測試：CDN 的 Three.js 可用 `npm pack three@0.128.0` 取得，用 Playwright 攔截 `three.min.js` 請求；重力方向盤可用 `window.dispatchEvent(new DeviceOrientationEvent('deviceorientation',{beta,gamma}))` 模擬（橫向、螢幕角度 90 時，beta=-30,gamma=-90 ≈ 手機逆時針 30°）。

## 下一步想法
- 行人與動物（揮手、過馬路）
- 限時挑戰 / 排行榜（需另行儲存）
- 多種小偷與難度、逮捕動畫
- 警局基地：補給、換車色與車貼
- 日夜與天氣、更多音效與背景音樂
- 重力方向盤：震動回饋、可調靈敏度滑桿、做成 PWA/原生 app 以鎖定橫向
