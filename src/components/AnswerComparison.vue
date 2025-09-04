<template>
  <div class="answer-comparison">
    <!-- Loading State -->
    <div v-if="isLoading" class="loading-section">
      <div class="loading-spinner"></div>
      <p>載入數據中...</p>
    </div>

    <!-- Error State -->
    <div v-else-if="error" class="error-section">
      <h2>載入失敗</h2>
      <p>{{ error }}</p>
      <button class="retry-btn" @click="loadData">重試</button>
    </div>

    <!-- Main Content -->
    <div v-else-if="currentQuestion && !isAllQuestionsAnswered">
      <div class="question-section">
        <h2>問題 {{ currentIndex + 1 }} / {{ totalQuestions }}</h2>
        <div class="question-content">
          {{ currentQuestion.question }}
        </div>
      </div>

      <div class="answers-section">
        <!-- 評分指引按鈕 -->
        <div class="guidance-tooltip">
          <div class="guidance-btn">📋 評分指引</div>
          <div class="guidance-content">
            <h4>評分指引</h4>
            <p>我們請您針對兩個系統的回答進行綜合比較。</p>
            <p>這個比較的目的是要了解在實際應用中，您會更傾向於使用哪一個系統。請將兩者的回答視為一個整體，並考量以下幾個面向：</p>
            <ul>
              <li><strong>內容品質：</strong> 哪一個回答更準確、更完整，且沒有錯誤或不當的資訊？</li>
              <li><strong>個人化程度：</strong> 哪一個回答更貼近您的個人情況，例如：是否參照了您的學籍資訊或選課紀錄，並給出了個人化的建議？</li>
              <li><strong>語氣與格式：</strong> 哪一個回答的表達方式更自然、更有條理，且更容易閱讀？</li>
              <li><strong>實用性：</strong> 哪一個回答對解決您的問題更有實質的幫助？</li>
            </ul>
          </div>
        </div>

        <div class="answer-card answer-a">
          <div class="answer-header">
            <!-- <h3>答案 A {{ currentQuestion.isRAGFirst ? '(RAG)' : '(Multi-tool Agent)' }}</h3> -->

             <h3>答案 A</h3>
            <button 
              class="select-btn" 
              :class="{ active: selectedAnswer === 'A' }"
              @click="selectAnswer('A')"
            >
              選擇 A
            </button>
          </div>
          <div class="answer-content">
            {{ currentQuestion.answerA }}
          </div>
        </div>

        <div class="answer-card answer-b">
          <div class="answer-header">
            <!-- <h3>答案 B {{ currentQuestion.isRAGFirst ? '(Multi-tool Agent)' : '(RAG)' }}</h3> -->
             <h3>答案 B</h3>
            <button 
              class="select-btn" 
              :class="{ active: selectedAnswer === 'B' }"
              @click="selectAnswer('B')"
            >
              選擇 B
            </button>
          </div>
          <div class="answer-content">
            {{ currentQuestion.answerB }}
          </div>
        </div>
      </div>

      <div class="tie-section">
        <button 
          class="tie-btn" 
          :class="{ active: selectedAnswer === 'Tie' }"
          @click="selectAnswer('Tie')"
        >
          平手 (Tie)
        </button>
      </div>

      <!-- 評分表單 -->
      <div class="rating-section">
        <div class="rating-section-header">
          <h3>請為兩個答案分別評分 (1-5分) <span class="required-label">（必填）</span></h3>
        </div>
        
        <!-- 評分內容 -->
        <div class="rating-content">
          <!-- 評分指引按鈕 -->
          <div class="rating-guidance-tooltip">
          <div class="rating-guidance-btn">📊 評分項目說明</div>
          <div class="rating-guidance-content">
            <h4>評分項目</h4>
            
            <div class="rating-criteria">
              <h5>整體評分（Overall）：</h5>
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
              <h5>精準度（Accuracy）：</h5>
              <p>系統 A/B 的回答在事實上是否正確？</p>
              <ul>
                <li><strong>1 分：</strong> 包含嚴重錯誤或不實資訊。</li>
                <li><strong>2 分：</strong> 有部分錯誤或不完整，需要額外查證。</li>
                <li><strong>3 分：</strong> 大致正確但有小瑕疵或遺漏。</li>
                <li><strong>4 分：</strong> 完全正確。</li>
                <li><strong>5 分：</strong> 完全正確且提供額外有價值的資訊。</li>
              </ul>
            </div>

            <div class="rating-criteria">
              <h5>個人化（Personalization）：</h5>
              <p>您認為系統 A/B 的回答是否有針對您的個人需求（例如：您的選課紀錄、學籍資訊）進行客製化？</p>
              <ul>
                <li><strong>1 分：</strong> 完全沒有。 答案是通用的、制式的，完全沒有考慮您的個人情境。</li>
                <li><strong>2 分：</strong> 很少。 答案只有極少的個人化跡象，幾乎可以套用在任何使用者身上。</li>
                <li><strong>3 分：</strong> 部分有。 答案提及了您的個人情境，但沒有深入分析或應用，個人化程度有限。</li>
                <li><strong>4 分：</strong> 有。 答案能有效結合您的個人資訊，給出客製化的回答。</li>
                <li><strong>5 分：</strong> 非常高。 答案精準且深入地應用了您的個人資訊，給出了高度客製化且極具價值的建議。</li>
              </ul>
            </div>
          </div>
        </div>
        
        <div class="rating-grid">
          <!-- 答案 A 評分 -->
          <div class="rating-card">
            <!-- 答案 A 內容按鈕 -->
            <div class="rating-answer-tooltip">
              <div class="rating-answer-btn">📄 答案 A</div>
              <div class="rating-answer-popup">
                <h4>答案 A</h4>
                <div class="rating-answer-text">
                  {{ currentQuestion.answerA }}
                </div>
              </div>
            </div>
            
            <h4>答案 A 評分</h4>
            <div class="rating-item">
              <label :class="{ 'incomplete': answerARating.overall === 0 }">整體品質 (Overall):</label>
              <div class="rating-buttons">
                <button 
                  v-for="score in 5" 
                  :key="score"
                  class="rating-btn"
                  :class="{ active: answerARating.overall === score }"
                  @click="answerARating.overall = score"
                >
                  {{ score }}
                </button>
              </div>
            </div>
            <div class="rating-item">
              <label :class="{ 'incomplete': answerARating.accuracy === 0 }">準確性 (Accuracy):</label>
              <div class="rating-buttons">
                <button 
                  v-for="score in 5" 
                  :key="score"
                  class="rating-btn"
                  :class="{ active: answerARating.accuracy === score }"
                  @click="answerARating.accuracy = score"
                >
                  {{ score }}
                </button>
              </div>
            </div>
            <div class="rating-item">
              <label :class="{ 'incomplete': answerARating.relevance === 0 }">相關性 (Relevance):</label>
              <div class="rating-buttons">
                <button 
                  v-for="score in 5" 
                  :key="score"
                  class="rating-btn"
                  :class="{ active: answerARating.relevance === score }"
                  @click="answerARating.relevance = score"
                >
                  {{ score }}
                </button>
              </div>
            </div>
            <div class="rating-item">
              <label :class="{ 'incomplete': answerARating.personalization === 0 }">個人化 (Personalization):</label>
              <div class="rating-buttons">
                <button 
                  v-for="score in 5" 
                  :key="score"
                  class="rating-btn"
                  :class="{ active: answerARating.personalization === score }"
                  @click="answerARating.personalization = score"
                >
                  {{ score }}
                </button>
              </div>
            </div>
          </div>

          <!-- 答案 B 評分 -->
          <div class="rating-card">
            <!-- 答案 B 內容按鈕 -->
            <div class="rating-answer-tooltip">
              <div class="rating-answer-btn">📄 答案 B</div>
              <div class="rating-answer-popup">
                <h4>答案 B</h4>
                <div class="rating-answer-text">
                  {{ currentQuestion.answerB }}
                </div>
              </div>
            </div>
            
            <h4>答案 B 評分</h4>
            <div class="rating-item">
              <label :class="{ 'incomplete': answerBRating.overall === 0 }">整體品質 (Overall):</label>
              <div class="rating-buttons">
                <button 
                  v-for="score in 5" 
                  :key="score"
                  class="rating-btn"
                  :class="{ active: answerBRating.overall === score }"
                  @click="answerBRating.overall = score"
                >
                  {{ score }}
                </button>
              </div>
            </div>
            <div class="rating-item">
              <label :class="{ 'incomplete': answerBRating.accuracy === 0 }">準確性 (Accuracy):</label>
              <div class="rating-buttons">
                <button 
                  v-for="score in 5" 
                  :key="score"
                  class="rating-btn"
                  :class="{ active: answerBRating.accuracy === score }"
                  @click="answerBRating.accuracy = score"
                >
                  {{ score }}
                </button>
              </div>
            </div>
            <div class="rating-item">
              <label :class="{ 'incomplete': answerBRating.relevance === 0 }">相關性 (Relevance):</label>
              <div class="rating-buttons">
                <button 
                  v-for="score in 5" 
                  :key="score"
                  class="rating-btn"
                  :class="{ active: answerBRating.relevance === score }"
                  @click="answerBRating.relevance = score"
                >
                  {{ score }}
                </button>
              </div>
            </div>
            <div class="rating-item">
              <label :class="{ 'incomplete': answerBRating.personalization === 0 }">個人化 (Personalization):</label>
              <div class="rating-buttons">
                <button 
                  v-for="score in 5" 
                  :key="score"
                  class="rating-btn"
                  :class="{ active: answerBRating.personalization === score }"
                  @click="answerBRating.personalization = score"
                >
                  {{ score }}
                </button>
              </div>
            </div>
          </div>
        </div>

        </div>
      </div>

      <!-- 提交按鈕 -->
      <div class="submit-section">
        <button class="submit-rating-btn" @click="submitRating">
          提交評分並進入下一題
        </button>
      </div>

      <div class="progress-section">
        <span class="progress">
          {{ currentIndex + 1 }} / {{ totalQuestions }}
        </span>
      </div>

    </div>

    <!-- 完成頁面 -->
    <div v-else-if="isAllQuestionsAnswered" class="completion-section">
      <div class="completion-content">
        <h2>🎉 評分完成！</h2>
        <p>感謝您完成本次評分問卷。您的寶貴意見對我們的研究非常重要。</p>
        <p>請點擊下方按鈕下載評分結果，並將結果私訊給 prlin。</p>
        
        <div class="export-section">
          <button class="export-btn" @click="exportResults">
            📥 導出評分結果
          </button>
        </div>
        
        <div class="thank-you-message">
          <p><strong>再次感謝您的參與！</strong></p>
        </div>
      </div>
    </div>

    <!-- No Data State -->
    <div v-else class="no-data-section">
      <h2>沒有可用的問題</h2>
      <p>請檢查數據文件是否存在</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

