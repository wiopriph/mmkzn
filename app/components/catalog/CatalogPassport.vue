<script setup lang="ts">
// "Каждая партия с паспортом" - фреймы 12746:4732 (1280x853) и 12783:5736
// (моб. 390x1100). В макете значения - заглушки "из паспорта": показываем
// реальные строки лабораторной таблицы материала (specs); набор строк у каждого
// материала свой (materials: slug -> начала названий параметров).
// Материалы без таблицы во вкладки не попадают. Кнопки макета "Скачать образец"
// и "Сертификат" появятся вместе с PDF-документами; пока есть ссылка на полную
// таблицу на странице материала. Вкладки: на десктопе строка с разделителями,
// на мобилке сетка ячеек в две колонки (нечетная последняя - на всю ширину).
const props = defineProps<{
  title: string
  text: string
  heading: string
  normLabel: string
  moreLabel: string
  materials: Record<string, string[]>
}>();

const { data: allMaterials } = useAsyncData('materials-list', () =>
  queryCollection('materials').order('order', 'ASC')
    .all());

const passports = computed(() => Object.entries(props.materials).flatMap(([slug, params]) => {
  const material = (allMaterials.value ?? []).find(candidate => candidate.legacyPath === `/${slug}/`);

  if (!material || !material.specs.length) {
    return [];
  }

  const rows = params.flatMap((prefix) => {
    const spec = material.specs.find(candidate => candidate.param.startsWith(prefix));

    return spec ?
      [{ label: spec.param, value: spec.unit ? `${spec.actual} ${spec.unit}` : spec.actual }] :
      [];
  });

  return [{
    slug,
    name: material.shortTitle,
    path: material.legacyPath,
    norm: material.gostRef,
    rows,
  }];
}));

const activeSlug = ref<string>();
const activePassport = computed(() =>
  passports.value.find(passport => passport.slug === activeSlug.value) ?? passports.value[0]);
</script>

<template>
  <section
    v-if="activePassport"
    class="passport"
  >
    <div
      aria-hidden="true"
      class="pattern-holder"
    >
      <img
        src="/design/pattern-dialog.svg"
        alt=""
        class="pattern pattern-desk"
      >

      <img
        src="/design/pattern-passport-mobile.svg"
        alt=""
        class="pattern pattern-mob"
      >
    </div>

    <div class="container grid">
      <div class="intro">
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
        v-reveal="{ delay: 100 }"
        class="panel"
      >
        <div
          role="tablist"
          :aria-label="heading"
          class="tabs"
        >
          <button
            v-for="passport in passports"
            :key="passport.slug"
            type="button"
            role="tab"
            class="tab"
            :class="{ active: passport.slug === activePassport.slug }"
            :aria-selected="passport.slug === activePassport.slug"
            @click="activeSlug = passport.slug"
          >
            {{ passport.name }}
          </button>
        </div>

        <div role="tabpanel">
          <h3 class="heading">
            {{ heading }}
          </h3>

          <p class="material">
            {{ activePassport.name }}
          </p>

          <dl class="rows">
            <div
              v-if="activePassport.norm"
              class="row"
            >
              <dt>
                {{ normLabel }}
              </dt>

              <dd>
                {{ activePassport.norm }}
              </dd>
            </div>

            <div
              v-for="row in activePassport.rows"
              :key="row.label"
              class="row"
            >
              <dt>
                {{ row.label }}
              </dt>

              <dd>
                {{ row.value }}
              </dd>
            </div>
          </dl>

          <UiButton
            variant="outline-light"
            size="lg"
            :to="activePassport.path"
            class="more"
          >
            {{ moreLabel }}
          </UiButton>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped lang="scss">
.passport {
  position: relative;
  overflow: hidden;
  background-image: var(--gradient-section);
  color: var(--color-paper);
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
}

// позиции узоров - от низа секции: высота блока зависит от числа строк таблицы
.pattern-mob {
  left: -72px;
  bottom: -282px;
  width: 528px;

  @include from-lg {
    display: none;
  }
}

