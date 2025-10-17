<template>
  <div :class="categoryClass" class="catalog-section">
    <div v-if="isLoading" class="loader-container">
      <div class="loader"></div>
    </div>
    <div v-else-if="product && (category === 'men\'s clothing' || category === 'women\'s clothing')" class="product-container">
      <div class="product-display">
        <img v-if="product.image" :src="product.image" alt="">
        </div>
      <div class="product-detail">
        <h4 class="category"><span id="product-category">{{ product.category }}</span><div>{{ product.rating.rate }}/5 <span v-for="i in 5" :key="i" :class="i <= Math.round(product.rating.rate) ? 'star gold' : 'star silver'">★</span></div></h4>
        <p id="product-description">{{ product.description }}</p>
        <h2 id="product-name">{{ product.title }}</h2>
        <h2 id="price">฿{{ product.price }}</h2>
        <div class="button-nav">
          <button class="buy">Buy Now</button>
          <button class="nextBtn" @click="nextProduct">Next Product</button>
        </div>
      </div>
    </div>

    <div v-else class="product-unavailable">
      <h1>Coming Soon...</h1>
      <button @click="nextProduct">Next Product</button>
    </div>
  </div>
</template>

<script setup>
import {ref, computed} from 'vue'

const index = ref(1);
const product = ref(null)
const category = ref('')
const isLoading = ref(false)


const fetchProduct = async () => {
  isLoading.value = true
  const res = await fetch(`https://fakestoreapi.com/products/${index.value}`)
  const data = await res.json()
  
  if (data.category === "men's clothing" || data.category === "women's clothing") {
    product.value = data
    category.value = data.category
  } else {
    product.value = {title: "Unavailable Product", image: '', price: '', category: 'unavailable',}
    category.value = 'unavailable'
  }

  isLoading.value = false
}

fetchProduct()

const nextProduct = async () => {
  index.value++
  if (index.value > 20) {
    index.value = 1
  }
  await fetchProduct()
}

const categoryClass = computed(() => {
  if (category.value === "men's clothing") return 'page-men'
  if (category.value === "women's clothing") return 'page-women'
  return 'page-unavailable'
})
</script>

<style>
:root {
  --men-bg: #afcfff;
  --women-bg: #edbbff;
  --men-tag: #1a3262;
  --women-tag: #640082;
  --unavailable-bg: #e3e3ad;
  --unavailable-text: #f9fafb;
}

.catalog-section {
  display: flex;
  flex-direction: column;
  gap: 30px;
  align-items: center;
  justify-content: center;
  }

.product-container, .product-unavailable {
  border: none;
  border-radius: 2px;
  margin-top: 60px;
  width: 1000px;
  height: 460px;
  display: flex;
  padding-right: 30px;
  background-color: white;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
}

.product-display {
  flex: 0.65;
  display: flex;
  align-items: center;
  justify-content: center;
}

.product-detail {
  flex: 1;
  padding: 15px;
  display: grid;
  grid-template-rows: 1.2fr 6fr 1fr 1fr;
  padding: 50px 0;
}

img {
  width: 220px;
  padding-bottom: 15px;
}

.category {
  border-bottom: solid 1px gray;
  margin-bottom: 4px;
  padding-bottom: 8px;
  display: flex;
  justify-content: space-between;
}

#product-category {
  padding: 8px 12px;
  border-radius: 1px;
}

#product-name {
  border-bottom: gray 1px solid;
  display: flex;
  align-items: center;
  padding-bottom: 5px;
}

.page-men {
  background: linear-gradient(to bottom, var(--men-bg) 75%, white 25%);
}

.page-women {
  background: linear-gradient(to bottom, var(--women-bg) 75%, white 25%);
}

.page-men #product-category {
  background-color: var(--men-bg);
  color: white;
}

.page-women #product-category {
  background-color: var(--women-bg);
  color: white
}

.page-men #price {
  color: var(--men-tag);
  padding-top: 5px;
}

.page-women #price {
  color: var(--women-tag);
  padding-top: 5px;
}

.page-men .nextBtn {
  border-color: var(--men-tag);
  color: var(--men-tag);
}

.page-women .nextBtn {
  border-color: var(--women-tag);
  color: var(--women-tag);
}

.page-men .buy {
  border-color: var(--men-tag);
  background: var(--men-tag);
  color: white;
}

.page-women .buy {
  border-color: var(--women-tag);
  background: var(--women-tag);
  color: white;
}

.page-unavailable {
  background: linear-gradient(to bottom, gray 75%, white 25%);
}

.product-unavailable {
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 40px;
}

.loader-container {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 100%;
  background-color: white;
  padding-top: 200px;
}

.loader {
  border: 16px solid #f3f3f3;
  border-radius: 50%;
  border-top: 16px solid #3498db;
  width: 120px;
  height: 120px;
  animation: spin 2s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.star {
  font-size: 22px;
  color: silver;
  transition: color 0.3s ease;
}

.star.gold {
  color: gold;
}

</style>