interface Question {
  question: string
  answerA: string
  answerB: string
  isRAGFirst: boolean // 記錄 RAG 是否在左側
}

interface AnswerRating {
  overall: number // 0 表示未評分，1-5 表示評分
  accuracy: number
  relevance: number
  personalization: number
}

interface Judgment {
  questionIndex: number
  question: string
  selectedAnswer: 'A' | 'B' | 'Tie'
  actualAnswer: 'A' | 'B' | 'Tie' // 記錄實際選擇的答案類型
  answerARating: AnswerRating
  answerBRating: AnswerRating
  timestamp: string
}

const questions = ref<Question[]>([])
const judgments = ref<Judgment[]>([])
const currentIndex = ref(0)
const selectedAnswer = ref<'A' | 'B' | 'Tie' | null>(null)
const isLoading = ref(true)
const error = ref<string | null>(null)

// 評分狀態
const answerARating = ref<AnswerRating>({
  overall: 0,
  accuracy: 0,
  relevance: 0,
  personalization: 0
})

const answerBRating = ref<AnswerRating>({
  overall: 0,
  accuracy: 0,
  relevance: 0,
  personalization: 0
})




const currentQuestion = computed(() => questions.value[currentIndex.value])
const totalQuestions = computed(() => questions.value.length)

// 檢查是否所有問題都已回答
const isAllQuestionsAnswered = computed(() => {
  if (totalQuestions.value === 0) return false
  return judgments.value.length === totalQuestions.value
})

