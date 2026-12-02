<script setup lang="ts">
// Четыре объекта хаба - фреймы 12928:1987 (1282x960) и 12936:3506 (моб. 390x960).
// Каскад карточек со своей геометрией (не SectionCascade: нет заголовка и ноты):
// десктоп, x от края контента: 1 - 0..601, 2 - 40..601, 3 - 600..1162, 4 - 387..988;
// мобилка: 1 - 0..281, 2 и 3 - 12..354, 4 - 37..329. Рамки пересекаются на 1px.
interface Facility {
  title: string
  text: string
  image: { src: string; alt: string }
}

defineProps<{
  title: string
  items: Facility[]
}>();
</script>

<template>
  <section class="facilities">
    <div class="container">
      <h2 class="visually-hidden">
        {{ title }}
      </h2>

      <ol class="grid">
        <li
          v-for="(item, index) in items"
          :key="item.title"
          v-reveal="{ delay: index * 120 }"
          class="card"
          :class="`card-${index + 1}`"
        >
          <div class="head">
            <span
              class="number"
              aria-hidden="true"
            >{{ index + 1 }}</span>

            <h3 class="card-title">
              {{ item.title }}
            </h3>

            <NuxtImg
              format="webp"
              :src="item.image.src"
              :alt="item.image.alt"
              width="240"
              height="240"
              fit="cover"
              loading="lazy"
              class="photo"
            />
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
.facilities {
  background: var(--color-paper);
}

.grid {
  display: grid;
  grid-template-columns: 12fr 25fr 244fr 48fr 25fr 12fr;
  grid-auto-rows: minmax(12.5rem, auto);
  padding-block: calc(var(--spacing) * 15) calc(var(--spacing) * 25.75);

  @include from-lg {
    grid-template-columns: 40fr 347fr 214fr 387fr 174fr 40fr;
    grid-template-rows: minmax(16.25rem, auto) minmax(20.125rem, auto) minmax(16.3125rem, auto);
    padding-block: calc(var(--spacing) * 15) calc(var(--spacing) * 14.75);
  }
}

.card {
  position: relative;
  display: flex;
  flex-direction: column;
  padding: calc(var(--spacing) * 2.5 - 1px);
  border: 1px solid var(--color-ink-muted);

  @include from-lg {
    padding: calc(var(--spacing) * 5 - 1px);
  }

  & + & {
    margin-top: -1px;
  }
}

.card-1 {
  grid-column: 1 / 4;
}

.card-2,
.card-3 {
  grid-column: 2 / 6;
}

.card-4 {
  grid-column: 3 / 5;
}

@include from-lg {
  .card-1 {
    grid-column: 1 / 4;
    grid-row: 1;
    padding-bottom: calc(var(--spacing) * 12 - 1px); // текст первой карточки в макете выше остальных
  }

  .card-2 {
    grid-column: 2 / 4;
    grid-row: 2;
  }

  .card-3 {
    grid-column: 4 / 6;
    grid-row: 2;
    margin-left: -1px;
  }

  .card-4 {
    grid-column: 3 / 5;
    grid-row: 3;
  }
}

.head {
  display: flex;
  align-items: flex-start;
  gap: calc(var(--spacing) * 1.25);
  padding-right: calc(var(--spacing) * 16.25);

  @include from-lg {
    gap: calc(var(--spacing) * 2.5);
    padding-right: calc(var(--spacing) * 32.5);
  }
}

.number {
  font-size: 2.625rem;
  font-weight: 500;
  line-height: 1;

  @include from-lg {
    font-size: 4rem;
  }
}

.card-title {
  flex: 1;
  @include text-card;
  font-weight: 400;
  line-height: 1.1;
  white-space: pre-line;

  // двухстрочное название стоит по центру цифры 64px
  @include from-lg {
    display: flex;
    align-items: center;
    max-width: 18rem;
    min-height: 4rem;
    line-height: 1.2;
    text-wrap: balance;
  }
}

// фото вне потока: текст первой карточки начинается выше его нижнего края
.photo {
  position: absolute;
  top: calc(var(--spacing) * 2.5 - 1px);
  right: calc(var(--spacing) * 2.5 - 1px);
  width: calc(var(--spacing) * 15);
  height: calc(var(--spacing) * 15);
  border-radius: 50%;
  object-fit: cover;

  @include from-lg {
    top: calc(var(--spacing) * 5 - 1px);
    right: calc(var(--spacing) * 5 - 1px);
    width: calc(var(--spacing) * 30);
    height: calc(var(--spacing) * 30);
  }
}

.text {
  max-width: 19.5rem;
  margin-top: auto;
  padding-top: calc(var(--spacing) * 2);
  @include text-small;
  line-height: 1.3;

  @include from-lg {
    max-width: 27.5rem;
    @include text-body-sm;
  }

  .card-1 & {
    line-height: 1.5;

    @include from-lg {
      max-width: 34.5rem;
      line-height: 1.6;
    }
  }

  @include from-lg {
    .card-2 & {
      max-width: 26.5rem;
    }

    .card-4 & {
      max-width: 31rem;
    }
  }
}
</style>
