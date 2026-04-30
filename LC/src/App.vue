<template>
  <div class="app-container">
    <div v-if="currentSection === 'home'" class="home-section">
      <div class="home-content">
        <div class="logo">
          <img src="./assets/lichi.png" alt="荔枝" class="logo-image" />
          <h1>仙进奉荔枝世界</h1>
        </div>
        <div class="nav-buttons">
          <button class="nav-btn intro-btn" @click="goToSection('intro')">
            <span class="btn-icon">📖</span>
            <span class="btn-text">荔枝介绍</span>
          </button>
          <button class="nav-btn quiz-btn" @click="goToSection('quiz')">
            <span class="btn-icon">📝</span>
            <span class="btn-text">知识问答</span>
          </button>
          <button class="nav-btn game-btn" @click="goToSection('game')">
            <span class="btn-icon">🎮</span>
            <span class="btn-text">小游戏</span>
          </button>
        </div>
        <div class="footer">
          <p>探索荔枝的奇妙世界</p>
        </div>
      </div>
    </div>
    
    <div v-else-if="currentSection === 'intro'" class="intro-section" @touchstart="onTouchStart" @touchmove="onTouchMove" @touchend="onTouchEnd">
      <div class="back-btn-container">
        <button class="back-btn" @click="goToSection('home')">← 返回</button>
      </div>
      <div class="pages-wrapper" :style="wrapperStyle">
        <PageIntro />
        <PageCulture />
        <PageBenefits />
        <PageMedicinal />
        <PageCommercial />
        <PageCompany1 />
        <PageCompany2 />
        <PageCompany3 />
        <PageCompany4 />
        <PageCompany5 />
      </div>
      <div class="page-indicators">
        <span
          v-for="(_, index) in introPages"
          :key="index"
          :class="['indicator', { active: currentIntroPage === index }]"
        ></span>
      </div>
    </div>
    
    <div v-else-if="currentSection === 'quiz'" class="quiz-section">
      <div class="back-btn-container">
        <button class="back-btn" @click="goToSection('home')">← 返回</button>
      </div>
      <PageQuiz />
    </div>
    
    <div v-else-if="currentSection === 'game'" class="game-section">
      <div class="back-btn-container">
        <button class="back-btn" @click="goToSection('home')">← 返回</button>
      </div>
      <PageGame />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import PageIntro from './components/PageIntro.vue'
import PageCulture from './components/PageCulture.vue'
import PageBenefits from './components/PageBenefits.vue'
import PageMedicinal from './components/PageMedicinal.vue'
import PageCommercial from './components/PageCommercial.vue'
import PageQuiz from './components/PageQuiz.vue'
import PageGame from './components/PageGame.vue'
import PageCompany1 from './components/PageCompany1.vue'
import PageCompany2 from './components/PageCompany2.vue'
import PageCompany3 from './components/PageCompany3.vue'
import PageCompany4 from './components/PageCompany4.vue'
import PageCompany5 from './components/PageCompany5.vue'

const currentSection = ref('home')
const currentIntroPage = ref(0)
const introPages = 10

const startY = ref(0)
const currentY = ref(0)
const isScrolling = ref(false)
const offsetY = ref(0)
let pageHeight = 0

const updatePageHeight = () => {
  pageHeight = window.innerHeight
  offsetY.value = -currentIntroPage.value * pageHeight
}

const wrapperStyle = computed(() => ({
  transform: `translateY(${offsetY.value}px)`,
  transition: isScrolling.value ? 'none' : 'transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1)'
}))

const goToSection = (section) => {
  currentSection.value = section
  if (section === 'intro') {
    currentIntroPage.value = 0
    updatePageHeight()
  }
}

const onTouchStart = (e) => {
  startY.value = e.touches[0].clientY
  currentY.value = startY.value
  isScrolling.value = true
}

const onTouchMove = (e) => {
  if (!isScrolling.value || currentSection.value !== 'intro') return
  currentY.value = e.touches[0].clientY
  const diff = currentY.value - startY.value
  const maxOffset = pageHeight * (introPages - 1)
  const currentOffset = -currentIntroPage.value * pageHeight
  let newOffset = currentOffset + diff * 0.5
  
  if (newOffset > 0) newOffset = 0
  if (newOffset < -maxOffset) newOffset = -maxOffset
  
  offsetY.value = newOffset
}

