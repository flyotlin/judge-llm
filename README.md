# 答案評分系統

這是一個用於比較 RAG 和 Multi-tool Agent 答案品質的前端評分系統。

## 功能特色

- 📊 **並排比較**: 同時顯示兩個答案，方便比較
- 🎯 **簡單評分**: 選擇 A、B 或 Tie 來評分
- 📝 **進度追蹤**: 顯示當前進度和已完成的評分
- 💾 **結果導出**: 將所有評分結果導出為 JSON 文件
- 📱 **響應式設計**: 支援桌面和移動設備

## 使用方法

1. **啟動開發服務器**:
   ```bash
   npm run dev
   ```

2. **訪問應用程序**: 打開瀏覽器訪問 `http://localhost:5173`

3. **開始評分**:
   - 閱讀問題和兩個答案
   - 選擇你認為更好的答案 (A: RAG, B: Multi-tool Agent, Tie: 平手)
   - 使用導航按鈕切換到下一題
   - 重複直到完成所有問題

4. **導出結果**: 點擊「導出評分結果」按鈕下載 JSON 文件

## 數據格式

### 輸入數據
- `rag_answer-human.json`: RAG 系統的答案
- `multi-tool-agent_answer-human.json`: Multi-tool Agent 的答案

### 輸出數據
導出的 JSON 文件包含以下格式：
```json
[
  {
    "questionIndex": 0,
    "question": "問題內容",
    "selectedAnswer": "A",
    "timestamp": "2024-01-01T00:00:00.000Z"
  }
]
```

## 技術棧

- Vue 3 + TypeScript
- Vite (構建工具)
- 響應式 CSS Grid/Flexbox

## 項目結構

```
src/
├── components/
│   └── AnswerComparison.vue  # 主要評分組件
├── App.vue                   # 主應用組件
├── main.ts                   # 應用入口
└── style.css                 # 全局樣式
```

## 開發

```bash
# 安裝依賴
npm install

# 啟動開發服務器
npm run dev

# 構建生產版本
npm run build

# 預覽生產版本
npm run preview
```