<template>
  <div class="page page-company4">
    <div class="page-content">
      <div class="header">
        <h2 class="title">社交媒体</h2>
        <div class="decoration"></div>
      </div>
      
      <div class="social-container">
        <div class="social-card">
          <div class="social-icon-wrapper">
            <span class="social-icon">🎵</span>
          </div>
          <div class="social-info">
            <h3>抖音</h3>
            <p>搜索"仙基仙进奉"或"仙基农业"</p>
            <p class="social-desc">由第三代传人陈海谦及团队运营，主要发布果园实况、采摘分拣、文化科普及直播带货。</p>
          </div>
        </div>
        
        <div class="social-card">
          <div class="social-icon-wrapper">
            <span class="social-icon">💬</span>
          </div>
          <div class="social-info">
            <h3>微信公众号</h3>
            <p>关注"仙基仙进奉"</p>
            <p class="social-desc">用于发布品牌发布会、上市时间、认领活动及产业政策。</p>
          </div>
        </div>
        
        <div class="social-card">
          <div class="social-icon-wrapper">
            <span class="social-icon">📕</span>
          </div>
          <div class="social-info">
            <h3>小红书</h3>
            <p>账号名通常为"仙基仙进奉"</p>
            <p class="social-desc">内容多为荔枝美图、采摘攻略及文化故事分享。</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.page-company4 {
  background: linear-gradient(180deg, #f3e5f5 0%, #e1bee7 50%, #ce93d8 100%);
}

.title {
  font-size: 1.5rem;
  color: #7b1fa2;
  margin-bottom: 0.5rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #7b1fa2, transparent);
  margin: 0 auto;
}

.social-container {
  width: 100%;
  padding: 0 1rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.social-card {
  display: flex;
  gap: 1rem;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 1rem;
  padding: 1rem;
  box-shadow: 0 4px 12px rgba(123, 31, 162, 0.15);
}

.social-icon-wrapper {
  width: 3rem;
  height: 3rem;
  background: linear-gradient(135deg, #7b1fa2, #9c27b0);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.social-icon {
  font-size: 1.5rem;
}

.social-info h3 {
  font-size: 1rem;
  color: #7b1fa2;
  margin-bottom: 0.25rem;
}

.social-info p:first-of-type {
  font-size: 0.875rem;
  color: #555;
  font-weight: bold;
  margin-bottom: 0.25rem;
}

.social-desc {
  font-size: 0.8125rem;
  line-height: 1.5;
  color: #666;
}

@media screen and (max-height: 600px) {
  .social-container {
    gap: 0.75rem;
    padding: 0 0.5rem;
  }
  
  .social-card {
    padding: 0.75rem;
    gap: 0.75rem;
  }
  
  .social-icon-wrapper {
    width: 2.5rem;
    height: 2.5rem;
  }
  
  .social-icon {
    font-size: 1.25rem;
  }
  
  .social-info h3 {
    font-size: 0.9375rem;
  }
  
  .social-info p:first-of-type {
    font-size: 0.8125rem;
  }
  
  .social-desc {
    font-size: 0.75rem;
  }
}
</style>