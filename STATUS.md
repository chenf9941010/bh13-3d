# STATUS

## 2026-12-02 拆檔（分支 split-files）

目的：降低之後修改 index.html 的 token 用量。

| 檔案 | 拆檔前 | 拆檔後 |
|---|---|---|
| index.html | 628,263 bytes / 4,076 行 | 194,646 bytes / 2,683 行 |
| data/meta.js | — | 1,445 bytes（原 `const META` 行） |
| data/scaf.js | — | 401,248 bytes（原 `const SCAF` 行） |
| css/style.css | — | 31,020 bytes（原 `<style>` 內容） |

變更：
- `<style>…</style>` → `<link rel="stylesheet" href="css/style.css">`
- 主程式 `<script>` 前插入 `<script src="data/meta.js">`、`<script src="data/scaf.js">`

驗證（全部通過）：
- 還原比對：拆出內容放回原位，與 HEAD (a90ebbb) 的 index.html 逐字相同 → `True`
- 所有 script 依載入順序合併後 `node --check` → 通過
- node 載入 data/*.js：`META`、`SCAF` 皆為 object；anchor = [120.64370493424134, 24.159701045914026]、offset = [8.13, -5.3]；SCAF.towers = B、A

未驗證：瀏覽器實際畫面（需上線後確認，見 tasks.json）。
