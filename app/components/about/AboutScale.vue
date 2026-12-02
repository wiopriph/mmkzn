<script setup lang="ts">
// "Наш масштаб и инфраструктурный потенциал" - фреймы 12928:1946 (1282x960)
// и 12936:3552 (моб. 390x1100): карта водохранилища, цветной знак и две
// "розы" из линий; текст прижат к низу секции. Адрес в тексте - курсивом.
defineProps<{
  title: string
  textBefore: string
  address: string
  textAfter: string
}>();
</script>

<template>
  <section class="scale">
    <div
      aria-hidden="true"
      class="decor"
    >
      <img
        src="/design/about/scale-map.svg"
        alt=""
        width="1683"
        height="1120"
        loading="lazy"
        class="map"
      >

      <!-- линии макета: координаты десктопного фрейма 1282x960 -->
      <svg
        viewBox="0 0 1282 960"
        fill="none"
        stroke-width="6"
        class="lines lines-desk"
      >
        <g opacity="0.9">
          <path
            d="M850 958L1276 638M850 638L1276 958"
            stroke="#FF0000"
          />

          <path
            d="M850 799H1276M1063 638V958M427 640L853 320M321 240L853 640"
            stroke="#fff"
          />

          <path
            d="M428 481H854M641 320V640"
            stroke="#E9040D"
          />
        </g>
      </svg>

      <!-- то же для моб. фрейма 390x1100 -->
      <svg
        viewBox="0 0 390 1100"
        fill="none"
        stroke-width="4"
        class="lines lines-mob"
      >
        <g opacity="0.9">
          <path
            d="M195 687L378 825M195 825L378 687"
            stroke="#FF0000"
          />

          <path
            d="M195 756H378M286.5 687V825M49 688L270 521M49 577L195 687"
            stroke="#fff"
          />

          <path
            d="M49 633H195M122 568V698"
            stroke="#E9040D"
          />
        </g>
      </svg>

      <img
        src="/design/about/sign-color.svg"
        alt=""
        width="229"
        height="181"
        class="sign"
      >
    </div>

    <div class="container inner">
      <h2
        v-reveal
        class="title"
      >
        {{ title }}
      </h2>

      <p
        v-reveal="{ delay: 150 }"
        class="text"
      >
        {{ textBefore }} <em>{{ address }}</em> {{ textAfter }}
      </p>
    </div>
  </section>
</template>

<style scoped lang="scss">
.scale {
  position: relative;
  overflow: hidden;
  background-image: var(--gradient-section);
  color: var(--color-paper);

  @include from-lg {
    background: var(--color-brand);
  }
}

.decor {
  position: absolute;
  inset: 0;
  max-width: 80.125rem; // фрейм макета 1282px
  margin-inline: auto;
  pointer-events: none;
}

// фрейм карты в макете: 1653x1100 на мобилке, 1683x1120 со сдвигом -160 на десктопе
.map {
  position: absolute;
  top: 0;
  left: 0;
  width: 1653px;
  max-width: none;
  height: auto;
  opacity: 0.5;
  mix-blend-mode: luminosity;

  @include from-lg {
    top: -160px;
    width: 1683px;
  }
}

.lines {
  position: absolute;
  top: 0;
  left: 0;
  overflow: visible;
}

.lines-mob {
  width: 390px;
  height: 1100px;

  @include from-lg {
    display: none;
  }
}

.lines-desk {
  display: none;

  @include from-lg {
    display: block;
    width: 1282px;
    height: 960px;
  }
}

.sign {
  position: absolute;
  top: 436px;
  left: 261px;
  width: 117px;
  height: auto;

  @include from-lg {
    top: 59px;
    left: 80px;
    width: 229px;
  }
}

.inner {
  position: relative;
  display: flex;
  flex-direction: column;
  min-height: 68.75rem;
  padding-block: calc(var(--spacing) * 17.25) calc(var(--spacing) * 17);

  @include from-lg {
    min-height: 60rem;
    padding-block: calc(var(--spacing) * 15) calc(var(--spacing) * 14.25);
    padding-left: calc(var(--container-pad-md) + 24.1875rem);
  }
}

.title {
  @include text-display-sm;
  line-height: 1;
  white-space: pre-line;

  @include from-lg {
    @include text-h2;
    line-height: 1.2;
  }
}

.text {
  margin-top: auto;
  padding-top: calc(var(--spacing) * 10);
  @include text-body;
  line-height: 1.6;

  @include from-lg {
    max-width: 32rem; // шесть строк, как в макете
    @include text-lead;
    line-height: 1.6;
  }

  em {
    font-style: italic;
  }
}
</style>
