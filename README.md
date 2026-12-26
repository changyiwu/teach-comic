# teach-comic

Agent 技能 `comic`：把教材重點做成適合電腦與手機閱讀的教學四格漫畫。

- 畫布直式 4:5，標準尺寸 1080×1350，2×2 四格。
- 生圖階段畫出空白對話泡（一般、思考、低語、大聲、旁白），不產生任何文字；中文由腳本依 JSON 排進泡裡，所以字一定清楚、不會有錯字。
- 每張漫畫保留三個檔：`_raw.png`（原圖）、`_normalized.png`（1080×1350）、`_final.png`（成品）。腳本不接受輸入與輸出同一個檔；要替換已存在的衍生檔得明確加 `--force`。

## 前置安裝

本技能要搭配基本必裝 repo **[teach-file-toolkit](https://github.com/changyiwu/teach-file-toolkit)**：腳本是 Python（Pillow），跑在它的 `file-toolkit` 技能提供的共用環境裡。請先照該 repo 的說明裝好 `file-toolkit`。

生圖用你的 Agent 手邊任何可用的生圖工具即可。**選用**：[agent-setup-guide](https://github.com/changyiwu/agent-setup-guide) 的 `draw` 技能；沒裝也不影響排字與標準化。

## 安裝

把 `skills/comic/` 整個資料夾複製到你的 Agent 的全域技能目錄（腳本與測試都在資料夾裡，複製後即可獨立運作）：

| Agent | 全域技能目錄 |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Antigravity | `~/.gemini/config/skills/` |

## 使用方式

對 Agent 說「把教材做成漫畫」「教材生四格漫畫」，並給它教材檔（`.txt`、`.md`、`.pdf`）或直接貼內容。Agent 會先列出重點與畫風選項讓你確認，再生圖、排字，成品放在當下工作目錄的 `output/`。

完整流程、生圖提示、JSON 欄位與腳本指令都在 [skills/comic/SKILL.md](skills/comic/SKILL.md)，這裡不重抄。

## 內容

- `skills/comic/SKILL.md`：工作流程（Agent 讀這份）。
- `skills/comic/references/math-notation.md`：國中數學的記號與寫法（共用副本，不就地改）。
- `skills/comic/scripts/normalize_comic.py`：把原圖標準化為 1080×1350。
- `skills/comic/scripts/add_captions_json.py`：驗證 JSON 並把中文排進泡裡。
- `skills/comic/scripts/comic_common.py`：字型解析、中文折行、泡型幾何（兩支腳本共用）。
- `skills/comic/tests/test_captions.py`：回歸測試。改了腳本後，照 `SKILL.md` 第 0 步取得直譯器路徑再執行。

## 平台支援

Windows 與 macOS 皆可（需要 pwsh 7 與 `file-toolkit` 的共用 Python 環境）。

中文字型依平台自動偵測（Windows 的 Microsoft JhengHei、macOS 的 PingFang、Linux 的 Noto Sans CJK）。找不到時會明確報錯，不會換成沒有中文字的預設字型。要指定字型就設環境變數 `COMIC_FONT`（粗體另設 `COMIC_FONT_BOLD`；沒有真粗體時以描邊模擬）。
