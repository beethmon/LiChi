<template>
  <div class="page page-company">
    <div class="page-content">
      <div class="header">
        <h2 class="title">仙基农业</h2>
        <p class="subtitle">仙进奉荔枝产业龙头</p>
        <div class="decoration"></div>
      </div>
      
      <div class="company-intro">
        <p>是的，仙基（广州市增城区仙基农业发展有限公司）确实是仙进奉荔枝产业的绝对龙头。它不仅是这个品种的"亲爹"（选育与命名者），更是广东省仙进奉荔枝现代农业产业园的牵头实施主体。</p>
      </div>
      
      <div class="section">
        <h3 class="section-title">🏢 公司硬核档案</h3>
        <div class="info-list">
          <div class="info-item">
            <span class="info-icon">👑</span>
            <div class="info-content">
              <strong>核心身份：</strong>
              <span>仙进奉品种的"三代守护者"。创始人陈浩潮（第二代）是"广东十大荔枝种植匠"，现任总经理陈海谦（第三代）负责品牌运营。</span>
            </div>
          </div>
          <div class="info-item">
            <span class="info-icon">🌾</span>
            <div class="info-content">
              <strong>产业规模：</strong>
              <span>自有标准化基地超3000亩，带动周边形成近3万亩种植规模。拥有日吞吐量4万公斤的冷链分拣中心。</span>
            </div>
          </div>
          <div class="info-item">
            <span class="info-icon">🏛️</span>
            <div class="info-content">
              <strong>核心资产：</strong>
              <span>建有全国首家荔枝文化博物馆，集科普、体验、销售于一体。</span>
            </div>
          </div>
        </div>
      </div>
      
      <div class="section">
        <h3 class="section-title">🚀 营销三板斧</h3>
        <div class="marketing-grid">
          <div class="marketing-card">
            <span class="marketing-number">1</span>
            <h4>高端定制</h4>
            <p>主打"荔枝皇后"高端礼盒，最贵曾卖到13元/颗，远销日本、西欧。</p>
          </div>
          <div class="marketing-card">
            <span class="marketing-number">2</span>
            <h4>树认领计划</h4>
            <p>推出"荔枝树认领"，消费者可拥有专属果树，深度参与管理，实现"未摘先售"。</p>
          </div>
          <div class="marketing-card">
            <span class="marketing-number">3</span>
            <h4>全渠道联动</h4>
            <p>线上通过京东、顺丰优选等电商平台预售；线下依托荔枝文化博物馆做农文旅融合。</p>
          </div>
        </div>
      </div>
      
      <div class="section">
        <h3 class="section-title">📱 社交媒体账号</h3>
        <div class="social-list">
          <div class="social-item">
            <span class="social-icon">🎵</span>
            <div class="social-info">
              <strong>抖音：</strong>
              <span>搜索"仙基仙进奉"或"仙基农业"，由第三代传人陈海谦及团队运营，主要发布果园实况、采摘分拣、文化科普及直播带货。</span>
            </div>
          </div>
          <div class="social-item">
            <span class="social-icon">💬</span>
            <div class="social-info">
              <strong>微信公众号：</strong>
              <span>关注"仙基仙进奉"，用于发布品牌发布会、上市时间、认领活动及产业政策。</span>
            </div>
          </div>
          <div class="social-item">
            <span class="social-icon">📕</span>
            <div class="social-info">
              <strong>小红书：</strong>
              <span>账号名通常为"仙基仙进奉"，内容多为荔枝美图、采摘攻略及文化故事分享。</span>
            </div>
          </div>
        </div>
      </div>
      
      <div class="warning-box">
        <span class="warning-icon">💡</span>
        <p><strong>避坑提示：</strong>购买时认准"仙基"品牌包装及防伪标识，谨防市面上冒用"仙进奉"之名的普通荔枝。</p>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.page-company {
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

.company-intro {
  padding: 0 1rem;
  margin-bottom: 1.5rem;
}

.company-intro p {
  font-size: 0.9375rem;
  line-height: 1.6;
  color: #555;
  text-align: justify;
}

.section {
  width: 100%;
  padding: 0 1rem;
  margin-bottom: 1.5rem;
}

.section-title {
  font-size: 1.125rem;
  color: #e65100;
  margin-bottom: 1rem;
  text-align: center;
}

.info-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.info-item {
  display: flex;
  gap: 1rem;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 0.75rem;
  padding: 1rem;
  box-shadow: 0 4px 12px rgba(230, 81, 0, 0.1);
}

.info-icon {
  font-size: 1.5rem;
  flex-shrink: 0;
}

.info-content {
  font-size: 0.875rem;
  line-height: 1.6;
  color: #555;
}

.info-content strong {
  color: #e65100;
}

.marketing-grid {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.marketing-card {
  background: rgba(255, 255, 255, 0.8);
  border-radius: 0.75rem;
  padding: 1rem;
  box-shadow: 0 4px 12px rgba(230, 81, 0, 0.1);
  position: relative;
}

.marketing-number {
  position: absolute;
  top: -0.5rem;
  left: 1rem;
  width: 1.5rem;
  height: 1.5rem;
  background: linear-gradient(135deg, #e65100, #ef6c00);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.75rem;
  font-weight: bold;
}

.marketing-card h4 {
  font-size: 0.9375rem;
  color: #e65100;
  margin-bottom: 0.5rem;
  padding-top: 0.5rem;
}

.marketing-card p {
  font-size: 0.8125rem;
  line-height: 1.5;
  color: #666;
}

.social-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.social-item {
  display: flex;
  gap: 0.75rem;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 0.5rem;
  padding: 0.75rem;
}

.social-icon {
  font-size: 1.25rem;
  flex-shrink: 0;
}

.social-info {
  font-size: 0.8125rem;
  line-height: 1.5;
  color: #555;
}

.social-info strong {
  color: #1565c0;
}

.warning-box {
  background: linear-gradient(135deg, #fff3e0, #ffe0b2);
  border-radius: 0.75rem;
  padding: 1rem;
  margin: 0 1rem;
  display: flex;
  gap: 0.75rem;
  border: 1px solid #ffcc80;
}

.warning-icon {
  font-size: 1.25rem;
  flex-shrink: 0;
}

.warning-box p {
  font-size: 0.875rem;
  line-height: 1.6;
  color: #e65100;
}

@media screen and (max-height: 600px) {
  .section {
    margin-bottom: 1rem;
  }
  
  .info-item, .marketing-card, .social-item {
    padding: 0.75rem;
  }
  
  .marketing-card h4 {
    font-size: 0.875rem;
  }
  
  .marketing-card p, .info-content, .social-info {
    font-size: 0.75rem;
  }
  
  .warning-box {
    padding: 0.75rem;
    margin: 0 0.5rem;
  }
  
  .warning-box p {
    font-size: 0.8125rem;
  }
}
</style>