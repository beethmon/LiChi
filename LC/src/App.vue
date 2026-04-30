<template>
  <div class="app-container" @touchstart="onTouchStart" @touchmove="onTouchMove" @touchend="onTouchEnd">
    <div class="pages-wrapper" :style="wrapperStyle">
      <PageIntro />
      <PageCulture />
      <PageBenefits />
      <PageMedicinal />
      <PageCommercial />
    </div>
    <div class="page-indicators">
      <span v-for="(_, index) in totalPages" :key="index"
        :class="['indicator', { active: currentPage === index }]"></span>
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

const currentPage = ref(0)
const totalPages = 5
const startY = ref(0)
const currentY = ref(0)
const isScrolling = ref(false)
const offsetY = ref(0)
let pageHeight = 0

const updatePageHeight = () => {
  pageHeight = window.innerHeight
  offsetY.value = -currentPage.value * pageHeight
}

const wrapperStyle = computed(() => ({
  transform: `translateY(${offsetY.value}px)`,
  transition: isScrolling.value ? 'none' : 'transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1)'
}))

const onTouchStart = (e) => {
  startY.value = e.touches[0].clientY
  currentY.value = startY.value
  isScrolling.value = true
}

const onTouchMove = (e) => {
  if (!isScrolling.value) return
  currentY.value = e.touches[0].clientY
  const diff = currentY.value - startY.value
  const maxOffset = pageHeight * (totalPages - 1)
  const currentOffset = -currentPage.value * pageHeight
  let newOffset = currentOffset + diff * 0.5

  if (newOffset > 0) newOffset = 0
  if (newOffset < -maxOffset) newOffset = -maxOffset

  offsetY.value = newOffset
}

const onTouchEnd = () => {
  if (!isScrolling.value) return
  isScrolling.value = false

  const diff = currentY.value - startY.value
  const threshold = pageHeight * 0.3

  if (diff > threshold && currentPage.value > 0) {
    currentPage.value--
  } else if (diff < -threshold && currentPage.value < totalPages - 1) {
    currentPage.value++
  }

  offsetY.value = -currentPage.value * pageHeight
}

const handleWheel = (e) => {
  e.preventDefault()
  if (e.deltaY > 0 && currentPage.value < totalPages - 1) {
    currentPage.value++
  } else if (e.deltaY < 0 && currentPage.value > 0) {
    currentPage.value--
  }
  offsetY.value = -currentPage.value * pageHeight
}

onMounted(() => {
  updatePageHeight()
  window.addEventListener('resize', updatePageHeight)
  window.addEventListener('wheel', handleWheel, { passive: false })
})

onUnmounted(() => {
  window.removeEventListener('resize', updatePageHeight)
  window.removeEventListener('wheel', handleWheel)
})
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html,
body {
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

.pages-wrapper {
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
}

.header {
  text-align: center;
  margin-bottom: 1.5rem;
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
</style>