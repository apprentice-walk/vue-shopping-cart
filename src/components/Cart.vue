<template>
  <div class="cart">
    <div class="cart-header">
      <h2 class="section-title">购物车</h2>
      <span v-if="cart.length > 0" class="cart-badge">{{ totalCount }}件</span>
    </div>
    
    <div v-if="cart.length === 0" class="empty-cart">
      <svg class="empty-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
        <circle cx="9" cy="21" r="1"></circle>
        <circle cx="20" cy="21" r="1"></circle>
        <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"></path>
      </svg>
      <p>购物车是空的</p>
      <p class="empty-tip">快去挑选心仪的商品吧~</p>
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
          <p class="cart-item-desc">{{ item.description }}</p>
          <p class="cart-item-price">¥{{ item.price }}</p>
        </div>
        <div class="cart-item-right">
          <div class="quantity-control">
            <button @click="handleDecrease(item)" class="qty-btn">-</button>
            <span class="quantity">{{ item.quantity }}</span>
            <button @click="handleIncrease(item)" class="qty-btn">+</button>
          </div>
          <div class="cart-item-total">¥{{ item.price * item.quantity }}</div>
          <button @click="handleRemove(item.id)" class="remove-btn">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="remove-icon">
              <polyline points="3 6 5 6 21 6"></polyline>
              <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path>
            </svg>
          </button>
        </div>
      </div>
      
      <div class="cart-footer">
        <div class="cart-summary">
          <span>共 {{ totalCount }} 件商品</span>
        </div>
        <div class="cart-total">
          合计：<span class="total-price">¥{{ totalPrice }}</span>
        </div>
        <button class="checkout-btn">去结算</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  cart: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['increase', 'decrease', 'remove'])

const totalCount = computed(() => {
  return props.cart.reduce((sum, item) => sum + item.quantity, 0)
})

const totalPrice = computed(() => {
  return props.cart.reduce((sum, item) => sum + item.price * item.quantity, 0)
})

function handleIncrease(item) {
  emit('increase', item)
}

function handleDecrease(item) {
  emit('decrease', item)
}

function handleRemove(productId) {
  emit('remove', productId)
}
</script>

<style scoped>
.cart {
  background: white;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  position: sticky;
  top: 20px;
  align-self: start;
}

.cart-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 20px;
  padding-bottom: 16px;
  border-bottom: 1px solid #f0f0f0;
}

.section-title {
  font-size: 20px;
  color: #333;
  margin: 0;
}

.cart-badge {
  background: #e53935;
  color: white;
  padding: 2px 10px;
  border-radius: 12px;
  font-size: 12px;
}

.empty-cart {
  text-align: center;
  padding: 60px 20px;
  color: #999;
}

.empty-icon {
  width: 80px;
  height: 80px;
  margin-bottom: 16px;
  opacity: 0.3;
}

.empty-cart p {
  margin: 8px 0;
}

.empty-tip {
  font-size: 13px;
  color: #ccc;
}

.cart-item {
  display: flex;
  padding: 16px 0;
  border-bottom: 1px solid #f5f5f5;
}

.cart-item:last-child {
  border-bottom: none;
}

.cart-item-image {
  width: 70px;
  height: 70px;
  object-fit: cover;
  border-radius: 6px;
  margin-right: 12px;
  flex-shrink: 0;
}

.cart-item-info {
  flex: 1;
  min-width: 0;
}

.cart-item-info h4 {
  margin: 0 0 4px 0;
  font-size: 15px;
  color: #333;
}

.cart-item-desc {
  margin: 0 0 4px 0;
  color: #999;
  font-size: 12px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.cart-item-price {
  margin: 0;
  color: #e53935;
  font-size: 14px;
  font-weight: bold;
}

.cart-item-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 8px;
  margin-left: 12px;
}

.quantity-control {
  display: flex;
  align-items: center;
  gap: 10px;
}

.qty-btn {
  width: 28px;
  height: 28px;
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
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.quantity {
  min-width: 24px;
  text-align: center;
  font-weight: bold;
  font-size: 14px;
}

.cart-item-total {
  font-weight: bold;
  color: #e53935;
  font-size: 16px;
}

.remove-btn {
  background: none;
  border: none;
  color: #ccc;
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
  transition: all 0.2s;
}

.remove-btn:hover {
  color: #e53935;
  background: #ffebee;
}

.remove-icon {
  width: 18px;
  height: 18px;
}

.cart-footer {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 2px solid #f0f0f0;
}

.cart-summary {
  color: #666;
  font-size: 14px;
  margin-bottom: 12px;
}

.cart-total {
  font-size: 16px;
  color: #333;
  margin-bottom: 16px;
  text-align: right;
}

.total-price {
  color: #e53935;
  font-size: 28px;
  font-weight: bold;
}

.checkout-btn {
  width: 100%;
  padding: 14px;
  background:#4fa5c9ff;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s;
}

.checkout-btn:hover {
  opacity: 0.9;
  transform: translateY(-1px);
}
</style>