// 載入數據
const loadData = async () => {
  try {
    isLoading.value = true
    error.value = null
    
    const [ragResponse, multiToolResponse] = await Promise.all([
      fetch('/rag_answer-human.json'),
      fetch('/multi-tool-agent_answer-human.json')
    ])
    
    if (!ragResponse.ok) {
      throw new Error(`無法載入 RAG 數據: ${ragResponse.status}`)
    }
    
    if (!multiToolResponse.ok) {
      throw new Error(`無法載入 Multi-tool Agent 數據: ${multiToolResponse.status}`)
    }
    
    const ragData = await ragResponse.json()
    const multiToolData = await multiToolResponse.json()
    
    // 合併數據並隨機決定位置
    questions.value = ragData.map((item: any, index: number) => {
      const isRAGFirst = Math.random() < 0.5 // 隨機決定 RAG 是否在左側
      const ragAnswer = item.answer
      const multiToolAnswer = multiToolData[index]?.answer || '無答案'
      
      const question = {
        question: item.question,
        answerA: isRAGFirst ? ragAnswer : multiToolAnswer,
        answerB: isRAGFirst ? multiToolAnswer : ragAnswer,
        isRAGFirst: isRAGFirst
      }
      
      // 調試信息
      console.log(`問題 ${index + 1}: isRAGFirst=${isRAGFirst}, A=${isRAGFirst ? 'RAG' : 'Multi-tool'}, B=${isRAGFirst ? 'Multi-tool' : 'RAG'}`)
      
      return question
    })
    
    isLoading.value = false
  } catch (err) {
    console.error('載入數據失敗:', err)
    error.value = err instanceof Error ? err.message : '載入數據時發生未知錯誤'
    isLoading.value = false
  }
}

