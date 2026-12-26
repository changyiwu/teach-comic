# teach-comic

> 跨 Agent 的專案藍圖（AGENTS.md 開放標準），每個 session 都會讀。Claude Code 由 `CLAUDE.md` 的 `@AGENTS.md` 載入本檔。

## 專案簡介

全域技能 `comic` 的正本（`skills/comic/`）：把教材重點做成直式 4:5、2×2 的教學四格漫畫。生圖階段畫出空白對話泡，Python＋Pillow 腳本再依 JSON 把中文排進泡裡，固定保留 `raw → normalized → final` 三個階段。`teach-math-web` 固定調用它產生課前暖身漫畫。

## 待辦

- [ ] 確認生圖品質等級（`draw` 技能預設 `low`），評估是否整批改用 `medium`

## 專案專屬規則

- 動工前先完整讀 `skills/comic/SKILL.md`。漫畫規格、對話泡與 JSON 座標的規則只寫在那裡，本檔與 README 不重抄。
- `skills/comic/references/math-notation.md` 與 `shared_check.py` 是共用副本（列在 `shared-tools.lock.json`），不就地改；`python shared_check.py` 檢查有沒有被改過。
- 對話泡一律由生圖階段畫出，腳本只排字。泡不堪用就重生原圖，不要用腳本補畫框。
- 原始生圖不可被後製腳本覆寫；衍生檔用 `_normalized`、`_final` 後綴。
- `output/` 裡的 `_raw.png`、`_bubbles.json`、`_prepped.png` 是付費生成且只有這一份，不可刪。
- 呼叫腳本前先跑 `SKILL.md` 第 0 步取得直譯器與技能目錄的絕對路徑，不要沿用相對路徑。
- 改了 `skills/comic/scripts/` 的程式後，用 `file-toolkit` 共用環境的 python 跑 `skills/comic/tests/test_captions.py`。
- 改了腳本的旗標或 JSON 欄位，要對 `SKILL.md` 與 README 全文搜尋舊寫法，不能只改程式碼區塊。
- 技能只改本專案的原始檔，改完說「同步技能」交給 `skill-sync`；不要直接編輯各家 Agent 的全域副本。
- Windows 與 macOS 都要能跑，四家 Agent（Claude Code／Codex／OpenCode／Antigravity）對等。PowerShell 一律 pwsh 7，組路徑用 `Join-Path` 加正斜線（mac 上反斜線會讓 `Test-Path` 靜默回 `False`）。
- 不 commit 金鑰、token、密碼；不儲存學生真名，只用班級代號與座號。

## 工作約定

- 同步：GitHub `changyiwu/teach-comic`（公開）；Obsidian 筆記 `teach-comic/專案工作流程.md`。
- 開工先讀 `handoff.md`，收工整份重寫。它不進 git，只放下一個 session 要用的事。
- 本檔只放長期有效的規則。歷史、決策理由、踩坑經過寫 Obsidian 筆記，或看 `git log`。
- 回應與文件用繁體中文。產出放 `output/`，不進 git。
