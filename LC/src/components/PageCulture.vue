<template>
  <div class="page page-culture">
    <div class="bg-overlay"></div>
    <div class="page-content">
      <div class="header">
        <h2 class="title">荔枝文化</h2>
        <div class="decoration"></div>
      </div>
      <div class="image-wrapper">
        <img src="../assets/lichi.png" alt="荔枝文化" />
      </div>
      <div class="content">
        <div class="section">
          <h3>历史渊源</h3>
          <p>荔枝在中国有着悠久的栽培历史，早在两千多年前的汉代就已开始种植。据记载，汉武帝曾下令修建"扶荔宫"，专门种植荔枝。</p>
        </div>
        <div class="section">
          <h3>诗词赞誉</h3>
          <p>唐代诗人杜牧的名句"一骑红尘妃子笑，无人知是荔枝来"生动描绘了杨贵妃喜爱荔枝的情景，也让荔枝成为千古佳话。</p>
        </div>
        <div class="section">
          <h3>文化象征</h3>
          <p>荔枝因其谐音"利"、"励志"，成为吉祥的象征。在传统绘画和工艺品中，荔枝常与蝙蝠、寿桃等组合，寓意"吉利"、"多福多寿"。</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.page-culture {
  background: linear-gradient(180deg, #fff8e1 0%, #ffecb3 50%, #ffe082 100%);
  position: relative;
  overflow: hidden;
}

.bg-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: url('../assets/lichibg2.png');
  background-size: cover;
  background-position: center;
  opacity: 0.15;
  pointer-events: none;
}

.title {
  font-size: 1.5rem;
  color: #e65100;
  margin-bottom: 0.25rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #e65100, transparent);
  margin: 0 auto;
}

.image-wrapper {
  margin: 1rem 0;
  border-radius: 0.75rem;
  overflow: hidden;
  box-shadow: 0 8px 24px rgba(230, 81, 0, 0.2);
  flex-shrink: 0;
}

@media screen and (max-height: 600px) {
  .image-wrapper {
    margin: 0.5rem 0;
  }
}

.image-wrapper img {
  width: 100%;
  height: 140px;
  object-fit: cover;
}

@media screen and (max-height: 600px) {
  .image-wrapper img {
    height: 100px;
  }
}

.content {
  padding: 0 1rem;
  flex: 1;
  overflow-y: auto;
}

.section {
  margin-bottom: 1rem;
  padding: 0.75rem;
  background: rgba(255, 255, 255, 0.6);
  border-radius: 0.5rem;
  border-left: 4px solid #e65100;
}

@media screen and (max-height: 600px) {
  .section {
    margin-bottom: 0.5rem;
    padding: 0.5rem;
  }
}

.section h3 {
  font-size: 1rem;
  color: #e65100;
  margin-bottom: 0.5rem;
}

.section p {
  line-height: 1.6;
  color: #555;
  font-size: 0.875rem;
}

@media screen and (max-height: 600px) {
  .section h3 {
    font-size: 0.9375rem;
    margin-bottom: 0.25rem;
  }
  .section p {
    font-size: 0.8125rem;
  }
}
</style>