// 選擇答案
const selectAnswer = (answer: 'A' | 'B' | 'Tie') => {
  selectedAnswer.value = answer
}

// 檢查評分是否完整
const isRatingComplete = (rating: AnswerRating) => {
  return rating.overall > 0 && rating.accuracy > 0 && rating.relevance > 0 && rating.personalization > 0
}

// 提交評分
const submitRating = () => {
  // 檢查是否已選擇答案
  if (!selectedAnswer.value) {
    alert('請先選擇較好的答案 (A、B 或平手)')
    return
  }
  
  // 檢查是否所有評分都已完成
  if (!isRatingComplete(answerARating.value) || !isRatingComplete(answerBRating.value)) {
    alert('請為兩個答案的所有維度進行評分後再提交')
    return
  }

  // 計算實際選擇的答案類型
  let actualAnswer: 'A' | 'B' | 'Tie'
  if (selectedAnswer.value === 'Tie') {
    actualAnswer = 'Tie'
  } else if (selectedAnswer.value === 'A') {
    actualAnswer = currentQuestion.value.isRAGFirst ? 'A' : 'B'
  } else { // selectedAnswer.value === 'B'
    actualAnswer = currentQuestion.value.isRAGFirst ? 'B' : 'A'
  }

  // 記錄評分
  const judgment: Judgment = {
    questionIndex: currentIndex.value,
    question: currentQuestion.value.question,
    selectedAnswer: selectedAnswer.value!,
    actualAnswer: actualAnswer,
    answerARating: { ...answerARating.value },
    answerBRating: { ...answerBRating.value },
    timestamp: new Date().toISOString()
  }
  judgments.value.push(judgment)
  
  // 重置評分表單
  resetRatings()
  
  // 自動進入下一題
  setTimeout(() => {
    nextQuestion()
    // 捲回頁面最上面
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }, 500) // 延遲 500ms 讓用戶看到提交結果
}

// 重置評分
const resetRatings = () => {
  answerARating.value = {
    overall: 0,
    accuracy: 0,
    relevance: 0,
    personalization: 0
  }
  answerBRating.value = {
    overall: 0,
    accuracy: 0,
    relevance: 0,
    personalization: 0
  }
}

// 自動進入下一題
const nextQuestion = () => {
  if (currentIndex.value < totalQuestions.value - 1) {
    currentIndex.value++
    loadCurrentJudgment()
  }
  // 如果是最後一題，不進入下一題，讓匯出按鈕顯示
}

// 載入當前題目的評分
const loadCurrentJudgment = () => {
  const judgment = judgments.value.find(j => j.questionIndex === currentIndex.value)
  selectedAnswer.value = judgment?.selectedAnswer || null
  
  if (judgment) {
    answerARating.value = { ...judgment.answerARating }
    answerBRating.value = { ...judgment.answerBRating }
  } else {
    resetRatings()
  }
}

