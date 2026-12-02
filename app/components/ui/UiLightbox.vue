<script setup lang="ts">
// Полноэкранная фотогалерея на темном фоне: фото целиком (без обрезки), стрелки,
// счетчик, закрытие. Построена на <dialog>: фокус заперт внутри, Esc закрывает.
// v-model - индекс открытого фото, undefined = галерея закрыта.
// Клавиши-стрелки и свайп листают, клик мимо фото закрывает.
interface Photo { src: string; alt: string }

const props = defineProps<{
  photos: Photo[]
  prevLabel: string
  nextLabel: string
  closeLabel: string
}>();

const activeIndex = defineModel<number | undefined>();

const SWIPE_THRESHOLD = 40;

const dialogEl = ref<HTMLDialogElement>();
const isLoaded = ref(false);

let swipeStartX: number | undefined;

const activePhoto = computed(() =>
  activeIndex.value === undefined ? undefined : props.photos[activeIndex.value]);

function step(delta: number) {
  if (activeIndex.value === undefined) {
    return;
  }

  const count = props.photos.length;

  activeIndex.value = (activeIndex.value + delta + count) % count;
}

function close() {
  activeIndex.value = undefined;
}

function onKeydown(event: KeyboardEvent) {
  if (event.key === 'ArrowLeft') {
    step(-1);
  } else if (event.key === 'ArrowRight') {
    step(1);
  }
}

function onPointerDown(event: PointerEvent) {
  swipeStartX = event.clientX;
}

function onPointerUp(event: PointerEvent) {
  if (swipeStartX === undefined) {
    return;
  }

  const distance = event.clientX - swipeStartX;

  swipeStartX = undefined;

  if (Math.abs(distance) > SWIPE_THRESHOLD) {
    step(distance < 0 ? 1 : -1);
  }
}

function setPageScrollLocked(isLocked: boolean) {
  document.documentElement.style.overflow = isLocked ? 'hidden' : '';
}

watch(activeIndex, (index, previousIndex) => {
  const dialog = dialogEl.value;

  if (!dialog) {
    return;
  }

  if (index !== previousIndex) {
    isLoaded.value = false;
  }

  if (index !== undefined && !dialog.open) {
    dialog.showModal();
    setPageScrollLocked(true);
  } else if (index === undefined && dialog.open) {
    dialog.close();
  }
});

// сюда приходит и закрытие по Esc
function onClose() {
  setPageScrollLocked(false);
  close();
}

onBeforeUnmount(() => setPageScrollLocked(false));
</script>

<template>
  <dialog
    ref="dialogEl"
    class="lightbox"
    @close="onClose"
    @keydown="onKeydown"
  >
    <div
      v-if="activePhoto"
      class="stage"
      @click.self="close"
      @pointerdown="onPointerDown"
      @pointerup="onPointerUp"
    >
      <NuxtImg
        :key="activePhoto.src"
        format="webp"
        :src="activePhoto.src"
        :alt="activePhoto.alt"
        width="2400"
        height="1350"
        sizes="xs:100vw sm:100vw md:100vw lg:100vw xl:100vw"
        draggable="false"
        class="photo"
        :class="{ loaded: isLoaded }"
        @load="isLoaded = true"
      />
    </div>

    <p
      v-if="activeIndex !== undefined"
      class="counter"
      aria-live="polite"
    >
      {{ activeIndex + 1 }} / {{ photos.length }}
    </p>

    <button
      type="button"
      class="close"
      :aria-label="closeLabel"
      @click="close"
    >
      <svg
        viewBox="0 0 24 24"
        fill="none"
        aria-hidden="true"
      >
        <path
          d="M4 4L20 20M20 4L4 20"
          stroke="currentColor"
          stroke-width="1.5"
        />
      </svg>
    </button>

    <UiArrowButton
      direction="left"
      variant="outline-light"
      :label="prevLabel"
      class="nav nav-prev"
      @click="step(-1)"
    />

    <UiArrowButton
      direction="right"
      variant="outline-light"
      :label="nextLabel"
      class="nav nav-next"
      @click="step(1)"
    />
  </dialog>
</template>

<style scoped lang="scss">
.lightbox {
  width: 100vw;
  max-width: none;
  height: 100dvh;
  max-height: none;
  margin: 0;
  padding: 0;
  border: 0;
  background: #0d0e14;
  color: var(--color-paper);
  overflow: hidden;

  &::backdrop {
    background: #0d0e14;
  }
}

// на мобилке стрелки и счетчик стоят под фото, на десктопе - по бокам от него
.stage {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  padding: calc(var(--spacing) * 18) 0 calc(var(--spacing) * 26);
  touch-action: pan-y;

  @include from-lg {
    padding: calc(var(--spacing) * 16) calc(var(--spacing) * 30);
  }
}

.photo {
  max-width: 100%;
  max-height: 100%;
  width: auto;
  height: auto;
  object-fit: contain;
  opacity: 0;
  transition: opacity 0.3s;
  user-select: none;

  &.loaded {
    opacity: 1;
  }
}

.counter {
  position: absolute;
  bottom: calc(var(--spacing) * 10.5);
  left: 50%;
  transform: translateX(-50%);
  @include text-caption;
  font-variant-numeric: tabular-nums;

  @include from-lg {
    top: calc(var(--spacing) * 6);
    bottom: auto;
  }
}

.close {
  position: absolute;
  top: calc(var(--spacing) * 3);
  right: calc(var(--spacing) * 3);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: calc(var(--spacing) * 12);
  height: calc(var(--spacing) * 12);
  border-radius: var(--radius-pill);
  cursor: pointer;
  transition: background-color 0.2s;

  @include from-lg {
    top: calc(var(--spacing) * 5);
    right: calc(var(--spacing) * 7);
  }

  svg {
    width: calc(var(--spacing) * 6);
    height: calc(var(--spacing) * 6);
  }

  &:hover,
  &:focus-visible {
    background: color-mix(in srgb, var(--color-paper) 12%, transparent);
  }
}

.nav {
  position: absolute;
  bottom: calc(var(--spacing) * 5);
  cursor: pointer;

  @include from-lg {
    top: 50%;
    bottom: auto;
    transform: translateY(-50%);
  }
}

.nav-prev {
  left: calc(var(--spacing) * 3);

  @include from-lg {
    left: calc(var(--spacing) * 7);
  }
}

.nav-next {
  right: calc(var(--spacing) * 3);

  @include from-lg {
    right: calc(var(--spacing) * 7);
  }
}
</style>
