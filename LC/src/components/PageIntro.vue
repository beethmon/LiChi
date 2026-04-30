<template>
  <div class="page page-intro">
    <div class="page-content">
      <div class="header">
        <h1 class="title">荔枝</h1>
        <p class="subtitle">Litchi chinensis</p>
      </div>
      <div class="image-wrapper">
        <div class="image-container">
          <img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=fresh%20red%20lychee%20fruit%20with%20green%20leaves%20watercolor%20style%20beautiful&image_size=portrait_4_3" alt="荔枝" />
        </div>
      </div>
      <div class="content">
        <p>荔枝是无患子科荔枝属植物的果实，原产于中国南部，是中国南方著名的特产水果之一。</p>
        <p>荔枝果实呈圆形或心形，果皮有鳞斑状突起，颜色鲜红或紫红。果肉鲜嫩多汁，味道香甜，营养丰富。</p>
      </div>
      <div class="scroll-hint">
        <span>向上滑动</span>
        <div class="arrow"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.page-intro {
  background: linear-gradient(180deg, #fff5f5 0%, #ffe4e4 50%, #ffd6d6 100%);
}

.title {
  font-size: 2.5rem;
  color: #d32f2f;
  margin-bottom: 0.5rem;
  text-shadow: 2px 2px 4px rgba(211, 47, 47, 0.2);
}

.subtitle {
  font-size: 1rem;
  color: #9e9e9e;
  font-style: italic;
}

.image-wrapper {
  margin: 2rem 0;
}

.image-container {
  width: 200px;
  height: 200px;
  margin: 0 auto;
  border-radius: 50%;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(211, 47, 47, 0.3);
  animation: float 3s ease-in-out infinite;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.content {
  text-align: left;
  padding: 0 1.5rem;
  line-height: 1.8;
  color: #555;
}

.content p {
  margin-bottom: 1rem;
}

.scroll-hint {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #d32f2f;
  animation: bounce 2s infinite;
}

.scroll-hint span {
  font-size: 0.875rem;
  margin-bottom: 0.5rem;
}

.arrow {
  width: 20px;
  height: 30px;
  border: 2px solid #d32f2f;
  border-radius: 10px;
  position: relative;
}

.arrow::after {
  content: '';
  position: absolute;
  top: 8px;
  left: 50%;
  transform: translateX(-50%);
  width: 4px;
  height: 8px;
  background: #d32f2f;
  border-radius: 2px;
  animation: arrowMove 1.5s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(10px); }
}

@keyframes arrowMove {
  0% { transform: translateX(-50%) translateY(0); opacity: 1; }
  100% { transform: translateX(-50%) translateY(10px); opacity: 0; }
}
</style>