// 導出結果
const exportResults = () => {
  const dataStr = JSON.stringify(judgments.value, null, 2)
  const dataBlob = new Blob([dataStr], { type: 'application/json' })
  const url = URL.createObjectURL(dataBlob)
  
  const link = document.createElement('a')
  link.href = url
  link.download = `judgment-results-${new Date().toISOString().split('T')[0]}.json`
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
  URL.revokeObjectURL(url)
}

onMounted(() => {
  loadData()
})
</script>

<style scoped>
.answer-comparison {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.question-section {
  margin-bottom: 30px;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 8px;
  border-left: 4px solid #007bff;
}

.question-section h2 {
  margin: 0 0 15px 0;
  color: #333;
  font-size: 1.5em;
}

.question-content {
  font-size: 1.1em;
  line-height: 1.6;
  color: #555;
  white-space: pre-wrap;
}

.answers-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 30px;
  position: relative;
}

/* 評分指引按鈕 */
.guidance-tooltip {
  position: absolute;
  top: -15px;
  left: -15px;
  z-index: 1000;
}

.guidance-btn {
  padding: 12px 20px;
  background: #007bff;
  color: white;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  font-size: 1.1em;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(0, 123, 255, 0.3);
  display: flex;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
}

.guidance-btn:hover {
  background: #0056b3;
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(0, 123, 255, 0.4);
}

.guidance-content {
  position: absolute;
  top: 50px;
  left: 0;
  width: 450px;
  background: white;
  border: 2px solid #007bff;
  border-radius: 12px;
  padding: 25px;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.15);
  opacity: 0;
  visibility: hidden;
  transform: translateY(-10px);
  transition: all 0.3s ease;
  z-index: 1001;
}

.guidance-tooltip:hover .guidance-content {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.guidance-content h4 {
  margin: 0 0 15px 0;
  color: #007bff;
  font-size: 1.3em;
  font-weight: 600;
}

.guidance-content p {
  margin: 0 0 12px 0;
  color: #555;
  line-height: 1.6;
  font-size: 1em;
}

.guidance-content ul {
  margin: 15px 0 0 0;
  padding-left: 20px;
}

.guidance-content li {
  margin-bottom: 12px;
  color: #555;
  line-height: 1.6;
  font-size: 1em;
}

.guidance-content strong {
  color: #333;
  font-weight: 600;
}

.answer-card {
  border: 2px solid #e9ecef;
  border-radius: 8px;
  padding: 20px;
  background: white;
  transition: all 0.3s ease;
}

.answer-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.answer-a {
  border-left: 4px solid #28a745;
}

.answer-b {
  border-left: 4px solid #dc3545;
}

.answer-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.answer-header h3 {
  margin: 0;
  color: #333;
  font-size: 1.2em;
}

.select-btn {
  padding: 8px 16px;
  border: 2px solid #007bff;
  background: white;
  color: #007bff;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
  transition: all 0.3s ease;
}

.select-btn:hover {
  background: #007bff;
  color: white;
}

.select-btn.active {
  background: #007bff;
  color: white;
}

.answer-content {
  line-height: 1.6;
  color: #555;
  white-space: pre-wrap;
  max-height: 400px;
  overflow-y: auto;
}

.tie-section {
  text-align: center;
  margin-bottom: 30px;
}

.tie-btn {
  padding: 12px 24px;
  border: 2px solid #6c757d;
  background: white;
  color: #6c757d;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
  font-size: 1.1em;
  transition: all 0.3s ease;
}

.tie-btn:hover {
  background: #6c757d;
  color: white;
}

.tie-btn.active {
  background: #6c757d;
  color: white;
}

.progress-section {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 30px;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 8px;
}

.progress {
  font-weight: 600;
  color: #333;
  font-size: 1.1em;
}

/* 完成頁面樣式 */
.completion-section {
  text-align: center;
  padding: 60px 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 12px;
  margin: 30px 0;
  color: white;
}

.completion-content {
  max-width: 600px;
  margin: 0 auto;
}

.completion-content h2 {
  margin: 0 0 20px 0;
  font-size: 2.5em;
  font-weight: 700;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.completion-content p {
  margin: 0 0 15px 0;
  font-size: 1.2em;
  line-height: 1.6;
  opacity: 0.9;
}

.export-section {
  margin: 30px 0;
}

.export-btn {
  padding: 15px 30px;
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

.export-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-3px);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.3);
}

