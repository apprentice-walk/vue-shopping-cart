<template>
  <div class="product-list">
    <h2 class="section-title">商品列表</h2>
    <div 
      v-for="product in products" 
      :key="product.id" 
      class="product-card"
    >
      <div class="product-image-wrapper">
        <img :src="product.image" :alt="product.name" class="product-image">
      </div>
      <div class="product-info">
        <h3 class="product-name">{{ product.name }}</h3>
        <p class="product-desc">{{ product.description }}</p>
        <div class="product-tags">
          <span v-for="tag in product.tags" :key="tag" class="tag">{{ tag }}</span>
        </div>
        <div class="product-bottom">
          <span class="price">¥{{ product.price }}</span>
          <button @click="handleAddToCart(product)" class="add-btn">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="btn-icon">
              <line x1="12" y1="5" x2="12" y2="19"></line>
              <line x1="5" y1="12" x2="19" y2="12"></line>
            </svg>
            加入购物车
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  products: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['add-to-cart'])

function handleAddToCart(product) {
  emit('add-to-cart', product)
}
</script>

<style scoped>
.section-title {
  font-size: 20px;
  color: #333;
  margin: 0 0 20px 0;
}

.product-card {
  display: flex;
  background: white;
  border-radius: 12px;
  padding: 16px;
  margin-bottom: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: all 0.3s;
}

.product-card:hover {
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
  transform: translateY(-2px);
}

.product-image-wrapper {
  width: 120px;
  height: 120px;
  border-radius: 8px;
  overflow: hidden;
  flex-shrink: 0;
  margin-right: 16px;
}

.product-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.product-info {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.product-name {
  margin: 0 0 8px 0;
  font-size: 18px;
  color: #333;
}

.product-desc {
  margin: 0 0 12px 0;
  color: #666;
  font-size: 13px;
  line-height: 1.5;
}

.product-tags {
  display: flex;
  gap: 6px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}

.tag {
  background: #f0f2ff;
  color: #667eea;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 12px;
}

.product-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: auto;
}

.price {
  font-size: 22px;
  font-weight: bold;
  color: #e53935;
}

.add-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 16px;
  background: #4fa5c9ff;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
}

.add-btn:hover {
  opacity: 0.9;
  transform: scale(1.02);
}

.btn-icon {
  width: 16px;
  height: 16px;
}
</style>