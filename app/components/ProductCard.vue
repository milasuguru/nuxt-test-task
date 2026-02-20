<script setup lang="ts">
const props = defineProps(['product'])
const halfPrice = computed(() => Math.ceil((props.product?.price || 0) / 2))
</script>

<template>
  <div class="card-concept" v-if="product">
    <div class="card__visual">
      <img :src="product.image" class="card__img" />
      <span class="wishlist-heart">♡</span>
    </div>
    <div class="card__info">
      <div class="price-row">
        <span class="price-val">{{ product.price?.toLocaleString() }} ₽</span>
        <span class="price-badge">{{ halfPrice.toLocaleString() }} ₽ × 2</span>
      </div>
      <p class="product-name">{{ product.name }}</p>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.card-concept {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  padding: 0px;
  gap: 31px; // Твой gap из Figma
  width: 290px;
  height: 256px;
}
.card__visual {
  width: 100%; height: 160px; background: #F6F6F6;
  display: flex; align-items: center; justify-content: center; position: relative;
}
.card__img { max-width: 80%; max-height: 80%; object-fit: contain; }
.wishlist-heart { position: absolute; top: 12px; right: 12px; font-size: 20px; }
.price-row { display: flex; align-items: center; gap: 10px; margin-bottom: 8px; }
.price-val { font-weight: 700; font-size: 16px; }
.price-badge { background: #000; color: #fff; padding: 2px 6px; font-size: 10px; font-weight: 700; }
.product-name { font-size: 13px; color: #666; margin: 0; }
</style>