.pattern-desk {
  display: none;

  @include from-lg {
    display: block;
    left: -145px;
    bottom: -239px;
    width: 809px;
  }
}

.grid {
  position: relative;
  display: grid;
  padding-block: calc(var(--spacing) * 17.25) calc(var(--spacing) * 39.75);

  @include from-lg {
    grid-template-columns: 1fr 1fr;
    padding-block: calc(var(--spacing) * 13.25) calc(var(--spacing) * 19.5);
  }
}

.title {
  @include text-display-sm;
  line-height: 1;

  @include from-lg {
    white-space: pre-line;
    @include text-h1;
  }
}

.text {
  max-width: 13.5rem;
  margin-top: calc(var(--spacing) * 2.5);
  @include text-body;
  line-height: 1.6;

  @include from-lg {
    max-width: none;
    margin-top: calc(var(--spacing) * 9.5);
    @include text-lead;
  }
}

.panel {
  margin-top: calc(var(--spacing) * 7.5);

  @include from-lg {
    margin-top: 0;
    padding-top: calc(var(--spacing) * 32.5); // вкладки на y183 при заголовке на y53
  }
}

.tabs {
  display: grid;
  grid-template-columns: 1fr 1fr;

  @include from-lg {
    display: flex;
    flex-wrap: wrap;
    row-gap: calc(var(--spacing) * 2);
  }
}

.tab {
  cursor: pointer;
  transition: color 0.2s;

  // ячейки 40px, рамки соседей перекрываются на 1px
  @include below-lg {
    min-height: calc(var(--spacing) * 10);
    padding-inline: calc(var(--spacing) * 2);
    border: 1px solid var(--color-paper);
    font-size: 0.625rem; // 10/11, у активной вкладки 12/13.2
    line-height: 1.1;

    &:nth-child(even) {
      margin-left: -1px;
    }

    &:nth-child(n + 3) {
      margin-top: -1px;
    }

    &:last-child:nth-child(odd) {
      grid-column: 1 / -1;
    }

    &.active {
      border-color: transparent;
      background: var(--gradient-button) border-box;
      font-size: var(--text-small);
    }
  }

  @include from-lg {
    padding-inline: calc(var(--spacing) * 3);
    @include text-body-sm;
    line-height: 1.875; // 30px - высота разделителя макета

    &:first-child {
      padding-left: 0;
    }

    & + & {
      border-left: 1px solid color-mix(in srgb, var(--color-paper) 50%, transparent);
    }

    &:hover,
    &:focus-visible,
    &.active {
      color: var(--color-accent-mid);
    }
  }
}

.heading {
  margin-top: calc(var(--spacing) * 10);
  font-size: var(--text-card);
  font-weight: 500;
  line-height: 1.3;

  @include from-lg {
    margin-top: calc(var(--spacing) * 7.5);
    font-size: 2rem; // 32/41.6, токена нет
  }
}

.material {
  @include text-small;
  line-height: 1.2;

  @include from-lg {
    margin-top: calc(var(--spacing) * 1.25);
    @include text-card;
    font-weight: 400;
  }
}

.rows {
  margin-block: calc(var(--spacing) * 5) 0;
  border-top: 1px solid var(--color-paper);

  @include from-lg {
    margin-top: calc(var(--spacing) * 3.75);
  }
}

.row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: calc(var(--spacing) * 4);
  padding-block: calc(var(--spacing) * 2.5) calc(var(--spacing) * 2.15); // шаг строк 34px
  border-bottom: 1px solid var(--color-paper);
  @include text-small;
  line-height: 1.2;

  @include from-lg {
    padding-block: calc(var(--spacing) * 5);
    font-size: var(--text-body-sm);
    line-height: 1.2;
  }

  dd {
    flex-shrink: 0;
    color: color-mix(in srgb, var(--color-paper) 75%, transparent);
    text-align: right;
  }
}

.more {
  width: 100%;
  margin-top: calc(var(--spacing) * 5);

  @include from-lg {
    width: auto;
    margin-top: calc(var(--spacing) * 6.25);
  }
}
</style>
