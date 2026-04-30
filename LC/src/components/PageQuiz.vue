<template>
  <div class="page page-quiz">
    <div class="bg-overlay"></div>
    <div class="page-content">
      <div class="header">
        <h2 class="title">知识问答</h2>
        <div class="stars">
          <span v-for="i in 5" :key="i" :class="['star', { active: i <= currentScore }]">⭐</span>
        </div>
      </div>
      
      <div v-if="!quizStarted" class="start-screen">
        <div class="quiz-icon">📝</div>
        <p>测试一下你对荔枝的了解程度！</p>
        <button class="start-btn" @click="startQuiz">开始答题</button>
      </div>
      
      <div v-else-if="!quizFinished" class="quiz-screen">
        <div class="question-progress">
          <span>第 {{ currentQuestion + 1 }} / {{ questions.length }} 题</span>
        </div>
        <div class="question-card">
          <h3>{{ questions[currentQuestion].question }}</h3>
          <div class="options">
            <button
              v-for="(option, index) in questions[currentQuestion].options"
              :key="index"
              :class="['option-btn', { selected: selectedAnswer === index, correct: showResult && index === questions[currentQuestion].answer, wrong: showResult && selectedAnswer === index && index !== questions[currentQuestion].answer }]"
              :disabled="showResult"
              @click="selectAnswer(index)"
            >
              <span class="option-label">{{ ['A', 'B', 'C', 'D'][index] }}</span>
              <span class="option-text">{{ option }}</span>
            </button>
          </div>
        </div>
        <button v-if="showResult" class="next-btn" @click="nextQuestion">
          {{ currentQuestion < questions.length - 1 ? '下一题' : '查看结果' }}
        </button>
      </div>
      
      <div v-else class="result-screen">
        <div class="result-icon">{{ resultIcon }}</div>
        <h3>{{ resultTitle }}</h3>
        <div class="result-stars">
          <span v-for="i in 5" :key="i" :class="['star', { active: i <= finalScore }]">⭐</span>
        </div>
        <p class="result-comment">{{ resultComment }}</p>
        <button class="restart-btn" @click="resetQuiz">再玩一次</button>
        <button class="back-btn" @click="goHome">返回首页</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const questions = [
  {
    question: '荔枝原产于哪里？',
    options: ['日本', '中国', '泰国', '越南'],
    answer: 1
  },
  {
    question: '荔枝属于什么科植物？',
    options: ['蔷薇科', '无患子科', '芸香科', '樟科'],
    answer: 1
  },
  {
    question: '以下哪个诗句是描写荔枝的？',
    options: ['接天莲叶无穷碧', '一骑红尘妃子笑', '春风又绿江南岸', '白日依山尽'],
    answer: 1
  },
  {
    question: '荔枝的含糖量大约是多少？',
    options: ['5%', '10%', '15-16%', '25%'],
    answer: 2
  },
  {
    question: '荔枝核有什么药用价值？',
    options: ['清热解毒', '理气止痛', '润肺止咳', '健脾养胃'],
    answer: 1
  }
]

const quizStarted = ref(false)
const quizFinished = ref(false)
const currentQuestion = ref(0)
const selectedAnswer = ref(-1)
const showResult = ref(false)
const currentScore = ref(0)
const finalScore = ref(0)

const resultIcon = computed(() => {
  if (finalScore.value === 5) return '🏆'
  if (finalScore.value >= 3) return '🎉'
  if (finalScore.value >= 1) return '💪'
  return '📚'
})

const resultTitle = computed(() => {
  if (finalScore.value === 5) return '满分！太厉害了！'
  if (finalScore.value >= 3) return '不错哦！继续加油！'
  if (finalScore.value >= 1) return '还需要努力！'
  return '再接再厉！'
})

const resultComment = computed(() => {
  if (finalScore.value === 5) return '你是真正的荔枝专家！对荔枝的了解非常深入！'
  if (finalScore.value === 4) return '优秀！你对荔枝有相当深入的了解！'
  if (finalScore.value === 3) return '良好！继续学习更多荔枝知识吧！'
  if (finalScore.value === 2) return '及格！还需要多了解一些荔枝知识！'
  if (finalScore.value === 1) return '加油！多看看荔枝介绍板块会有帮助！'
  return '别灰心！多学习一下荔枝知识再来挑战！'
})

const startQuiz = () => {
  quizStarted.value = true
}

const selectAnswer = (index) => {
  if (showResult.value) return
  selectedAnswer.value = index
  showResult.value = true
  if (index === questions[currentQuestion.value].answer) {
    currentScore.value++
  }
}