.thank-you-message {
  margin-top: 30px;
  padding: 20px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.thank-you-message p {
  margin: 0;
  font-size: 1.1em;
  font-weight: 500;
}

/* Loading State */
.loading-section {
  text-align: center;
  padding: 60px 20px;
  color: #666;
}

.loading-spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #007bff;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin: 0 auto 20px;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* Error State */
.error-section {
  text-align: center;
  padding: 60px 20px;
  background: #f8d7da;
  border: 1px solid #f5c6cb;
  border-radius: 8px;
  color: #721c24;
  margin: 20px;
}

.error-section h2 {
  margin: 0 0 15px 0;
  color: #721c24;
}

.retry-btn {
  padding: 10px 20px;
  border: 2px solid #dc3545;
  background: #dc3545;
  color: white;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
  margin-top: 15px;
  transition: all 0.3s ease;
}

.retry-btn:hover {
  background: #c82333;
  border-color: #c82333;
}

/* No Data State */
.no-data-section {
  text-align: center;
  padding: 60px 20px;
  color: #666;
}

.no-data-section h2 {
  margin: 0 0 15px 0;
  color: #333;
}

/* Rating Section Styles */
.rating-section {
  margin: 30px 0;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 8px;
  border: 2px solid #e9ecef;
  position: relative;
}

/* 評分指引按鈕 */
.rating-guidance-tooltip {
  position: absolute;
  top: -15px;
  right: -15px;
  z-index: 1000;
}

.rating-guidance-btn {
  padding: 12px 20px;
  background: #28a745;
  color: white;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  font-size: 1.1em;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(40, 167, 69, 0.3);
  display: flex;
  align-items: center;
  gap: 8px;
  white-space: nowrap;
}

.rating-guidance-btn:hover {
  background: #218838;
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(40, 167, 69, 0.4);
}

.rating-guidance-content {
  position: absolute;
  top: 50px;
  right: 0;
  width: 500px;
  max-height: 600px;
  overflow-y: auto;
  background: white;
  border: 2px solid #28a745;
  border-radius: 12px;
  padding: 25px;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.15);
  opacity: 0;
  visibility: hidden;
  transform: translateY(-10px);
  transition: all 0.3s ease;
  z-index: 1001;
}

