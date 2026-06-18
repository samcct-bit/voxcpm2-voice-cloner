# AntiGravity AI 工作規則 - VoxCPM2 Voice Cloner

本檔案定義了此專案的 AI 開發邊界、固定規則與指令。

## 📁 專案路徑與邊界

* **工作目錄**: `d:\2026antigravity_voice`
* **Python 虛擬環境**: `.\.venv\Scripts\python.exe`
* **錄音儲存路徑**: `voices/<聲音名稱>/`
  * `ref_voice.wav` - 參考音檔
  * `prompt.txt` - 錄音時朗讀的逐字稿
* **生成語音輸出**: `output/`

---

## ⚙️ AI 固定規則 (Do / Don't)

### Do:
1. **虛擬環境執行**：所有 Python 執行都必須使用虛擬環境中的直譯器：`.\.venv\Scripts\python.exe`。
2. **自然語言指令映射**：根據使用者說的內容，自動映射並執行對應工具：
   * 「用 OOO 的聲音說 XXX」 ➡️ 執行 `.\.venv\Scripts\python.exe clone.py "XXX" --voice OOO`
   * 「讓 A 和 B 對話」 ➡️ 編輯 `dialogue.py` 的對話清單後執行 `.\.venv\Scripts\python.exe dialogue.py`
   * 「有哪些聲音 / 語音」 ➡️ 檢查並列出 `voices/` 目錄下的資料夾。
   * 「我要錄新聲音 / 啟動錄音介面」 ➡️ 執行並啟動網頁端 `.\.venv\Scripts\python.exe app.py`，並提供 `http://127.0.0.1:7860` 網址給使用者。

### Don't:
1. **自動提交代碼**：**絕不**在沒有使用者核准的情況下，自動執行 `git add .`、`git commit`、`git pull` 或 `git push`。
2. **覆蓋設定**：不得無差別覆蓋使用者的客製化設定，若需要修改核心程式，需先提報。

---

## 🌅 開工與收工流程

* **開工 (Say "開工")**：讀取 `ANTIGRAVITY.md` ➡️ 執行 `git status` 與最近 commit 檢查 ➡️ 回報當前進度與建議的下一步。
* **收工 (Say "收工")**：安全性檢查（無敏感 Token 洩漏） ➡️ 執行 `git status` ➡️ 產生結構化 Commit 訊息並取得使用者確認後提交。
