<template>
  <div class="app">
    <header class="app-header">
      <h1>🛒 简易购物车</h1>
      <p class="subtitle">Vue3 + Vite 实战项目</p>
    </header>

    <div class="main-content">
      <!-- 商品列表组件 -->
      <ProductList 
        :products="products" 
        @add-to-cart="addToCart" 
      />

      <!-- 购物车组件 -->
      <Cart 
        :cart="cart" 
        @increase="increaseQuantity" 
        @decrease="decreaseQuantity" 
        @remove="removeFromCart" 
      />
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
// 引入两个子组件
import ProductList from './components/ProductList.vue'
import Cart from './components/Cart.vue'

// 商品数据
const products = ref([
  { id: 1, name: '机械键盘', price: 299, image: 'https://picsum.photos/200/200?random=1' },
  { id: 2, name: '无线鼠标', price: 159, image: 'https://picsum.photos/200/200?random=2' },
  { id: 3, name: '蓝牙耳机', price: 399, image: 'https://picsum.photos/200/200?random=3' },
  { id: 4, name: '显示器支架', price: 199, image: 'https://picsum.photos/200/200?random=4' },
  { id: 5, name: 'USB扩展坞', price: 249, image: 'https://picsum.photos/200/200?random=5' },
])

// 购物车数据：从localStorage读取
const cart = ref(JSON.parse(localStorage.getItem('cart')) || [])

// 加入购物车
function addToCart(product) {
  const existingItem = cart.value.find(item => item.id === product.id)
  if (existingItem) {
    existingItem.quantity++
  } else {
    cart.value.push({ ...product, quantity: 1 })
  }
}

// 增加数量
function increaseQuantity(item) {
  item.quantity++
}

// 减少数量
function decreaseQuantity(item) {
  if (item.quantity > 1) {
    item.quantity--
  } else {
    removeFromCart(item.id)
  }
}

// 删除商品
function removeFromCart(productId) {
  cart.value = cart.value.filter(item => item.id !== productId)
}

// 监听购物车变化，自动保存到本地
watch(cart, (newCart) => {
  localStorage.setItem('cart', JSON.stringify(newCart))
}, { deep: true })
</script>

<style scoped>
.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 40px 20px;
}

.app-header {
  text-align: center;
  color: white;
  margin-bottom: 40px;
}

.app-header h1 {
  font-size: 36px;
  margin: 0 0 10px 0;
}

.subtitle {
  margin: 0;
  opacity: 0.9;
  font-size: 16px;
}

.main-content {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

/* 响应式：屏幕小的时候上下排列 */
@media (max-width: 768px) {
  .main-content {
    grid-template-columns: 1fr;
  }
}
</style>