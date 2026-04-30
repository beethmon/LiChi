<template>
  <div class="page page-game">
    <div class="bg-overlay"></div>
    <div class="page-content">
      <div class="header">
        <h2 class="title">拼图游戏</h2>
        <div class="decoration"></div>
      </div>
      
      <div v-if="!gameStarted" class="game-start">
        <div class="preview-image">
          <img :src="pintuImg" alt="拼图预览" />
        </div>
        <p class="game-desc">将图片切割成9块，打乱后复原</p>
        <button class="start-btn" @click="startGame">开始游戏</button>
        <button class="back-btn" @click="goHome">返回首页</button>
      </div>
      
      <div v-else class="puzzle-container">
        <div class="puzzle-board" :style="boardStyle">
          <div
            v-for="(tile, index) in tiles"
            :key="tile.id"
            :class="['puzzle-tile', { empty: tile.value === 0, placed: isPlaced(tile.value) }]"
            :style="getTileStyle(tile)"
            @click="moveTile(index)"
          >
            <div
              v-if="tile.value !== 0"
              class="tile-image"
              :style="getImageStyle(tile)"
            ></div>
          </div>
        </div>
        <div class="game-info">
          <span>步数: {{ moves }}</span>
          <span v-if="isComplete" class="complete-msg">🎉 完成！</span>
        </div>
        <div class="game-controls">
          <button class="ctrl-btn" @click="resetGame">重置</button>
          <button class="ctrl-btn" @click="shuffleTiles">重排</button>
          <button class="back-btn" @click="goHome">退出</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import pintuImg from '../assets/pintu.png'

const goHome = () => {
  window.dispatchEvent(new CustomEvent('goHome'))
}

const gameStarted = ref(false)
const moves = ref(0)
const tiles = ref([])
const boardSize = 270
const tileSize = boardSize / 3

const correctTiles = [1, 2, 3, 4, 5, 6, 7, 8, 0]

const isComplete = computed(() => {
  return tiles.value.every((tile, index) => tile.value === correctTiles[index])
})

const boardStyle = computed(() => ({
  width: `${boardSize}px`,
  height: `${boardSize}px`
}))

const getTileStyle = (tile) => {
  return {
    width: `${tileSize}px`,
    height: `${tileSize}px`
  }
}

const getImageStyle = (tile) => {
  const row = Math.floor((tile.value - 1) / 3)
  const col = (tile.value - 1) % 3
  return {
    backgroundImage: `url(${pintuImg})`,
    backgroundSize: `${boardSize}px ${boardSize}px`,
    backgroundPosition: `-${col * tileSize}px -${row * tileSize}px`,
    width: '100%',
    height: '100%'
  }
}

const isPlaced = (value) => {
  return false
}

const initTiles = () => {
  tiles.value = [
    { id: 0, value: 1 }, { id: 1, value: 2 }, { id: 2, value: 3 },
    { id: 3, value: 4 }, { id: 4, value: 5 }, { id: 5, value: 6 },
    { id: 6, value: 7 }, { id: 7, value: 8 }, { id: 8, value: 0 }
  ]
}

const shuffleTiles = () => {
  let arr = [1, 2, 3, 4, 5, 6, 7, 8, 0]
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]]
  }
  
  let inversions = 0
  for (let i = 0; i < arr.length - 1; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] && arr[j] && arr[i] > arr[j]) {
        inversions++
      }
    }
  }
  
  while (inversions % 2 !== 0) {
    for (let i = arr.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [arr[i], arr[j]] = [arr[j], arr[i]]
    }
    inversions = 0
    for (let i = 0; i < arr.length - 1; i++) {
      for (let j = i + 1; j < arr.length; j++) {
        if (arr[i] && arr[j] && arr[i] > arr[j]) {
          inversions++
        }
      }
    }
  }
  
  tiles.value = arr.map((value, index) => ({ id: index, value }))
  moves.value = 0
}

const startGame = () => {
  gameStarted.value = true
  initTiles()
  shuffleTiles()
}

