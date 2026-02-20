<template>
  <footer class="footer-main">
    <div class="footer-content">
      <div v-for="col in footerData" :key="col.title" class="footer-col">
        <h3 class="col-title">{{ col.title }}</h3>
        <nav class="links-stack">
          <a v-for="link in col.links" :key="link" href="#" class="footer-link">
            {{ link }}
          </a>
        </nav>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
interface FooterColumn {
  title: string;
  links: string[];
}

const footerData: FooterColumn[] = [
  { title: 'Каталог', links: ['Все бренды', 'Nike', 'Adidas', 'Puma', 'New Balance'] },
  { title: 'Помощь', links: ['Доставка', 'Заказ и оплата', 'Обмен и Возврат', 'F. A. Q.'] },
  { title: 'Информация', links: ['Преимущества', 'Гарантия и безопасность', 'Индивидуальный заказ', 'Акции'] },
  { title: 'Компания', links: ['О нас', 'Блог', 'Отзывы', 'Контакты'] }
]
</script>