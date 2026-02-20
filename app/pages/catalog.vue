<script setup lang="ts">

interface Product {
  id: number;
  name: string;
  price: number;
  image: string;
}

interface ApiResponse {
  total: number;
  totalPages: number;
  currentPage: number;
  products: Product[];
}

const API_URL = 'https://test-task-api.tapir.ws/products';

const products = ref<Product[]>([]);
const currentPage = ref(1);
const totalPages = ref(1);
const pending = ref(false);
const error = ref(false);

const { data, error: fetchError } = await useAsyncData<ApiResponse>('products-ssr', () =>
  $fetch(API_URL, { params: { page: 1, limit: 12 } })
);

if (data.value) {
  products.value = data.value.products;
  totalPages.value = data.value.totalPages;
  currentPage.value = data.value.currentPage;
}

if (fetchError.value) error.value = true;

/** Логика "Показать ещё" */
const loadMore = async () => {
  if (currentPage.value >= totalPages.value) return;

  pending.value = true;
  error.value = false;

  try {
    const response = await $fetch<ApiResponse>(API_URL, {
      params: { page: currentPage.value + 1, limit: 12 }
    });

    products.value.push(...response.products);
    currentPage.value = response.currentPage;
    totalPages.value = response.totalPages;
  } catch (e) {
    error.value = true;
  } finally {
    pending.value = false;
  }
};

const getHalfPrice = (price: number): number => Math.ceil(price / 2);
</script>

<template>
  <main class="catalog">
    <div class="catalog__container">
      <h1 class="catalog__title">КАТАЛОГ</h1>

      <div class="catalog__grid">
        <a 
          v-for="product in products" 
          :key="product.id" 
          href="#" 
          class="product-card"
        >
          <div class="product-card__visual">
            <div 
              class="product-card__image" 
              :style="{ backgroundImage: `url(${product.image})` }"
            ></div>
            <button class="product-card__favorite" @click.prevent>
              ♡
            </button>
          </div>
          
          <div class="product-card__info">
            <div class="product-card__price-row">
              <span class="product-card__price-main">
                {{ product.price.toLocaleString() }} ₽
              </span>
              <span class="product-card__price-badge">
                {{ getHalfPrice(product.price).toLocaleString() }} ₽ × 2
              </span>
            </div>
            <p class="product-card__name">{{ product.name }}</p>
          </div>
        </a>
      </div>

      <div class="catalog__pagination pagination">
        <button 
          v-if="currentPage < totalPages && !pending && !error"
          class="pagination__btn-more"
          @click="loadMore"
        >
          Показать еще
        </button>

        <p v-if="pending" class="pagination__loading">Загрузка...</p>

        <div v-if="error" class="pagination__error-block">
          <p class="pagination__error-text">Произошла ошибка, попробуйте позже</p>
          <button class="pagination__btn-retry" @click="loadMore">
            Повторить
          </button>
        </div>
      </div>
    </div>
  </main>
</template>