const resetGame = () => {
  initTiles()
  shuffleTiles()
  moves.value = 0
}

const moveTile = (index) => {
  if (isComplete.value) return
  
  const emptyIndex = tiles.value.findIndex(t => t.value === 0)
  const row = Math.floor(index / 3)
  const col = index % 3
  const emptyRow = Math.floor(emptyIndex / 3)
  const emptyCol = emptyIndex % 3
  
  const canMove = (
    (Math.abs(row - emptyRow) === 1 && col === emptyCol) ||
    (Math.abs(col - emptyCol) === 1 && row === emptyRow)
  )
  
  if (canMove) {
    const temp = tiles.value[index]
    tiles.value[index] = tiles.value[emptyIndex]
    tiles.value[emptyIndex] = temp
    moves.value++
  }
}
</script>

<style scoped>
.page-game {
  background: linear-gradient(180deg, #f3e5f5 0%, #e1bee7 50%, #ce93d8 100%);
  position: relative;
  overflow: hidden;
}

.bg-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url('../assets/lichibg3.png');
  background-size: cover;
  background-position: center;
  opacity: 0.15;
  pointer-events: none;
}

.title {
  font-size: 1.5rem;
  color: #7b1fa2;
  margin-bottom: 0.25rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #7b1fa2, transparent);
  margin: 0 auto;
}

.game-start {
  text-align: center;
  padding: 1rem;
}

.preview-image {
  width: 200px;
  height: 200px;
  margin: 0 auto 1.5rem;
  border-radius: 1rem;
  overflow: hidden;
  box-shadow: 0 8px 24px rgba(123, 31, 162, 0.3);
}

.preview-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.game-desc {
  font-size: 1rem;
  color: #555;
  margin-bottom: 1.5rem;
}

.start-btn {
  background: linear-gradient(135deg, #7b1fa2, #9c27b0);
  color: white;
  border: none;
  padding: 0.875rem 2.5rem;
  border-radius: 2rem;
  font-size: 1.125rem;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 6px 20px rgba(123, 31, 162, 0.4);
  transition: all 0.3s ease;
  margin-bottom: 1rem;
}

.start-btn:active {
  transform: scale(0.95);
}

.puzzle-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0.5rem;
}

.puzzle-board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(3, 1fr);
  background: rgba(255, 255, 255, 0.3);
  border-radius: 0.75rem;
  overflow: hidden;
  box-shadow: 0 8px 24px rgba(123, 31, 162, 0.25);
  border: 2px solid rgba(123, 31, 162, 0.2);
}

.puzzle-tile {
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.15s ease;
  overflow: hidden;
  border: 1px solid rgba(123, 31, 162, 0.1);
}

.puzzle-tile:active {
  transform: scale(0.95);
}

.puzzle-tile.empty {
  background: rgba(255, 255, 255, 0.2);
  cursor: default;
}

.puzzle-tile.empty:active {
  transform: none;
}

.tile-image {
  pointer-events: none;
}

.game-info {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1.5rem;
  margin-top: 1rem;
  font-size: 1rem;
  color: #7b1fa2;
}

.complete-msg {
  font-size: 1.25rem;
  animation: bounce 0.5s ease infinite;
}

@keyframes bounce {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}

.game-controls {
  display: flex;
  gap: 0.75rem;
  margin-top: 1rem;
}

.ctrl-btn {
  background: linear-gradient(135deg, #7b1fa2, #9c27b0);
  color: white;
  border: none;
  padding: 0.625rem 1.25rem;
  border-radius: 1.5rem;
  font-size: 0.9375rem;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(123, 31, 162, 0.3);
  transition: all 0.3s ease;
}

.ctrl-btn:active {
  transform: scale(0.95);
}

.back-btn {
  background: linear-gradient(135deg, #666, #888);
  color: white;
  border: none;
  padding: 0.625rem 1.25rem;
  border-radius: 1.5rem;
  font-size: 0.9375rem;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
  transition: all 0.3s ease;
}

.back-btn:active {
  transform: scale(0.95);
}
</style>