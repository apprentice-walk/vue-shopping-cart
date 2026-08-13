<template>
  <div class="product-list">
    <h2>商品列表</h2>
    <div 
      v-for="product in products" 
      :key="product.id" 
      class="product-item"
    >
      <img :src="product.image" :alt="product.name" class="product-image">
      <div class="product-info">
        <h3>{{ product.name }}</h3>
        <p class="price">¥{{ product.price }}</p>
        <button @click="handleAddToCart(product)">加入购物车</button>
      </div>
    </div>
  </div>
</template>

<script setup>
// 定义props：接收父组件传过来的商品数据
const props = defineProps({
  products: {
    type: Array,
    required: true
  }
})

// 定义emit：向父组件发送事件
const emit = defineEmits(['add-to-cart'])

// 点击加入购物车时，向父组件发送事件，把商品传过去
function handleAddToCart(product) {
  emit('add-to-cart', product)
}
</script>

<style scoped>
.product-list {
  margin-bottom: 40px;
}

.product-item {
  display: flex;
  align-items: center;
  padding: 15px;
  border: 1px solid #eee;
  margin-bottom: 10px;
  border-radius: 8px;
}

.product-image {
  width: 80px;
  height: 80px;
  object-fit: cover;
  border-radius: 4px;
  margin-right: 15px;
}

.product-info {
  flex: 1;
}

.price {
  color: #e53935;
  font-weight: bold;
}

button {
  padding: 8px 16px;
  background-color: #1976d2;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #1565c0;
}
</style>