<script setup lang="ts">
// "Почему выбирают ООО «МИРУМИР»?" - фреймы 12928:2069 (1282x1300) и 12948:2418
// (моб. 390x900). Три довода: заголовок слева, номер справа, текст с x427
// (моб. x49). На мобилке заголовок секции набран лесенкой - отдельная строка
// контента с пробелами, для скринридеров читается обычный заголовок.
interface Reason { title: string; text: string }

const props = defineProps<{
  title: string
  titleMobile: string
  items: Reason[]
}>();

const plainTitle = computed(() => props.title.replace(/\s+/g, ' '));
</script>

<template>
  <section class="why">
    <div class="container inner">
      <h2
        v-reveal
        class="title"
        :aria-label="plainTitle"
      >
        <span
          aria-hidden="true"
          class="title-mob"
        >{{ titleMobile }}</span>

        <span
          aria-hidden="true"
          class="title-desk"
        >{{ title }}</span>
      </h2>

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
            >{{ String(index + 1).padStart(2, '0') }}</span>
          </div>

          <p class="text">
            {{ item.text }}
          </p>
        </li>
      </ol>
    </div>
  </section>
</template>

<style scoped lang="scss">
.why {
  background-image: var(--gradient-section);
  color: var(--color-paper);

  // на десктопе заливка плоская #132380 - середина градиента секций
  @include from-lg {
    background: color-mix(in srgb, var(--color-brand-mid), var(--color-brand-deep));
  }
}

.inner {
  padding-block: calc(var(--spacing) * 14) calc(var(--spacing) * 13.75);

  @include from-lg {
    padding-block: calc(var(--spacing) * 15) 0;
  }
}

.title {
  font-size: 3.375rem; // мобилка 54/54, токена нет
  font-weight: 500;
  line-height: 1;

  @include from-lg {
    @include text-display;
    line-height: 1.1;
  }
}

.title-mob {
  display: block;
  white-space: pre-wrap;

  @include from-lg {
    display: none;
  }
}

.title-desk {
  display: none;
  white-space: pre-line;

  @include from-lg {
    display: block;
  }
}

.list {
  margin-top: calc(var(--spacing) * 8.75);

  @include from-lg {
    margin-top: calc(var(--spacing) * 13.5);
  }
}

.item {
  padding-block: calc(var(--spacing) * 2.5) calc(var(--spacing) * 5);
  border-bottom: 1px solid var(--color-paper);

  @include from-lg {
    padding-block: 0 calc(var(--spacing) * 15.75);
    border-bottom: 0;

    & + & {
      border-top: 1px solid var(--color-paper);
    }
  }
}

.item-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: calc(var(--spacing) * 4);
}

.item-title {
  font-size: 1.75rem; // мобилка 28/33.6, токена нет
  font-weight: 500;
  line-height: 1.2;
  white-space: pre-line;

  @include from-lg {
    font-size: var(--text-h2);
  }
}

.number {
  color: #6573c3; // цвет номеров из макета, токена нет
  font-size: 1.75rem;
  font-weight: 500;
  line-height: 1.2;

  @include from-lg {
    font-size: var(--text-h2);
  }
}

.text {
  max-width: 20.3125rem;
  margin-top: calc(var(--spacing) * 2.5);
  margin-left: calc(var(--spacing) * 9.25);
  @include text-small;

  @include from-lg {
    max-width: 48.4375rem;
    margin-top: calc(var(--spacing) * 1.5);
    margin-left: 24.1875rem;
    @include text-lead;
    line-height: 1.4;
  }
}
</style>