const nextQuestion = () => {
  if (currentQuestion.value < questions.length - 1) {
    currentQuestion.value++
    selectedAnswer.value = -1
    showResult.value = false
  } else {
    finalScore.value = currentScore.value
    quizFinished.value = true
  }
}

const resetQuiz = () => {
  quizStarted.value = false
  quizFinished.value = false
  currentQuestion.value = 0
  selectedAnswer.value = -1
  showResult.value = false
  currentScore.value = 0
  finalScore.value = 0
}

const goHome = () => {
  resetQuiz()
  window.dispatchEvent(new CustomEvent('goHome'))
}
</script>

<style scoped>
.page-quiz {
  background: linear-gradient(180deg, #e3f2fd 0%, #bbdefb 50%, #90caf9 100%);
  position: relative;
  overflow: hidden;
}

.bg-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url('../assets/lichibg2.png');
  background-size: cover;
  background-position: center;
  opacity: 0.15;
  pointer-events: none;
}

.title {
  font-size: 1.5rem;
  color: #1565c0;
  margin-bottom: 0.5rem;
}

.stars {
  font-size: 1.5rem;
}

.star {
  opacity: 0.3;
  transition: all 0.3s ease;
}

.star.active {
  opacity: 1;
  animation: starPop 0.3s ease;
}

@keyframes starPop {
  0% { transform: scale(0); }
  50% { transform: scale(1.3); }
  100% { transform: scale(1); }
}

.start-screen {
  text-align: center;
  padding: 2rem 1rem;
}

.quiz-icon {
  font-size: 4rem;
  margin-bottom: 1.5rem;
}

.start-screen p {
  font-size: 1rem;
  color: #333;
  margin-bottom: 2rem;
}

.start-btn, .next-btn, .restart-btn, .back-btn {
  background: linear-gradient(135deg, #1565c0, #1976d2);
  color: white;
  border: none;
  padding: 0.75rem 2rem;
  border-radius: 2rem;
  font-size: 1rem;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(21, 101, 192, 0.3);
  transition: all 0.3s ease;
}

.start-btn:active, .next-btn:active, .restart-btn:active, .back-btn:active {
  transform: scale(0.95);
}

.quiz-screen {
  width: 100%;
  padding: 0 1rem;
}

.question-progress {
  text-align: center;
  font-size: 0.875rem;
  color: #666;
  margin-bottom: 1rem;
}

.question-card {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 1rem;
  padding: 1.5rem;
  box-shadow: 0 4px 16px rgba(21, 101, 192, 0.15);
}

.question-card h3 {
  font-size: 1rem;
  color: #1565c0;
  margin-bottom: 1.5rem;
  line-height: 1.6;
}

.options {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.option-btn {
  display: flex;
  align-items: center;
  padding: 0.875rem 1rem;
  border: 2px solid #ddd;
  border-radius: 0.75rem;
  background: white;
  font-size: 0.9375rem;
  color: #333;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: left;
}

.option-btn:hover {
  border-color: #1565c0;
}

.option-btn.selected {
  border-color: #1565c0;
  background: #e3f2fd;
}

.option-btn.correct {
  border-color: #2e7d32;
  background: #e8f5e9;
}

.option-btn.wrong {
  border-color: #d32f2f;
  background: #ffebee;
}

.option-btn:disabled {
  cursor: not-allowed;
}

.option-label {
  width: 2rem;
  height: 2rem;
  background: #eee;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 1rem;
  font-weight: bold;
  font-size: 0.875rem;
}

.option-btn.selected .option-label {
  background: #1565c0;
  color: white;
}

.option-btn.correct .option-label {
  background: #2e7d32;
  color: white;
}

.option-btn.wrong .option-label {
  background: #d32f2f;
  color: white;
}

.next-btn {
  width: 100%;
  margin-top: 1.5rem;
}

.result-screen {
  text-align: center;
  padding: 2rem 1rem;
}

.result-icon {
  font-size: 5rem;
  margin-bottom: 1rem;
}

.result-screen h3 {
  font-size: 1.5rem;
  color: #1565c0;
  margin-bottom: 1rem;
}

.result-stars {
  font-size: 2rem;
  margin-bottom: 1rem;
}

.result-comment {
  font-size: 0.9375rem;
  color: #555;
  line-height: 1.6;
  margin-bottom: 2rem;
}

.restart-btn {
  margin-bottom: 1rem;
}

.back-btn {
  background: linear-gradient(135deg, #666, #888);
}
</style>