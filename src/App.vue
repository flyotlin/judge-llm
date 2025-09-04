<script setup lang="ts">
import { ref } from 'vue'
import AnswerComparison from './components/AnswerComparison.vue'

const showIntro = ref(true)

const startEvaluation = () => {
  showIntro.value = false
}
</script>

<template>
  <div class="app">
    <!-- 說明頁面 -->
    <div v-if="showIntro" class="intro-page">
      <header class="app-header">
        <h1>PRLIN 碩士論文</h1>
        
        <div class="intro-section">
          <p>感謝您參與本研究。您的意見對我們改進校園問答系統至關重要。</p>
          
          <p>本問卷的目的是評估兩個不同版本的校園問答系統（以下簡稱「系統 A」與「系統 B」）在回答校園相關問題時的表現。這兩個系統將針對同一個問題給出不同的回答。請您仔細閱讀兩個回答，並根據您的判斷進行評分。</p>
          
          <p>本問卷共有 <strong>18 題</strong>，您的回答僅用於學術研究。</p>
        </div>

        <div class="evaluation-types-section">
          <h2>評分類型說明</h2>
          <p>本問卷包含兩種評分類型：</p>
          
          <div class="evaluation-type">
            <h3>📋 基本比較（必填）</h3>
            <p>針對每個問題，您需要選擇您認為更好的回答：</p>
            <ul>
              <li><strong>內容品質：</strong> 哪一個回答更準確、更完整，且沒有錯誤或不當的資訊？</li>
              <li><strong>個人化程度：</strong> 哪一個回答更貼近您的個人情況，例如：是否參照了您的學籍資訊或選課紀錄，並給出了個人化的建議？</li>
              <li><strong>語氣與格式：</strong> 哪一個回答的表達方式更自然、更有條理，且更容易閱讀？</li>
              <li><strong>實用性：</strong> 哪一個回答對解決您的問題更有實質的幫助？</li>
            </ul>
          </div>

          <div class="evaluation-type">
            <h3>📊 詳細評分（選填）</h3>
            <p>您可以選擇性地為每個回答進行詳細評分（此部分預設折疊（選填），展開後則為必填），包含以下三個維度：</p>
            
            <div class="rating-criteria">
              <h4>整體評分（Overall）</h4>
              <p>您對系統 A/B 的回答整體滿意度為何？</p>
              <ul>
                <li><strong>1 分：</strong> 非常差。 答案包含嚴重錯誤或完全不符合問題需求，毫無幫助。</li>
                <li><strong>2 分：</strong> 差。 答案存在明顯錯誤或不完整，閱讀體驗不佳，幫助有限。</li>
                <li><strong>3 分：</strong> 普通。 答案大致正確且尚可接受，但未完全解決問題或提供突出之處。</li>
                <li><strong>4 分：</strong> 好。 答案完全正確且實用，能有效解決問題。</li>
                <li><strong>5 分：</strong> 非常好。 答案完全正確，且提供了超出預期的價值，讓您有很棒的使用體驗。</li>
              </ul>
            </div>

            <div class="rating-criteria">
              <h4>精準度（Accuracy）</h4>
              <p>系統 A/B 的回答在事實上是否正確？（需要時，請您於網路上檢索相關資訊進行核實）</p>
              <ul>
                <li><strong>1 分：</strong> 包含嚴重錯誤或不實資訊。</li>
                <li><strong>2 分：</strong> 有部分錯誤或不完整，需要額外查證。</li>
                <li><strong>3 分：</strong> 大致正確但有小瑕疵或遺漏。</li>
                <li><strong>4 分：</strong> 完全正確。</li>
                <li><strong>5 分：</strong> 完全正確且提供額外有價值的資訊。</li>
              </ul>
            </div>

            <div class="rating-criteria">
              <h4>個人化（Personalization）</h4>
              <p>您認為系統 A/B 的回答是否有針對您的個人需求（例如：您的個人資料、選課紀錄、學籍資訊，回答中基本上以 PRLIN 的資訊為主）進行客製化？</p>
              <ul>
                <li><strong>1 分：</strong> 完全沒有。 答案是通用的、制式的，完全沒有考慮您的個人情境。</li>
                <li><strong>2 分：</strong> 很少。 答案只有極少的個人化跡象，幾乎可以套用在任何使用者身上。</li>
                <li><strong>3 分：</strong> 部分有。 答案提及了您的個人情境，但沒有深入分析或應用，個人化程度有限。</li>
                <li><strong>4 分：</strong> 有。 答案能有效結合您的個人資訊，給出客製化的回答。</li>
                <li><strong>5 分：</strong> 非常高。 答案精準且深入地應用了您的個人資訊，給出了高度客製化且極具價值的建議。</li>
              </ul>
            </div>

            <div>
              <h4>注意事項</h4>
              <p>選擇後，請點選「提交」按鈕，才能進入下一題。</p>
              <p>最後會出現「匯出」按鈕，請點選後下載評分結果，並且私訊 prlin。</p>
            </div>
          </div>
        </div>
        
        <div class="start-section">
          <button class="start-btn" @click="startEvaluation">
            開始評分
          </button>
        </div>
      </header>
    </div>

    <!-- 評分頁面 -->
    <div v-else class="evaluation-page">
      <main class="app-main">
        <AnswerComparison />
      </main>
    </div>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.app-header {
  text-align: center;
  padding: 40px 20px;
  color: white;
}

