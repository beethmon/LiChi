<template>
  <div class="page page-company1">
    <div class="page-content">
      <div class="header">
        <h2 class="title">仙基农业</h2>
        <p class="subtitle">仙进奉荔枝产业龙头</p>
        <div class="decoration"></div>
      </div>
      
      <div class="company-logo">
        <span>🏢</span>
      </div>
      
      <div class="intro-text">
        <p>广州市增城区仙基农业发展有限公司是仙进奉荔枝产业的绝对龙头。</p>
        <p>它不仅是这个品种的"亲爹"（选育与命名者），更是广东省仙进奉荔枝现代农业产业园的牵头实施主体。</p>
      </div>
      
      <div class="scroll-hint">
        <span>向上滑动查看更多</span>
        <div class="arrow"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.page-company1 {
  background: linear-gradient(180deg, #fff8e1 0%, #ffecb3 50%, #ffe082 100%);
}

.title {
  font-size: 1.5rem;
  color: #e65100;
  margin-bottom: 0.25rem;
}

.subtitle {
  font-size: 0.875rem;
  color: #8d6e63;
  margin-bottom: 0.5rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #e65100, transparent);
  margin: 0 auto;
}

.company-logo {
  margin: 2rem 0;
}

.company-logo span {
  font-size: 5rem;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.intro-text {
  padding: 0 1rem;
  text-align: center;
}

.intro-text p {
  font-size: 0.9375rem;
  line-height: 1.6;
  color: #555;
  margin-bottom: 1rem;
}

.scroll-hint {
  position: absolute;
  bottom: 1.5rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #e65100;
  animation: bounce 2s infinite;
}

.scroll-hint span {
  font-size: 0.875rem;
  margin-bottom: 0.5rem;
}

.arrow {
  width: 20px;
  height: 30px;
  border: 2px solid #e65100;
  border-radius: 10px;
  position: relative;
}

.arrow::after {
  content: '';
  position: absolute;
  top: 8px;
  left: 50%;
  transform: translateX(-50%);
  width: 4px;
  height: 8px;
  background: #e65100;
  border-radius: 2px;
  animation: arrowMove 1.5s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(10px); }
}

@keyframes arrowMove {
  0% { transform: translateX(-50%) translateY(0); opacity: 1; }
  100% { transform: translateX(-50%) translateY(10px); opacity: 0; }
}

@media screen and (max-height: 600px) {
  .company-logo span {
    font-size: 3.5rem;
  }
  
  .intro-text p {
    font-size: 0.875rem;
    margin-bottom: 0.75rem;
  }
}
</style>