# BH13 外架檢討 3D：AI 協作規則

Cesium + Google Photorealistic 3D Tiles + BH13 模型（bh13.glb）＋外架、托架、上下設備、塔吊、圍籬的單頁 3D 檢討工具。
部署在 GitHub Pages（`.nojekyll`），沒有 build 步驟，改完檔案就是成品。

## 1. 檔案地圖

| 檔案 | 用途 | 能不能讀 |
|---|---|---|
| `index.html` | 頁面骨架、UI（HTML）、主程式（JS） | ⚠️ 禁止整份 Read，先 grep 定位，只讀局部 |
| `css/style.css` | 全部樣式（原本 `<style>` 的內容） | ✅ 可讀，建議用 grep 找 selector 後讀局部 |
| `data/meta.js` | `const META`：定位錨點 anchor、offset、線段 lines（約 1.4 KB） | ✅ 可讀，**不可修改** anchor/offset |
| `data/scaf.js` | `const SCAF`：外架/托架/樓梯/跨距等資料（單行約 40 萬字元） | ⛔ 禁止整份讀取；只能用 node 查欄位 |
| `bh13.glb` | 建物 3D 模型（約 11 MB，二進位） | ⛔ 禁止讀取 |
| `key.js` | `window.BH13_KEY` Google API 金鑰 | ⛔ 禁止讀取、禁止印出 |
| `README.md` | 專案說明與網址 | ✅ |
| `STATUS.md` | 目前進度與驗證紀錄 | ✅ |
| `tasks.json` | 待辦/驗收清單（`passes` 欄位） | ✅ |

載入順序（`index.html` 內）：主題腳本 → Cesium → `css/style.css` → UI 腳本 → `key.js` → `data/meta.js` → `data/scaf.js` → 主程式。
`META`、`SCAF` 是 classic script 的全域 `const`，主程式直接取用；**不要**改成 module 或改變載入順序。

查 SCAF 的方法（不要印整份）：
```bash
node -e 'const vm=require("vm"),fs=require("fs"),c=vm.createContext({});vm.runInContext(fs.readFileSync("data/scaf.js","utf8"),c);console.log(vm.runInContext("Object.keys(SCAF)",c))'
```

## 2. index.html 功能區段表

行號會隨修改變動，**以 grep 結果為準**：`grep -n "// ----------\|// =====" index.html`

| 約略行號 | 區段 / 標記 | 功能說明 |
|---|---|---|
| 9–19 | 主題初始化 `<script>` | 從 localStorage 讀 `bh13_theme`，設定深/淺色主題 |
| 20–21 | Cesium 載入 | CDN `cesium@1.123.0` |
| 23 | `<link href="css/style.css">` | 樣式（已拆出） |
| 26–386 | `<body>` UI | `#cz` 地圖容器、`#top`、`#dock`、`#panel` 各分頁、`#meas`、`#camBar`/`#camPrev` 取景、`#keyDlg` 金鑰對話框 |
| 387–588 | UI 腳本 `<script>` | 5 分頁切換、手機抽屜、Quick View、range 滑桿填色、微調按鈕/長按/方向鍵 |
| 589–591 | 外部資料 | `key.js`、`data/meta.js`、`data/scaf.js` |
| 592~ | 主程式 `<script>` | 金鑰對話框、`start()` 建立 Viewer、光照、北側拆除舊建物遮罩、取地面高程 |
| 672 | `// ---------- 鷹架（框式施工架…）` | 外架總開關與基本參數 |
| 681 | `// ---------- 建物樓層（節點名「棟\|層\|材質」）` | 載入 bh13.glb、依棟/樓層切分顯示、景觀平台、`bldVis`、`offsetRing` 等外架幾何 |
| 1342 | `// ===== 依 143-30 T1-A2 逐層平面圖…繪製外架` | 依逐層平面框架配置畫外架（A 棟 R1F=25～PRF=28、B 棟 R1F=26～PRF=29），含托架、上下設備 |
| 1992 | `// ---------- 塔吊・施工電梯` | 塔吊與施工電梯（位置依簡報 p.23～25；s=沿惠中路、d=垂直往內） |
| 2102 | `// ---------- 圍籬・洗車台・出入口・工務所` | 依 dwg 實尺座標建置（誤差 < 1 cm） |
| 2393 | `// ---------- 位置校正` | 模型位置微調 UI（offset 顯示/調整） |
| 2413 | `// ---------- 危評 3D 剖面檢討` | 對齊基地 31.3° 主軸的剖切，同步裁切建物、外架、托架、上下設備、塔吊 |
| 2608 | `// ---------- 相機：取景框＋高解析截圖` | 取景框、超取樣高解析截圖 |

## 3. 修改流程（省 token）

1. **grep 找位置**：`grep -n "關鍵字" index.html`（或 css/style.css）
2. **只讀前後約 80 行**：Read 加 `offset`/`limit`，或 `sed -n 'a,bp'`
3. **精準取代**：用 Edit（old_string 要唯一），不要整份重寫
4. **驗證**：把所有 inline `<script>` 與 `data/*.js` 依順序合併後跑 `node --check`
   ```bash
   python3 -c "
   import re;h=open('index.html').read();i=h.index('<script src=\"data/meta.js\">')
   b=re.findall(r'<script>(.*?)</script>',h[:i],re.S);a=re.findall(r'<script>(.*?)</script>',h[i:],re.S)
   open('/tmp/all.js','w').write('\n;\n'.join(b+[open('data/meta.js').read(),open('data/scaf.js').read()]+a))"
   node --check /tmp/all.js && echo OK
   ```
5. 更新 `STATUS.md`；需要上線確認的項目寫進 `tasks.json`

## 4. 紅線

- ⛔ 禁止整份讀取 `data/scaf.js`、`bh13.glb`、`key.js`（金鑰也不可印出、不可寫進 commit 訊息）
- ⛔ 不可修改座標系、單位（公尺）、`META.anchor`、`META.offset`
- ⛔ 不可改 script 載入順序，不可把 `META`/`SCAF` 改成 ES module
- ❓ 資訊不足（尺寸、樓層、圖面版次、位置）就提問，**不要自己假設數值**
