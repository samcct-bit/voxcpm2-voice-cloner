# VoxCPM2 Voice Cloner 專案開發筆記

## 🎯 專案狀態與進度
* **當前狀態**：專案已初始化，環境安裝完成，且已成功生成語音。已封裝為全域 TTS 技能供後續其他專案直接啟用。
* **進度比例**：100% (基礎安裝與測試完畢)

## 📋 踩坑記錄與解決方案
### 1. PowerShell 腳本中文解析錯誤 (TerminatorExpectedAtEndOfString)
* **原因**：`install.ps1` 包含中文註解且存檔為無 BOM 的 UTF-8 格式，導致 Windows PowerShell 依 ANSI 解碼時發生位元截斷錯誤。
* **解法**：使用 Python 將 `install.ps1` 轉存為帶 BOM 的 **UTF-8 with BOM** 格式，問題即順利解決。

### 2. 記憶體不足載入失敗 (OSError: [WinError 1455])
* **原因**：本機 RAM 僅 8GB（可用實體記憶體約 4.8GB），而模型權重達 4.7GB。PyTorch 預設的 `safetensors.torch.load_file` 採 `mmap` (記憶體對應) 方式載入，在載入期間會與 instantiated 的模型權重產生雙倍記憶體佔用 (~9.4GB)，導致分頁檔空間不足而崩潰。
* **解法**：
  - 修改 `.venv\Lib\site-packages\voxcpm\model\voxcpm.py` 與 `voxcpm2.py` 中的載入機制。
  - 改用 `safetensors.torch.safe_open` 搭配 `backend="pread"`（停用 mmap，依序讀取）。
  - 使用「原地複製 (In-place copy)」方式，逐一讀取 tensor 後以 `copy_()` 寫入 `model.state_dict()` 中，省去一次性載入整個 state_dict 的記憶體開銷，達成超低記憶體峰值的載入流程。

## 🚀 明日 / 後續下一步
1. **GPU 加速研究**：若有硬體升級機會（NVIDIA CUDA GPU 或 Intel Arc XPU），可切換至 GPU 模式，RTF 將可大幅下降至 0.3~2.0。
2. **多聲音對話測試**：使用 `dialogue.py` 進行多角色（如：三師爸、三帥媽）對話生成。
