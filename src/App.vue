<template>
  <div class="app">
    <header class="app-header">
      <div class="header-content">
        <div class="logo">
          <svg class="cart-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="9" cy="21" r="1"></circle>
            <circle cx="20" cy="21" r="1"></circle>
            <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path>
          </svg>
          <div class="title-group">
            <h1>数码好物商城</h1>
            <p class="subtitle">精选数码配件 · 品质生活</p>
          </div>
        </div>
      </div>
    </header>

    <div class="main-content">
      <ProductList 
        :products="products" 
        @add-to-cart="addToCart" 
      />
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
import ProductList from './components/ProductList.vue'
import Cart from './components/Cart.vue'

// 引入本地图片
import keyboardImg from './assets/机械键盘.webp'
import mouseImg from './assets/无线鼠标.webp'
import earphoneImg from './assets/蓝牙耳机.webp'
import standImg from './assets/显示器支架.webp'
import hubImg from './assets/USB扩展坞.webp'

// 商品数据
const products = ref([
  { 
    id: 1, 
    name: '机械键盘', 
    price: 299, 
    description: '青轴机械键盘，RGB背光，104键全键无冲',
    tags: ['热插拔', 'RGB背光', '青轴'],
    image: keyboardImg  // 换成引入的变量
  },
  { 
    id: 2, 
    name: '无线鼠标', 
    price: 159, 
    description: '2.4G无线连接，静音按键，续航12个月',
    tags: ['无线', '静音', '长续航'],
    image: mouseImg
  },
  { 
    id: 3, 
    name: '蓝牙耳机', 
    price: 399, 
    description: '主动降噪，入耳式，续航30小时',
    tags: ['降噪', '蓝牙5.3', '入耳式'],
    image: earphoneImg
  },
  { 
    id: 4, 
    name: '显示器支架', 
    price: 199, 
    description: '铝合金材质，升降旋转，承重9kg',
    tags: ['铝合金', '升降', '旋转'],
    image: standImg
  },
  { 
    id: 5, 
    name: 'USB扩展坞', 
    price: 249, 
    description: 'Type-C扩展，11合1，支持4K投屏',
    tags: ['Type-C', '11合1', '4K'],
    image: hubImg
  },
])

const cart = ref(JSON.parse(localStorage.getItem('cart')) || [])

function addToCart(product) {
  const existingItem = cart.value.find(item => item.id === product.id)
  if (existingItem) {
    existingItem.quantity++
  } else {
    cart.value.push({ ...product, quantity: 1 })
  }
}

function increaseQuantity(item) {
  item.quantity++
}

function decreaseQuantity(item) {
  if (item.quantity > 1) {
    item.quantity--
  } else {
    removeFromCart(item.id)
  }
}

function removeFromCart(productId) {
  cart.value = cart.value.filter(item => item.id !== productId)
}

watch(cart, (newCart) => {
  localStorage.setItem('cart', JSON.stringify(newCart))
}, { deep: true })
</script>

<style scoped>
.app {
  min-height: 100vh;
  background: #f5f7fa;
}

.app-header {
  background: #a0a0a0ff;
  padding: 30px 20px;
  color: white;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.cart-icon {
  width: 40px;
  height: 40px;
  flex-shrink: 0;
}

.title-group {
  display: flex;
  flex-direction: column;
}

.app-header h1 {
  font-size: 28px;
  margin: 0;
  color: white;
  line-height: 1.2;
}

.subtitle {
  margin: 4px 0 0 0;
  opacity: 0.9;
  font-size: 14px;
  color: white;
}

.main-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 30px 20px 40px;
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 30px;
}

@media (max-width: 768px) {
  .main-content {
    grid-template-columns: 1fr;
  }
}
</style>