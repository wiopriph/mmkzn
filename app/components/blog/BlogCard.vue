<script setup lang="ts">
// Карточка новости из макета "БЛОГ" (390x580, моб. 366x501): фото, затемнение
// снизу, заголовок слева внизу, дата в правом нижнем углу. Используется в ленте
// блога и в блоке "Другие новости" на странице статьи.
const props = defineProps<{
  path: string
  title: string
  publishedAt: string
  cover?: { src: string; alt: string }
}>();

const date = computed(() =>
  new Date(props.publishedAt).toLocaleDateString('ru-RU', { day: '2-digit', month: '2-digit', year: '2-digit' }));
</script>

<template>
  <NuxtLink
    :to="`${path}/`"
    class="card"
  >
    <NuxtImg
      v-if="cover"
      format="webp"
      :src="cover.src"
      :alt="cover.alt"
      width="780"
      height="1160"
      fit="cover"
      sizes="100vw md:390px"
      loading="lazy"
      class="cover"
    />

    <span
      aria-hidden="true"
      class="shade"
    />

    <span class="caption">
      <span class="card-title">{{ title }}</span>

      <span class="date">{{ date }}</span>
    </span>
  </NuxtLink>
</template>

<style scoped lang="scss">
.card {
  position: relative;
  display: block;
  aspect-ratio: 366 / 501;
  overflow: hidden;
  background: var(--color-brand-mid);

  @include from-md {
    aspect-ratio: 390 / 580;
  }

  &:hover .cover,
  &:focus-visible .cover {
    transform: scale(1.05);
  }
}

.cover {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s;
}

.shade {
  position: absolute;
  inset: 0;
  background: var(--gradient-hero-bottom);
}

.caption {
  position: absolute;
  inset-inline: 0;
  bottom: 0;
  padding: calc(var(--spacing) * 3.25);
  color: var(--color-paper);

  @include from-md {
    padding: calc(var(--spacing) * 5);
  }
}

// дата стоит в правом нижнем углу, первая строка заголовка может идти над ней
.card-title {
  display: block;
  max-width: 15.5rem;
  font-size: 0.9375rem; // мобилка 15/21.1, токена нет
  font-weight: 500;
  line-height: 1.4;
  text-transform: uppercase;

  @include from-md {
    max-width: 21rem;
    font-size: var(--text-card);
    line-height: 1.3;
  }
}

.date {
  position: absolute;
  right: calc(var(--spacing) * 3.25);
  bottom: calc(var(--spacing) * 3.25);
  font-size: 0.9375rem;
  line-height: 1.4;

  @include from-md {
    right: calc(var(--spacing) * 5);
    bottom: calc(var(--spacing) * 5);
    @include text-caption;
  }
}
</style>