.rating-guidance-tooltip:hover .rating-guidance-content {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.rating-guidance-content h4 {
  margin: 0 0 20px 0;
  color: #28a745;
  font-size: 1.4em;
  font-weight: 600;
  text-align: center;
}

.rating-criteria {
  margin-bottom: 25px;
  padding-bottom: 20px;
  border-bottom: 1px solid #e9ecef;
}

.rating-criteria:last-child {
  border-bottom: none;
  margin-bottom: 0;
}

.rating-criteria h5 {
  margin: 0 0 10px 0;
  color: #333;
  font-size: 1.1em;
  font-weight: 600;
}

.rating-criteria p {
  margin: 0 0 15px 0;
  color: #555;
  line-height: 1.5;
  font-size: 0.95em;
}

.rating-criteria ul {
  margin: 0;
  padding-left: 20px;
}

.rating-criteria li {
  margin-bottom: 8px;
  color: #555;
  line-height: 1.5;
  font-size: 0.9em;
}

.rating-criteria strong {
  color: #28a745;
  font-weight: 600;
}

.rating-section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.rating-section h3 {
  margin: 0;
  color: #333;
  font-size: 1.3em;
  display: flex;
  align-items: center;
  gap: 8px;
}

.required-label {
  color: #dc3545;
  font-size: 0.9em;
  font-weight: 600;
}


.rating-content {
  animation: fadeIn 0.3s ease-in-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 提交按鈕區域 */
.submit-section {
  text-align: center;
  margin: 30px 0;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 8px;
  border: 2px solid #e9ecef;
}

.rating-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 20px;
}

.rating-card {
  background: white;
  border-radius: 8px;
  padding: 20px;
  border: 1px solid #dee2e6;
  position: relative;
}

/* 評分卡片中的答案內容按鈕 */
.rating-answer-tooltip {
  position: absolute;
  top: -10px;
  left: -10px;
  z-index: 1000;
}

.rating-answer-btn {
  padding: 8px 12px;
  background: #6c757d;
  color: white;
  border-radius: 20px;
  cursor: pointer;
  font-weight: 500;
  font-size: 0.9em;
  transition: all 0.3s ease;
  box-shadow: 0 2px 8px rgba(108, 117, 125, 0.3);
  display: flex;
  align-items: center;
  gap: 6px;
  white-space: nowrap;
}

.rating-answer-btn:hover {
  background: #5a6268;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(108, 117, 125, 0.4);
}

.rating-answer-popup {
  position: absolute;
  top: 35px;
  left: 0;
  width: 400px;
  max-height: 400px;
  overflow-y: auto;
  background: white;
  border: 2px solid #6c757d;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
  opacity: 0;
  visibility: hidden;
  transform: translateY(-10px);
  transition: all 0.3s ease;
  z-index: 1001;
}

.rating-answer-tooltip:hover .rating-answer-popup {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.rating-answer-popup h4 {
  margin: 0 0 15px 0;
  color: #6c757d;
  font-size: 1.2em;
  font-weight: 600;
}

.rating-answer-text {
  line-height: 1.6;
  color: #555;
  white-space: pre-wrap;
  font-size: 0.95em;
}

.rating-card h4 {
  margin: 0 0 15px 0;
  color: #333;
  font-size: 1.1em;
  text-align: center;
  padding-bottom: 10px;
  border-bottom: 1px solid #e9ecef;
}

.rating-item {
  margin-bottom: 15px;
}

.rating-item label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: #555;
  font-size: 0.9em;
}

.rating-item label.incomplete {
  color: #dc3545;
  font-weight: 600;
}

.rating-buttons {
  display: flex;
  gap: 5px;
  justify-content: center;
}

.rating-btn {
  width: 35px;
  height: 35px;
  border: 2px solid #6c757d;
  background: white;
  color: #6c757d;
  border-radius: 50%;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.9em;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.rating-btn:hover {
  background: #6c757d;
  color: white;
  transform: scale(1.1);
}

.rating-btn.active {
  background: #007bff;
  border-color: #007bff;
  color: white;
  transform: scale(1.1);
}



.submit-rating-btn {
  padding: 12px 24px;
  border: 2px solid #28a745;
  background: #28a745;
  color: white;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
  font-size: 1.1em;
  transition: all 0.3s ease;
}

.submit-rating-btn:hover {
  background: #218838;
  border-color: #218838;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(40, 167, 69, 0.3);
}

@media (max-width: 768px) {
  .answers-section {
    grid-template-columns: 1fr;
  }
  
  .rating-grid {
    grid-template-columns: 1fr;
  }
  
  .rating-btn {
    width: 30px;
    height: 30px;
    font-size: 0.8em;
  }
  
  .guidance-content {
    width: 320px;
    left: -50px;
  }
  
  .guidance-tooltip {
    top: -10px;
    left: 10px;
  }
  
  .guidance-btn {
    padding: 10px 16px;
    font-size: 1em;
  }
  
  .rating-guidance-content {
    width: 350px;
    right: -50px;
    max-height: 500px;
  }
  
  .rating-guidance-tooltip {
    top: -10px;
    right: 10px;
  }
  
  .rating-guidance-btn {
    padding: 10px 16px;
    font-size: 1em;
  }
  
  .rating-answer-popup {
    width: 300px;
    left: -50px;
    max-height: 300px;
  }
  
  .rating-answer-tooltip {
    top: -5px;
    left: 5px;
  }
  
  .rating-answer-btn {
    padding: 6px 10px;
    font-size: 0.8em;
  }
  
  .rating-section-header {
    flex-direction: column;
    gap: 10px;
    align-items: center;
  }
  
  .rating-section h3 {
    font-size: 1.1em;
    text-align: center;
  }
  
  
  .completion-section {
    padding: 40px 15px;
    margin: 20px 0;
  }
  
  .completion-content h2 {
    font-size: 2em;
  }
  
  .completion-content p {
    font-size: 1.1em;
  }
  
  .export-btn {
    padding: 12px 24px;
    font-size: 1.1em;
  }
  
  .thank-you-message {
    margin-top: 20px;
    padding: 15px;
  }
}
</style>
