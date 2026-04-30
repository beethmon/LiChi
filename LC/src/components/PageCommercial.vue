<template>
  <div class="page page-commercial">
    <div class="page-content">
      <div class="header">
        <h2 class="title">商用价值</h2>
        <div class="decoration"></div>
      </div>
      <div class="commercial-cards">
        <div class="card" v-for="(card, index) in commercialCards" :key="index">
          <div class="card-icon">{{ card.icon }}</div>
          <h3>{{ card.title }}</h3>
          <ul>
            <li v-for="(item, i) in card.items" :key="i">{{ item }}</li>
          </ul>
        </div>
      </div>
      <div class="stats">
        <div class="stat-item">
          <div class="stat-value">200+</div>
          <div class="stat-label">亿年产值</div>
        </div>
        <div class="stat-item">
          <div class="stat-value">50+</div>
          <div class="stat-label">出口国家</div>
        </div>
        <div class="stat-item">
          <div class="stat-value">1000+</div>
          <div class="stat-label">种植基地</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const commercialCards = [
  {
    icon: '📦',
    title: '鲜食销售',
    items: ['超市零售', '电商平台', '礼品礼盒', '产地直供']
  },
  {
    icon: '🏭',
    title: '加工产品',
    items: ['荔枝罐头', '荔枝干', '荔枝酒', '荔枝饮料']
  },
  {
    icon: '🌍',
    title: '国际贸易',
    items: ['东南亚市场', '欧美市场', '冷链运输', '品牌出口']
  }
]
</script>

<style scoped>
.page-commercial {
  background: linear-gradient(180deg, #e3f2fd 0%, #bbdefb 50%, #90caf9 100%);
}

.title {
  font-size: 1.75rem;
  color: #1565c0;
  margin-bottom: 0.5rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #1565c0, transparent);
  margin: 0 auto;
}

.commercial-cards {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.card {
  background: rgba(255, 255, 255, 0.8);
  border-radius: 1rem;
  padding: 1.25rem;
  box-shadow: 0 4px 12px rgba(21, 101, 192, 0.15);
}

.card-icon {
  font-size: 2rem;
  margin-bottom: 0.75rem;
}

.card h3 {
  font-size: 1rem;
  color: #1565c0;
  margin-bottom: 0.75rem;
}

.card ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.card li {
  font-size: 0.8125rem;
  color: #666;
  padding: 0.375rem 0;
  border-bottom: 1px solid #eee;
}

.card li:last-child {
  border-bottom: none;
}

.stats {
  display: flex;
  justify-content: space-around;
  padding: 1.5rem;
  background: rgba(255, 255, 255, 0.6);
  margin: 0 1.5rem;
  border-radius: 1rem;
}

.stat-item {
  text-align: center;
}

.stat-value {
  font-size: 1.5rem;
  font-weight: bold;
  color: #1565c0;
}

.stat-label {
  font-size: 0.75rem;
  color: #666;
  margin-top: 0.25rem;
}
</style>