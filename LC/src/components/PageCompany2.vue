<template>
  <div class="page page-company2">
    <div class="page-content">
      <div class="header">
        <h2 class="title">公司档案</h2>
        <div class="decoration"></div>
      </div>
      
      <div class="archive-list">
        <div class="archive-card">
          <div class="card-icon">👑</div>
          <h3>核心身份</h3>
          <p>仙进奉品种的"三代守护者"。创始人陈浩潮（第二代）是"广东十大荔枝种植匠"，现任总经理陈海谦（第三代）负责品牌运营。</p>
        </div>
        
        <div class="archive-card">
          <div class="card-icon">🌾</div>
          <h3>产业规模</h3>
          <p>自有标准化基地超3000亩，带动周边形成近3万亩种植规模。拥有日吞吐量4万公斤的冷链分拣中心。</p>
        </div>
        
        <div class="archive-card">
          <div class="card-icon">🏛️</div>
          <h3>核心资产</h3>
          <p>建有全国首家荔枝文化博物馆，集科普、体验、销售于一体。</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.page-company2 {
  background: linear-gradient(180deg, #e8f5e9 0%, #c8e6c9 50%, #a5d6a7 100%);
}

.title {
  font-size: 1.5rem;
  color: #2e7d32;
  margin-bottom: 0.5rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #2e7d32, transparent);
  margin: 0 auto;
}

.archive-list {
  width: 100%;
  padding: 0 1rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.archive-card {
  background: rgba(255, 255, 255, 0.8);
  border-radius: 1rem;
  padding: 1rem;
  text-align: center;
  box-shadow: 0 4px 12px rgba(46, 125, 50, 0.15);
}

.card-icon {
  font-size: 2rem;
  margin-bottom: 0.75rem;
}

.archive-card h3 {
  font-size: 1rem;
  color: #2e7d32;
  margin-bottom: 0.5rem;
}

.archive-card p {
  font-size: 0.875rem;
  line-height: 1.6;
  color: #555;
  text-align: left;
}

@media screen and (max-height: 600px) {
  .archive-list {
    gap: 0.75rem;
    padding: 0 0.5rem;
  }
  
  .archive-card {
    padding: 0.75rem;
  }
  
  .card-icon {
    font-size: 1.5rem;
    margin-bottom: 0.5rem;
  }
  
  .archive-card h3 {
    font-size: 0.9375rem;
    margin-bottom: 0.25rem;
  }
  
  .archive-card p {
    font-size: 0.8125rem;
  }
}
</style>