.app-header h1 {
  margin: 0 0 10px 0;
  font-size: 2.5em;
  font-weight: 700;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.app-header p {
  margin: 0 0 15px 0;
  font-size: 1.1em;
  opacity: 0.9;
  line-height: 1.6;
}

.intro-section {
  margin: 30px 0;
  padding: 25px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.intro-section p {
  margin: 0 0 15px 0;
  font-size: 1.1em;
  line-height: 1.7;
}

.intro-section p:last-child {
  margin-bottom: 0;
  font-weight: 500;
  color: #fff;
}

.evaluation-types-section {
  margin: 30px 0;
  padding: 25px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.evaluation-types-section h2 {
  margin: 0 0 20px 0;
  color: #fff;
  font-size: 1.4em;
  font-weight: 600;
  text-align: center;
}

.evaluation-types-section > p {
  margin: 0 0 25px 0;
  font-size: 1.1em;
  line-height: 1.6;
  text-align: center;
}

.evaluation-type {
  margin-bottom: 30px;
  padding: 20px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.evaluation-type:last-child {
  margin-bottom: 0;
}

.evaluation-type h3 {
  margin: 0 0 15px 0;
  color: #fff;
  font-size: 1.2em;
  font-weight: 600;
}

.evaluation-type h4 {
  margin: 0 0 10px 0;
  color: #fff;
  font-size: 1.1em;
  font-weight: 600;
}

.evaluation-type p {
  margin: 0 0 15px 0;
  font-size: 1em;
  line-height: 1.6;
}

.evaluation-type ul {
  margin: 0;
  padding-left: 0;
  list-style: none;
}

.evaluation-type li {
  margin-bottom: 8px;
  font-size: 0.95em;
  line-height: 1.5;
  text-align: left;
}

.evaluation-type strong {
  color: #ffd700;
  font-weight: 600;
}

.rating-criteria {
  margin-bottom: 20px;
  padding: 15px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 6px;
  border-left: 3px solid #ffd700;
}

.rating-criteria:last-child {
  margin-bottom: 0;
}

.start-section {
  margin: 30px 0;
  text-align: center;
}

.start-btn {
  padding: 15px 40px;
  border: 3px solid #fff;
  background: rgba(255, 255, 255, 0.1);
  color: white;
  border-radius: 30px;
  cursor: pointer;
  font-weight: 600;
  font-size: 1.3em;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
}

.start-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-3px);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.3);
}

.instructions-section {
  margin: 20px 0;
  padding: 25px;
  background: rgba(255, 255, 255, 0.15);
  border-radius: 12px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.instructions-section h2 {
  margin: 0 0 15px 0;
  font-size: 1.4em;
  font-weight: 600;
  color: #fff;
}

.instructions-section p {
  margin: 0 0 15px 0;
  font-size: 1.1em;
  line-height: 1.6;
}

.instructions-section strong {
  color: #ffd700;
  font-weight: 700;
}

.instructions-section ul {
  margin: 0;
  padding-left: 20px;
  text-align: left;
  max-width: 800px;
  margin: 0 auto;
}

.instructions-section li {
  margin-bottom: 10px;
  font-size: 1.1em;
  line-height: 1.6;
}

.intro-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.evaluation-page {
  min-height: 100vh;
}

.app-main {
  padding: 0 20px 40px 20px;
}

@media (max-width: 768px) {
  .app-header {
    padding: 30px 15px;
  }
  
  .app-header h1 {
    font-size: 2em;
  }
  
  .intro-section,
  .instructions-section {
    margin: 20px 0;
    padding: 20px;
  }
  
  .intro-section p,
  .instructions-section p,
  .instructions-section li {
    font-size: 1em;
  }
  
  .instructions-section h2 {
    font-size: 1.2em;
  }
  
  .instructions-section ul {
    max-width: 100%;
  }
  
  .start-btn {
    padding: 12px 30px;
    font-size: 1.1em;
  }
  
  .evaluation-types-section {
    margin: 20px 0;
    padding: 20px;
  }
  
  .evaluation-types-section h2 {
    font-size: 1.2em;
  }
  
  .evaluation-type {
    margin-bottom: 20px;
    padding: 15px;
  }
  
  .evaluation-type h3 {
    font-size: 1.1em;
  }
  
  .evaluation-type h4 {
    font-size: 1em;
  }
  
  .evaluation-type p,
  .evaluation-type li {
    font-size: 0.9em;
  }
  
  .rating-criteria {
    margin-bottom: 15px;
    padding: 12px;
  }
}
</style>
