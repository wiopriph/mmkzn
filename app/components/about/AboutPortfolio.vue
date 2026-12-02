<script setup lang="ts">
// "Продуктовый портфель" - фреймы 12928:2027 (1282x1360) и 12945:2329 (моб. 390x960).
// Десктоп: список в правой половине за вертикальной линией, пункты по 340px,
// слева внизу узор. Мобилка: пункты в столбик с линией под каждым, узора нет.
interface Direction { title: string; points: string[] }

defineProps<{
  title: string
  subtitle: string
  items: Direction[]
}>();
</script>

<template>
  <section class="portfolio">
    <div
      aria-hidden="true"
      class="pattern-holder"
    >
      <img
        src="/design/pattern-dialog.svg"
        alt=""
        loading="lazy"
        class="pattern"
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
        class="subtitle"
      >
        {{ subtitle }}
      </p>

      <ol class="list">
        <li
          v-for="(item, index) in items"
          :key="item.title"
          v-reveal="{ delay: index * 120 }"
          class="item"
        >
          <div class="item-head">
            <h3 class="item-title">
              {{ item.title }}
            </h3>

            <span
              class="number"
              aria-hidden="true"
            >{{ index + 1 }}</span>
          </div>

          <ul class="points">
            <li
              v-for="point in item.points"
              :key="point"
            >
              {{ point }}
            </li>
          </ul>
        </li>
      </ol>
    </div>
  </section>
</template>

<style scoped lang="scss">
.portfolio {
  position: relative;
  overflow: hidden;
  background: var(--color-paper);
}

.pattern-holder {
  display: none;

  @include from-lg {
    display: block;
    position: absolute;
    inset: 0;
    max-width: var(--container-max);
    margin-inline: auto;
    pointer-events: none;
  }
}

// узор макета 998x878 на x-377 y554 при высоте фрейма 1360, отражен по горизонтали
.pattern {
  position: absolute;
  left: -377px;
  bottom: -72px;
  width: 998px;
  max-width: none;
  transform: scaleX(-1);
}

.inner {
  position: relative;
  padding-block: calc(var(--spacing) * 15) calc(var(--spacing) * 14.75);

  @include from-lg {
    padding-bottom: calc(var(--spacing) * 21);
  }
}

.title {
  max-width: 22rem;
  @include text-display-sm;
  line-height: 1;

  @include from-lg {
    max-width: 41rem;
    @include text-display;
    line-height: 1.1;
  }
}

.subtitle {
  margin-top: calc(var(--spacing) * 4.25);
  @include text-body;

  @include from-lg {
    margin-top: calc(var(--spacing) * 3.75);
    @include text-lead;
    line-height: 1.4;
  }
}

.list {
  margin-top: calc(var(--spacing) * 15.25);

  @include from-lg {
    margin-top: calc(var(--spacing) * 5);
    margin-left: 50%;
    border-left: 1px solid var(--color-ink);
  }
}

.item {
  display: flex;
  flex-direction: column;
  padding-block: calc(var(--spacing) * 2.5);
  border-bottom: 1px solid var(--color-ink);

  & + & {
    min-height: 12.125rem;
  }

  @include from-lg {
    min-height: 21.25rem;
    padding: 0 0 calc(var(--spacing) * 5) calc(var(--spacing) * 5 - 1px);
    border-bottom: 0;

    & + & {
      min-height: 21.25rem;
      border-top: 1px solid var(--color-ink);
    }

    &:last-child {
      min-height: 16rem;
    }
  }
}

.item-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: calc(var(--spacing) * 4);
}

// название в две строки стоит по центру высоты цифры
.item-title {
  display: flex;
  align-items: center;
  max-width: 17.8125rem;
  min-height: 3.625rem;
  font-size: var(--text-body-sm);
  font-weight: 500;
  line-height: 1.6;
  text-transform: uppercase;
  white-space: pre-line;

  @include from-lg {
    max-width: 29.625rem;
    min-height: 6.6rem;
    font-size: var(--text-card);
  }
}

.number {
  font-size: 4rem;
  font-weight: 500;
  line-height: 1.1;

  @include from-lg {
    font-size: var(--text-display);
  }
}

.points {
  display: grid;
  gap: calc(var(--spacing) * 1.25);
  margin-top: auto;
  font-size: var(--text-small);
  line-height: 1.6;

  @include below-lg {
    text-wrap: balance;
  }

  @include from-lg {
    gap: calc(var(--spacing) * 2.5);
    max-width: 33.8125rem;
    padding-top: calc(var(--spacing) * 5);
    font-size: var(--text-body-sm);
  }
}
</style>
