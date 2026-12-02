<script setup lang="ts">
// Вводный текст - фреймы 12928:1858 (1282x960) и 12936:3529 (моб. 390x800).
// Колонка с x427, как заголовки каскадов; слева зигзаг из фирменного знака
// (на мобилке он же, зеркально, выглядывает из-за правого края).
defineProps<{
  lead: string
  paragraphs: string[]
}>();
</script>

<template>
  <section class="intro">
    <div
      aria-hidden="true"
      class="pattern-holder"
    >
      <img
        src="/design/about/pattern-zigzag.svg"
        alt=""
        width="386"
        height="1057"
        class="pattern"
      >
    </div>

    <div class="container">
      <div class="body">
        <h2
          v-reveal
          class="lead"
        >
          {{ lead }}
        </h2>

        <p
          v-for="(paragraph, index) in paragraphs"
          :key="paragraph"
          v-reveal="{ delay: 150 + index * 100 }"
          class="paragraph"
        >
          {{ paragraph }}
        </p>
      </div>
    </div>
  </section>
</template>

<style scoped lang="scss">
.intro {
  position: relative;
  overflow: hidden;
  background: var(--color-paper);
}

.pattern-holder {
  position: absolute;
  inset: 0;
  max-width: var(--container-max);
  margin-inline: auto;
  pointer-events: none;
}

.pattern {
  position: absolute;
  max-width: none;
  // моб.: фрейм узора 156x197 на x341 y347, рисунок занимает его левые 72px
  top: 21.6875rem;
  left: 21.3125rem;
  width: 4.5rem;
  height: auto;
  transform: scaleX(-1);

  // левые круги выходят за край макета на 65px: на экране шире макета видны целиком
  @include from-lg {
    top: -59px;
    left: -65px;
    width: 386px;
    transform: none;
  }
}

.body {
  position: relative;
  padding-block: calc(var(--spacing) * 12.5) calc(var(--spacing) * 18);

  @include from-lg {
    margin-left: 24.1875rem;
    padding-block: calc(var(--spacing) * 15) calc(var(--spacing) * 30.5);
  }
}

.lead {
  font-size: 2.5rem; // мобилка 40/48, токена нет
  font-weight: 500;
  line-height: 1.2;

  @include from-lg {
    @include text-h2;
    line-height: 1.2;
  }
}

.paragraph {
  margin-top: calc(var(--spacing) * 5);
  @include text-body;

  @include from-lg {
    max-width: 37.5rem;
    @include text-lead;
    line-height: 1.6;
  }

  .lead + & {
    // моб.: первый абзац уже - справа от него стоит узор
    @include below-lg {
      max-width: 20.5rem;
    }

    @include from-lg {
      margin-top: calc(var(--spacing) * 7.5);
    }
  }
}
</style>