const onTouchEnd = () => {
  if (!isScrolling.value || currentSection.value !== 'intro') return
  isScrolling.value = false
  
  const diff = currentY.value - startY.value
  const threshold = pageHeight * 0.3
  
  if (diff > threshold && currentIntroPage.value > 0) {
    currentIntroPage.value--
  } else if (diff < -threshold && currentIntroPage.value < introPages - 1) {
    currentIntroPage.value++
  }
  
  offsetY.value = -currentIntroPage.value * pageHeight
}

const handleWheel = (e) => {
  if (currentSection.value !== 'intro') return
  e.preventDefault()
  if (e.deltaY > 0 && currentIntroPage.value < introPages - 1) {
    currentIntroPage.value++
  } else if (e.deltaY < 0 && currentIntroPage.value > 0) {
    currentIntroPage.value--
  }
  offsetY.value = -currentIntroPage.value * pageHeight
}

const handleGoHome = () => {
  goToSection('home')
}

onMounted(() => {
  updatePageHeight()
  window.addEventListener('resize', updatePageHeight)
  window.addEventListener('wheel', handleWheel, { passive: false })
  window.addEventListener('goHome', handleGoHome)
})

onUnmounted(() => {
  window.removeEventListener('resize', updatePageHeight)
  window.removeEventListener('wheel', handleWheel)
  window.removeEventListener('goHome', handleGoHome)
})
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  height: 100%;
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

#app {
  height: 100%;
}

.app-container {
  height: 100%;
  position: relative;
  overflow: hidden;
}

.home-section {
  height: 100%;
  background: repeating-linear-gradient(
    45deg,
    #fff5f5,
    #fff5f5 10px,
    #ffe4e4 10px,
    #ffe4e4 20px
  );
  display: flex;
  align-items: center;
  justify-content: center;
}

.home-content {
  text-align: center;
  padding: 2rem;
}

.logo {
  margin-bottom: 3rem;
}

.logo-image {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  object-fit: cover;
  box-shadow: 0 10px 30px rgba(211, 47, 47, 0.3);
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.logo h1 {
  font-size: 2.25rem;
  color: #d32f2f;
  margin-top: 1rem;
  text-shadow: 2px 2px 4px rgba(211, 47, 47, 0.2);
}

.nav-buttons {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  margin-bottom: 3rem;
}

.nav-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  padding: 1rem 2rem;
  border: none;
  border-radius: 2rem;
  font-size: 1.125rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
}

.nav-btn:active {
  transform: scale(0.96);
}

.intro-btn {
  background: linear-gradient(135deg, #d32f2f, #e53935);
  color: white;
}

.intro-btn:hover {
  box-shadow: 0 8px 25px rgba(211, 47, 47, 0.4);
}

.quiz-btn {
  background: linear-gradient(135deg, #1565c0, #1976d2);
  color: white;
}

.quiz-btn:hover {
  box-shadow: 0 8px 25px rgba(21, 101, 192, 0.4);
}

.game-btn {
  background: linear-gradient(135deg, #7b1fa2, #9c27b0);
  color: white;
}

.game-btn:hover {
  box-shadow: 0 8px 25px rgba(123, 31, 162, 0.4);
}

.btn-icon {
  font-size: 1.5rem;
}

.btn-text {
  font-size: 1.125rem;
}

.footer {
  color: #999;
  font-size: 0.875rem;
}

.back-btn-container {
  position: fixed;
  top: 1rem;
  left: 1rem;
  z-index: 100;
}

.back-btn {
  background: rgba(255, 255, 255, 0.9);
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 1.5rem;
  font-size: 0.875rem;
  color: #333;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.back-btn:active {
  transform: scale(0.95);
}

.intro-section {
  height: 100%;
  position: relative;
}

.pages-wrapper {
  height: 100%;
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  display: flex;
  flex-direction: column;
}

.page {
  height: 100vh;
  width: 100%;
  flex-shrink: 0;
  position: relative;
  overflow: hidden;
}

.page-content {
  padding: 2rem 1rem;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
}

@media screen and (max-height: 600px) {
  .page-content {
    padding: 1rem 0.75rem;
    justify-content: flex-start;
  }
}

.header {
  text-align: center;
  margin-bottom: 1rem;
  flex-shrink: 0;
}

@media screen and (max-height: 600px) {
  .header {
    margin-bottom: 0.5rem;
  }
}

.page-indicators {
  position: fixed;
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  z-index: 100;
}

.indicator {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.5);
  border: 1px solid rgba(0, 0, 0, 0.2);
  transition: all 0.3s ease;
}

.indicator.active {
  width: 20px;
  border-radius: 4px;
  background: rgba(211, 47, 47, 0.8);
}

.quiz-section, .game-section {
  height: 100%;
}
</style>