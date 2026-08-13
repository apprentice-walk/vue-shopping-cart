<template>
  <div class="cart">
    <h2>购物车</h2>
    <div v-if="cart.length === 0" class="empty-cart">
      <div class="empty-icon">🛒</div>
      <p>购物车是空的，快去添加商品吧~</p>
    </div>
    <div v-else class="cart-content">
      <div 
        v-for="item in cart" 
        :key="item.id" 
        class="cart-item"
      >
        <img :src="item.image" :alt="item.name" class="cart-item-image">
        <div class="cart-item-info">
          <h4>{{ item.name }}</h4>
          <p class="cart-item-price">单价：¥{{ item.price }}</p>
        </div>
        <div class="quantity-control">
          <button @click="handleDecrease(item)" class="qty-btn">-</button>
          <span class="quantity">{{ item.quantity }}</span>
          <button @click="handleIncrease(item)" class="qty-btn">+</button>
        </div>
        <div class="cart-item-total">
          ¥{{ item.price * item.quantity }}
        </div>
        <button @click="handleRemove(item.id)" class="remove-btn">删除</button>
      </div>
      <div class="cart-footer">
        <div class="cart-count">共 {{ totalCount }} 件商品</div>
        <div class="cart-total">
          合计：<span class="total-price">¥{{ totalPrice }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

// 接收父组件传过来的购物车数据
const props = defineProps({
  cart: {
    type: Array,
    required: true
  }
})

// 定义向父组件发送的事件
const emit = defineEmits(['increase', 'decrease', 'remove'])

// 计算商品总数
const totalCount = computed(() => {
  return props.cart.reduce((sum, item) => sum + item.quantity, 0)
})

// 计算总价
const totalPrice = computed(() => {
  return props.cart.reduce((sum, item) => sum + item.price * item.quantity, 0)
})

// 增加数量
function handleIncrease(item) {
  emit('increase', item)
}

// 减少数量
function handleDecrease(item) {
  emit('decrease', item)
}

// 删除商品
function handleRemove(productId) {
  emit('remove', productId)
}
</script>

<style scoped>
.cart {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
}

h2 {
  margin-top: 0;
  margin-bottom: 20px;
  color: #333;
  border-bottom: 2px solid #f0f0f0;
  padding-bottom: 12px;
}

.empty-cart {
  text-align: center;
  padding: 60px 20px;
  color: #999;
}

.empty-icon {
  font-size: 64px;
  margin-bottom: 16px;
}

.cart-item {
  display: flex;
  align-items: center;
  padding: 16px;
  border: 1px solid #f0f0f0;
  border-radius: 8px;
  margin-bottom: 12px;
  transition: all 0.3s;
}

.cart-item:hover {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transform: translateY(-2px);
}

.cart-item-image {
  width: 60px;
  height: 60px;
  object-fit: cover;
  border-radius: 6px;
  margin-right: 16px;
}

.cart-item-info {
  flex: 1;
}

.cart-item-info h4 {
  margin: 0 0 6px 0;
  color: #333;
}

.cart-item-price {
  margin: 0;
  color: #999;
  font-size: 14px;
}

.quantity-control {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 0 20px;
}

.qty-btn {
  width: 32px;
  height: 32px;
  border: 1px solid #ddd;
  background: #f5f5f5;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.qty-btn:hover {
  background: #1976d2;
  color: white;
  border-color: #1976d2;
}

.quantity {
  min-width: 24px;
  text-align: center;
  font-weight: bold;
}

.cart-item-total {
  min-width: 80px;
  text-align: right;
  font-weight: bold;
  color: #e53935;
  margin-right: 20px;
}

.remove-btn {
  padding: 6px 12px;
  background: #fff;
  color: #e53935;
  border: 1px solid #e53935;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
}

.remove-btn:hover {
  background: #e53935;
  color: white;
}

.cart-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 20px;
  border-top: 2px solid #f0f0f0;
  margin-top: 20px;
}

.cart-count {
  color: #666;
  font-size: 14px;
}

.cart-total {
  font-size: 18px;
  color: #333;
}

.total-price {
  color: #e53935;
  font-size: 24px;
  font-weight: bold;
}
</style>