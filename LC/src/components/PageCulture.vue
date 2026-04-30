<template>
  <div class="page page-culture">
    <div class="page-content">
      <div class="header">
        <h2 class="title">荔枝文化</h2>
        <div class="decoration"></div>
      </div>
      <div class="image-wrapper">
        <img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=traditional%20Chinese%20painting%20style%20lychee%20tree%20with%20ancient%20Chinese%20architecture%20background&image_size=portrait_4_3" alt="荔枝文化" />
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
}

.title {
  font-size: 1.75rem;
  color: #e65100;
  margin-bottom: 0.5rem;
}

.decoration {
  width: 60px;
  height: 3px;
  background: linear-gradient(90deg, transparent, #e65100, transparent);
  margin: 0 auto;
}

.image-wrapper {
  margin: 2rem 0;
  border-radius: 1rem;
  overflow: hidden;
  box-shadow: 0 8px 24px rgba(230, 81, 0, 0.2);
}

.image-wrapper img {
  width: 100%;
  height: 180px;
  object-fit: cover;
}

.content {
  padding: 0 1.5rem;
}

.section {
  margin-bottom: 2rem;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.6);
  border-radius: 0.75rem;
  border-left: 4px solid #e65100;
}

.section h3 {
  font-size: 1.125rem;
  color: #e65100;
  margin-bottom: 0.75rem;
}

.section p {
  line-height: 1.7;
  color: #555;
  font-size: 0.9375rem;
}
</style>