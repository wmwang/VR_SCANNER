# VB to Java Migration AI Toolkit

一套 AI 驅動的工具，用於將 VB 專案遷移到 Java Clean Architecture。

## 功能特色

- 🔍 **VB 程式碼解析** - AST 解析 VB 檔案結構
- 📊 **SQL/Schema 萃取** - 從程式碼反推資料庫結構
- 🧠 **業務邏輯提取 (BLE)** - 分離業務意圖與技術實作
- ☕ **Java 程式碼生成** - 轉譯為 Clean Architecture 代碼
- ✅ **行為驗證** - 確保遷移正確性

## 專案結構

```
vb-to-java-toolkit/
├── src/
│   ├── parsers/          # VB 程式碼解析器
│   ├── extractors/       # SQL/Schema/BLE 萃取器
│   ├── generators/       # Java 程式碼生成器
│   ├── verifiers/        # 行為驗證器
│   ├── llm/              # LLM 客戶端
│   └── api/              # FastAPI 服務
├── examples/             # 示範 VB 專案
├── tests/                # 測試
└── docs/                 # 文件
```

## 快速開始

```bash
# 安裝依賴
poetry install

# 啟動服務
poetry run uvicorn src.api.main:app --reload
```

## 授權

MIT License
