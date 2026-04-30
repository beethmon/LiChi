<template>
  <div class="page page-medicinal">
    <div class="page-content">
      <div class="header">
        <h2 class="title">药用价值</h2>
        <div class="decoration"></div>
      </div>
      <div class="medicinal-list">
        <div class="medicinal-item" v-for="(item, index) in medicinalItems" :key="index">
          <div class="number">{{ String(index + 1).padStart(2, '0') }}</div>
          <div class="info">
            <h3>{{ item.title }}</h3>
            <p>{{ item.desc }}</p>
          </div>
        </div>
      </div>
      <div class="warning">
        <p>⚠️ 温馨提示：荔枝虽好，但不宜过量食用，尤其是空腹时。</p>
      </div>
    </div>
  </div>
</template>

<script setup>
const medicinalItems = [
  { title: '荔枝核', desc: '性温，理气止痛，用于疝气痛、睾丸肿痛等' },
  { title: '荔枝肉', desc: '益气补血，健脾生津，适合体质虚弱者' },
  { title: '荔枝壳', desc: '性凉，清热解毒，可治痢疾、湿疹' },
  { title: '荔枝叶', desc: '煎水饮用，可治小儿麻疹' }
]
</script>

<style scoped>
.page-medicinal {
  background: linear-gradient(180deg, #fff3e0 0%, #ffe0b2 50%, #ffcc80 100%);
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

.medicinal-list {
  padding: 1rem;
  flex: 1;
  overflow-y: auto;
}

@media screen and (max-height: 600px) {
  .medicinal-list {
    padding: 0.5rem;
  }
}

.medicinal-item {
  display: flex;
  align-items: flex-start;
  background: rgba(255, 255, 255, 0.7);
  border-radius: 0.75rem;
  padding: 0.75rem;
  margin-bottom: 0.75rem;
  box-shadow: 0 4px 12px rgba(230, 81, 0, 0.15);
}

@media screen and (max-height: 600px) {
  .medicinal-item {
    padding: 0.5rem;
    margin-bottom: 0.5rem;
  }
}

.number {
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
  flex-shrink: 0;
  margin-right: 0.75rem;
}

@media screen and (max-height: 600px) {
  .number {
    width: 1.25rem;
    height: 1.25rem;
    font-size: 0.625rem;
    margin-right: 0.5rem;
  }
}

.info h3 {
  font-size: 0.9375rem;
  color: #e65100;
  margin-bottom: 0.25rem;
}

.info p {
  font-size: 0.8125rem;
  color: #555;
  line-height: 1.5;
}

@media screen and (max-height: 600px) {
  .info h3 {
    font-size: 0.875rem;
  }
  .info p {
    font-size: 0.75rem;
  }
}

.warning {
  padding: 0 1rem;
  flex-shrink: 0;
}

@media screen and (max-height: 600px) {
  .warning {
    padding: 0 0.5rem;
  }
}

.warning p {
  background: rgba(255, 255, 255, 0.8);
  padding: 0.75rem;
  border-radius: 0.5rem;
  font-size: 0.75rem;
  color: #e65100;
  line-height: 1.5;
}
</style>