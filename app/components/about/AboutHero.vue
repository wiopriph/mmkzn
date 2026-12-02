<script setup lang="ts">
// Hero "О компании" - фреймы 12867:4604 (1282x700) и 12936:3424 (моб. 390x800):
// заголовок 96/96 (моб. 60/60) под шапкой и подзаголовок. В макете фон - плоская
// синяя заливка; по решению владельца под ней идет видео с причала, поэтому
// поверх видео лежит синяя вуаль: белый заголовок приходится на светлое небо.
defineProps<{
  title: string
  text: string
  image: { src: string; alt: string }
  video?: string
  videoMobile?: string
}>();
</script>

<template>
  <SectionVideoBand
    :image="image"
    :video="video"
    :videoMobile="videoMobile"
    sizes="xs:200vw sm:200vw md:100vw lg:100vw xl:1440px"
    isPriority
    class="hero"
  >
    <div class="inner">
      <div class="container">
        <h1
          v-reveal
          class="title"
        >
          {{ title }}
        </h1>

        <p
          v-reveal="{ delay: 150 }"
          class="text"
        >
          {{ text }}
        </p>
      </div>
    </div>
  </SectionVideoBand>
</template>

<style scoped lang="scss">
.hero {
  --band-min-height: 50rem;

  background: var(--color-brand-mid);

  @include from-lg {
    --band-min-height: 43.75rem;
  }
}

.inner {
  position: relative;
  min-height: var(--band-min-height);
  padding-top: calc(var(--spacing) * 24.25);

  @include from-lg {
    padding-top: calc(var(--spacing) * 18.5);
  }

  // вуаль плотнее сверху, где текст, и почти сходит на нет к низу кадра
  &::before {
    content: '';
    position: absolute;
    inset: 0;
    z-index: -1;
    background: linear-gradient(
      180deg,
      color-mix(in srgb, var(--color-brand-mid) 76%, transparent) 0%,
      color-mix(in srgb, var(--color-brand-mid) 54%, transparent) 45%,
      color-mix(in srgb, var(--color-brand-mid) 20%, transparent) 100%
    );
  }
}

.title {
  @include text-display-sm;
  line-height: 1;

  @include from-lg {
    max-width: 61rem;
    @include text-display;
  }
}

.text {
  max-width: 19rem; // перенос как в моб. макете: "...материалов / и бетона"
  margin-top: calc(var(--spacing) * 5.75);
  @include text-body;

  @include from-lg {
    max-width: none;
    margin-top: calc(var(--spacing) * 7.75);
    @include text-lead;
    line-height: 1.3;
  }
}
</style>
