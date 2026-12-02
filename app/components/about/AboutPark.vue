<script setup lang="ts">
// "Собственный производственный парк" - фреймы 12931:2237 (1282x700) и 12945:2248
// (моб. 390x800): карусель круглых фото по кругу. Активное фото в центре (428px,
// моб. 266), остальные 160px (моб. 120) с шагом 13px. Позиция слота не ограничена:
// слот с номером position показывает фото position mod N, поэтому лента бесконечна
// и круги едут без скачков. Клик по кругу открывает полноэкранную галерею UiLightbox.
interface Photo { src: string; alt: string }

const props = defineProps<{
  title: string
  text: string
  prevLabel: string
  nextLabel: string
  openLabel: string
  closeLabel: string
  photos: Photo[]
}>();

// слотов хватает на экран ~2100px; крайние въезжают из-за края
const VISIBLE_RADIUS = 5;

const activePosition = ref(0);

function photoIndexAt(position: number) {
  const count = props.photos.length;

  return ((position % count) + count) % count;
}

const slots = computed(() => {
  const result = [];

  for (let offset = -VISIBLE_RADIUS; offset <= VISIBLE_RADIUS; offset += 1) {
    const position = activePosition.value + offset;
    const photo = props.photos[photoIndexAt(position)];

    if (photo) {
      // дальние слоты повторяют уже показанные фото - для клавиатуры и скринридера они лишние
      const isDuplicate = Math.abs(offset) > props.photos.length / 2;

      result.push({ position, offset, photo, photoIndex: photoIndexAt(position), isDuplicate });
    }
  }

  return result;
});

const activeIndex = computed(() => photoIndexAt(activePosition.value));

const galleryIndex = ref<number>();

// после закрытия галереи карусель доезжает до фото, на котором ее закрыли
watch(galleryIndex, (index, previousIndex) => {
  if (index !== undefined || previousIndex === undefined) {
    return;
  }

  const count = props.photos.length;
  const forward = (previousIndex - activeIndex.value + count) % count;

  activePosition.value += forward > count / 2 ? forward - count : forward;
});
</script>

<template>
  <section
    v-if="photos.length"
    class="park"
  >
    <div class="container head">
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
        {{ text }}
      </p>
    </div>

    <div
      class="stage"
      aria-roledescription="carousel"
      :aria-label="title"
    >
      <button
        v-for="slot in slots"
        :key="slot.position"
        type="button"
        class="slide"
        :class="{ active: slot.offset === 0 }"
        :style="{ '--offset': slot.offset, '--side': Math.sign(slot.offset) }"
        :aria-label="`${openLabel}: ${slot.photo.alt}`"
        :aria-hidden="slot.isDuplicate ? 'true' : undefined"
        :tabindex="slot.isDuplicate ? -1 : undefined"
        @click="galleryIndex = slot.photoIndex"
      >
        <NuxtImg
          format="webp"
          :src="slot.photo.src"
          alt=""
          width="856"
          height="856"
          fit="cover"
          loading="lazy"
          class="photo"
        />
      </button>
    </div>

    <div class="nav">
      <UiArrowButton
        direction="left"
        :label="prevLabel"
        @click="activePosition -= 1"
      />

      <div
        aria-hidden="true"
        class="dots"
      >
        <span
          v-for="(photo, index) in photos"
          :key="photo.src"
          class="dot"
          :class="{ active: index === activeIndex }"
        />
      </div>

      <UiArrowButton
        direction="right"
        :label="nextLabel"
        @click="activePosition += 1"
      />
    </div>

    <UiLightbox
      v-model="galleryIndex"
      :photos="photos"
      :prevLabel="prevLabel"
      :nextLabel="nextLabel"
      :closeLabel="closeLabel"
    />
  </section>
</template>

<style scoped lang="scss">
.park {
  --slide: 7.5rem;
  --slide-active: 16.625rem;
  --slide-gap: 0.8125rem;

  position: relative;
  overflow: hidden;
  min-height: 50rem;
  background: var(--color-paper);

  @include from-lg {
    --slide: 10rem;
    --slide-active: 26.75rem;

    min-height: 43.75rem;
  }
}

.head {
  position: relative;
  z-index: 1;
  padding-top: calc(var(--spacing) * 12.5);
  padding-inline: calc(var(--spacing) * 12.25);

  @include from-lg {
    padding-top: calc(var(--spacing) * 11);
    padding-inline: calc(var(--container-pad-md) + var(--spacing) * 10);
  }
}

.title {
  @include text-card;
  font-weight: 400;
  line-height: 1.1;

  @include from-lg {
    max-width: 18.125rem;
    line-height: 1.2;
  }
}

.text {
  max-width: 18rem;
  margin-top: calc(var(--spacing) * 2.5);
  @include text-small;
  line-height: 1.5;

  @include from-lg {
    max-width: 18.125rem;
    margin-top: calc(var(--spacing) * 4);
    @include text-body-sm;
  }
}

// центр кругов: y400 на мобилке (фрейм 800), y443 на десктопе (фрейм 700)
.stage {
  position: absolute;
  top: 25rem;
  left: 50%;

  @include from-lg {
    top: 27.6875rem;
  }
}

.slide {
  position: absolute;
  top: 0;
  left: 0;
  width: var(--slide);
  height: var(--slide);
  overflow: hidden;
  border-radius: 50%;
  cursor: zoom-in;
  transform: translate(
    calc(-50% + var(--offset) * (var(--slide) + var(--slide-gap)) + var(--side) * (var(--slide-active) - var(--slide)) / 2),
    -50%
  );
  transition: transform 0.6s ease, width 0.6s ease, height 0.6s ease;

  &.active {
    width: var(--slide-active);
    height: var(--slide-active);
  }

  &:focus-visible {
    outline: 3px solid var(--color-accent-mid);
    outline-offset: 3px;
  }

  @media (prefers-reduced-motion: reduce) {
    transition: none;
  }
}

.photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.nav {
  position: absolute;
  z-index: 2; // выше текстового блока: тот идет на всю ширину и перекрыл бы стрелки
  top: 43.0625rem;
  left: 0;
  right: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-inline: calc(var(--spacing) * 3);

  // на десктопе стрелки стоят парой по центру над каруселью
  @include from-lg {
    top: 7.0625rem;
    justify-content: center;
    gap: calc(var(--spacing) * 5);
  }
}

.dots {
  display: flex;
  gap: calc(var(--spacing) * 2);

  @include from-lg {
    display: none;
  }
}

.dot {
  width: calc(var(--spacing) * 2.5);
  height: calc(var(--spacing) * 2.5);
  border-radius: 50%;
  background: var(--color-line);
  transition: background-color 0.3s;

  &.active {
    background: var(--color-ink);
  }
}
</style>
