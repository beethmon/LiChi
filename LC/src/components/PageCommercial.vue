<template>
  <div class="page page-commercial">
    <div class="page-content">
      <div class="header">
        <h2 class="title">商用价值</h2>
        <div class="decoration"></div>
      </div>
      
      <div class="content-area">
        <div class="commercial-cards">
          <div class="card" v-for="(card, index) in commercialCards" :key="index">
            <div class="card-header">
              <span class="card-icon">{{ card.icon }}</span>
              <h3>{{ card.title }}</h3>
            </div>
            <div class="card-items">
              <span v-for="(item, i) in card.items" :key="i" class="item-tag">{{ item }}</span>
            </div>
          </div>
        </div>
        
        <div class="stats-section">
          <h3 class="stats-title">📊 产业数据</h3>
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
  font-size: 1.5rem;
  color: #1565c0;
  margin-bottom: 0.25rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #1565c0, transparent);
  margin: 0 auto;
}

.content-area {
  width: 100%;
  padding: 0 0.75rem;
  flex: 1;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
}

.commercial-cards {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.card {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 0.75rem;
  padding: 0.875rem;
  box-shadow: 0 4px 12px rgba(21, 101, 192, 0.12);
}

.card-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.75rem;
}

.card-icon {
  font-size: 1.5rem;
}

.card-header h3 {
  font-size: 1rem;
  color: #1565c0;
  font-weight: 600;
  margin: 0;
}

.card-items {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.item-tag {
  background: linear-gradient(135deg, #e3f2fd, #bbdefb);
  color: #1565c0;
  padding: 0.375rem 0.75rem;
  border-radius: 1rem;
  font-size: 0.75rem;
}

.stats-section {
  background: rgba(255, 255, 255, 0.85);
  border-radius: 0.75rem;
  padding: 0.875rem;
  box-shadow: 0 4px 12px rgba(21, 101, 192, 0.1);
}

.stats-title {
  font-size: 0.9375rem;
  color: #1565c0;
  margin: 0 0 0.75rem 0;
  text-align: center;
}

.stats {
  display: flex;
  justify-content: space-around;
}

.stat-item {
  text-align: center;
  flex: 1;
}

.stat-value {
  font-size: 1.375rem;
  font-weight: bold;
  color: #1565c0;
  margin-bottom: 0.25rem;
}

.stat-label {
  font-size: 0.6875rem;
  color: #666;
}

@media screen and (max-height: 568px) {
  .content-area {
    padding: 0 0.5rem;
  }
  
  .commercial-cards {
    gap: 0.5rem;
    margin-bottom: 0.75rem;
  }
  
  .card {
    padding: 0.625rem;
  }
  
  .card-header {
    gap: 0.5rem;
    margin-bottom: 0.5rem;
  }
  
  .card-icon {
    font-size: 1.25rem;
  }
  
  .card-header h3 {
    font-size: 0.9375rem;
  }
  
  .item-tag {
    padding: 0.25rem 0.5rem;
    font-size: 0.7rem;
  }
  
  .stats-section {
    padding: 0.625rem;
  }
  
  .stats-title {
    font-size: 0.875rem;
    margin-bottom: 0.5rem;
  }
  
  .stat-value {
    font-size: 1.125rem;
  }
  
  .stat-label {
    font-size: 0.625rem;
  }
}
</style>