<template>
  <div class="page page-benefits">
    <div class="page-content">
      <div class="header">
        <h2 class="title">荔枝功效</h2>
        <div class="decoration"></div>
      </div>
      <div class="benefits-grid">
        <div class="benefit-card" v-for="(benefit, index) in benefits" :key="index">
          <div class="icon">{{ benefit.icon }}</div>
          <h3>{{ benefit.title }}</h3>
          <p>{{ benefit.desc }}</p>
        </div>
      </div>
      <div class="content">
        <p>荔枝不仅美味可口，更是一种营养价值极高的水果。它富含维生素C、维生素B族、膳食纤维以及钾、钙等矿物质。</p>
        <p>适量食用荔枝，对身体大有裨益。但因其含糖量较高，糖尿病患者应适量食用。</p>
      </div>
    </div>
  </div>
</template>

<script setup>
const benefits = [
  { icon: '💪', title: '补充能量', desc: '富含葡萄糖、蔗糖，能快速补充体力' },
  { icon: '👀', title: '明目养颜', desc: '维生素C和胡萝卜素保护视力、美容肌肤' },
  { icon: '❤️', title: '养血安神', desc: '促进血液循环，改善睡眠质量' },
  { icon: '🌿', title: '健脾开胃', desc: '增进食欲，帮助消化吸收' }
]
</script>

<style scoped>
.page-benefits {
  background: linear-gradient(180deg, #e8f5e9 0%, #c8e6c9 50%, #a5d6a7 100%);
}

.title {
  font-size: 1.75rem;
  color: #2e7d32;
  margin-bottom: 0.5rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #2e7d32, transparent);
  margin: 0 auto;
}

.benefits-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
  padding: 1.5rem;
}

.benefit-card {
  background: rgba(255, 255, 255, 0.8);
  border-radius: 1rem;
  padding: 1rem;
  text-align: center;
  box-shadow: 0 4px 12px rgba(46, 125, 50, 0.15);
  transition: transform 0.3s ease;
}

.benefit-card:active {
  transform: scale(0.95);
}

.icon {
  font-size: 2rem;
  margin-bottom: 0.5rem;
}

.benefit-card h3 {
  font-size: 0.9375rem;
  color: #2e7d32;
  margin-bottom: 0.5rem;
}

.benefit-card p {
  font-size: 0.8125rem;
  color: #666;
  line-height: 1.5;
}

.content {
  padding: 0 1.5rem;
}

.content p {
  line-height: 1.8;
  color: #444;
  margin-bottom: 1rem;
}
</style>