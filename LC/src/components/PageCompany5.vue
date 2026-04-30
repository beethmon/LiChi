<template>
  <div class="page page-company5">
    <div class="page-content">
      <div class="header">
        <h2 class="title">购买提示</h2>
        <div class="decoration"></div>
      </div>
      
      <div class="warning-wrapper">
        <div class="warning-icon">💡</div>
        <div class="warning-content">
          <h3>避坑提示</h3>
          <p>购买时认准"仙基"品牌包装及防伪标识，谨防市面上冒用"仙进奉"之名的普通荔枝。</p>
        </div>
      </div>
      
      <div class="tips-card">
        <h3>✅ 正品保障</h3>
        <ul>
          <li>认准"仙基"品牌官方包装</li>
          <li>检查防伪标识</li>
          <li>通过官方渠道购买</li>
        </ul>
      </div>
      
      <div class="tips-card">
        <h3>🚫 谨防假冒</h3>
        <ul>
          <li>警惕低价"仙进奉"</li>
          <li>注意包装细节</li>
          <li>保留购买凭证</li>
        </ul>
      </div>
      
      <div class="final-message">
        <p>享受正宗仙进奉荔枝的美味！</p>
        <span class="emoji">🍒</span>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.page-company5 {
  background: linear-gradient(180deg, #fff5f5 0%, #ffe4e4 50%, #ffd6d6 100%);
}

.title {
  font-size: 1.5rem;
  color: #d32f2f;
  margin-bottom: 0.5rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #d32f2f, transparent);
  margin: 0 auto;
}

.warning-wrapper {
  display: flex;
  gap: 1rem;
  background: rgba(255, 255, 255, 0.9);
  border-radius: 1rem;
  padding: 1.5rem;
  margin: 0 1rem 1.5rem;
  box-shadow: 0 4px 16px rgba(211, 47, 47, 0.15);
  border-left: 4px solid #d32f2f;
}

.warning-icon {
  font-size: 2.5rem;
  flex-shrink: 0;
}

.warning-content h3 {
  font-size: 1.125rem;
  color: #d32f2f;
  margin-bottom: 0.5rem;
}

.warning-content p {
  font-size: 0.9375rem;
  line-height: 1.6;
  color: #555;
}

.tips-card {
  width: 100%;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 1rem;
  padding: 1rem;
  margin-bottom: 1rem;
  margin-left: 1rem;
  margin-right: 1rem;
  box-shadow: 0 4px 12px rgba(211, 47, 47, 0.1);
}

.tips-card h3 {
  font-size: 1rem;
  color: #d32f2f;
  margin-bottom: 0.75rem;
}

.tips-card ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.tips-card li {
  font-size: 0.875rem;
  color: #555;
  padding: 0.5rem 0;
  border-bottom: 1px solid #eee;
  display: flex;
  align-items: center;
}

.tips-card li:last-child {
  border-bottom: none;
}

.tips-card li::before {
  content: '✓';
  color: #4caf50;
  margin-right: 0.5rem;
  font-weight: bold;
}

.final-message {
  text-align: center;
  margin-top: 1.5rem;
}

.final-message p {
  font-size: 1rem;
  color: #d32f2f;
  margin-bottom: 0.5rem;
}

.emoji {
  font-size: 3rem;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

@media screen and (max-height: 600px) {
  .warning-wrapper {
    padding: 1rem;
    margin: 0 0.5rem 1rem;
  }
  
  .warning-icon {
    font-size: 2rem;
  }
  
  .warning-content h3 {
    font-size: 1rem;
  }
  
  .warning-content p {
    font-size: 0.875rem;
  }
  
  .tips-card {
    padding: 0.75rem;
    margin-left: 0.5rem;
    margin-right: 0.5rem;
    margin-bottom: 0.75rem;
  }
  
  .tips-card h3 {
    font-size: 0.9375rem;
    margin-bottom: 0.5rem;
  }
  
  .tips-card li {
    font-size: 0.8125rem;
    padding: 0.375rem 0;
  }
  
  .emoji {
    font-size: 2rem;
  }
}
</style>