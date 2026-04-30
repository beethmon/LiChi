<template>
  <div class="page page-company3">
    <div class="page-content">
      <div class="header">
        <h2 class="title">营销三板斧</h2>
        <div class="decoration"></div>
      </div>
      
      <div class="marketing-showcase">
        <div class="marketing-step" v-for="(step, index) in marketingSteps" :key="index">
          <div class="step-number">{{ index + 1 }}</div>
          <div class="step-content">
            <h3>{{ step.title }}</h3>
            <p>{{ step.desc }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const marketingSteps = [
  {
    title: '高端定制',
    desc: '主打"荔枝皇后"高端礼盒，最贵曾卖到13元/颗，远销日本、西欧。'
  },
  {
    title: '树认领计划',
    desc: '推出"荔枝树认领"，消费者可拥有专属果树，深度参与管理，实现"未摘先售"。'
  },
  {
    title: '全渠道联动',
    desc: '线上通过京东、顺丰优选等电商平台预售；线下依托荔枝文化博物馆做农文旅融合。'
  }
]
</script>

<style scoped>
.page-company3 {
  background: linear-gradient(180deg, #e3f2fd 0%, #bbdefb 50%, #90caf9 100%);
}

.title {
  font-size: 1.5rem;
  color: #1565c0;
  margin-bottom: 0.5rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #1565c0, transparent);
  margin: 0 auto;
}

.marketing-showcase {
  width: 100%;
  padding: 0 1rem;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.marketing-step {
  display: flex;
  gap: 1rem;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 1rem;
  padding: 1rem;
  box-shadow: 0 4px 12px rgba(21, 101, 192, 0.15);
}

.step-number {
  width: 2.5rem;
  height: 2.5rem;
  background: linear-gradient(135deg, #1565c0, #1976d2);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.125rem;
  font-weight: bold;
  flex-shrink: 0;
}

.step-content h3 {
  font-size: 1rem;
  color: #1565c0;
  margin-bottom: 0.5rem;
}

.step-content p {
  font-size: 0.875rem;
  line-height: 1.6;
  color: #555;
}

@media screen and (max-height: 600px) {
  .marketing-showcase {
    gap: 0.75rem;
    padding: 0 0.5rem;
  }
  
  .marketing-step {
    padding: 0.75rem;
    gap: 0.75rem;
  }
  
  .step-number {
    width: 2rem;
    height: 2rem;
    font-size: 0.9375rem;
  }
  
  .step-content h3 {
    font-size: 0.9375rem;
    margin-bottom: 0.25rem;
  }
  
  .step-content p {
    font-size: 0.8125rem;
  }
}
</style>