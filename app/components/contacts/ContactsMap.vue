<script setup lang="ts">
// Карта - фреймы 13227:4703 (1280x700) и 13228:5301 (моб. 390x800).
// По ТЗ карта ленивая: до первого клика стоит картинка из макета (не роняет LCP
// и не перехватывает прокрутку страницы), по клику на ее месте загружается
// виджет Яндекс.Карт с карточкой организации.
defineProps<{
  title: string
  image: { src: string; alt: string }
  openLabel: string
  frameTitle: string
  widget: string
}>();

const isActive = ref(false);
</script>

<template>
  <section class="map">
    <h2 class="visually-hidden">
      {{ title }}
    </h2>

    <iframe
      v-if="isActive"
      :src="widget"
      :title="frameTitle"
      allowfullscreen
      class="frame"
    />

    <button
      v-else
      type="button"
      class="poster"
      @click="isActive = true"
    >
      <NuxtImg
        format="webp"
        :src="image.src"
        :alt="image.alt"
        width="2560"
        height="1347"
        sizes="xs:200vw sm:200vw md:100vw lg:100vw xl:1440px"
        loading="lazy"
        class="image"
      />

      <span class="open">{{ openLabel }}</span>
    </button>
  </section>
</template>

<style scoped lang="scss">
.map {
  position: relative;
  height: 50rem;
  overflow: hidden;
  background: #9fd2f4; // вода на карте - пока картинка грузится

  @include from-md {
    height: 43.75rem;
  }
}

.frame,
.poster {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  border: 0;
}

.poster {
  display: block;
  padding: 0;
  cursor: pointer;
}

// кадр макета прижат к левому верхнему углу: метка остается в кадре на любой ширине
.image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: left top;
}

.open {
  position: absolute;
  left: 50%;
  bottom: calc(var(--spacing) * 10);
  display: inline-flex;
  align-items: center;
  height: calc(var(--spacing) * 15.5);
  padding-inline: calc(var(--spacing) * 9.5);
  border-radius: var(--radius-pill);
  background: var(--color-paper);
  color: var(--color-ink);
  @include text-button;
  text-transform: uppercase;
  white-space: nowrap;
  transform: translateX(-50%);
  box-shadow: 0 0.25rem 1.5rem rgb(0 0 0 / 0.18);
  transition: background-color 0.2s, color 0.2s;

  .poster:hover &,
  .poster:focus-visible & {
    background: var(--color-brand);
    color: var(--color-paper);
  }
}
</style>
