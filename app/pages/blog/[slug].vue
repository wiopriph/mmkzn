<script setup lang="ts">
// Страница новости. Макета для нее пока нет: временная верстка в стиле остальных
// страниц - hero с обложкой новости (дата и заголовок внизу кадра), текст в общей
// колонке с x427, блок "Другие новости" из карточек ленты и форма.
definePageMeta({ headerTheme: 'overlay' });

interface ArticleLabels { backLabel: string; moreTitle: string }

const route = useRoute();

// контент хранит пути без слеша на конце, а адреса сайта - со слешем
const articlePath = route.path.replace(/\/$/, '');

// черновики не отдаём даже по прямому URL
const { data: article } = await useAsyncData(`article-${route.params.slug}`, () =>
  queryCollection('articles').path(articlePath)
    .where('draft', '=', false)
    .first());

if (!article.value) {
  throw createError({ statusCode: 404, statusMessage: 'Статья не найдена' });
}

const { data: labels } = await useAsyncData('blog-article-labels', async () => {
  const doc = await queryCollection('data').where('stem', 'LIKE', '%blog')
    .first();

  return unwrapDataDoc<{ article: ArticleLabels }>(doc)?.article ?? null;
});

const { data: others } = await useAsyncData(`article-others-${route.params.slug}`, async () => {
  const all = await queryCollection('articles')
    .where('draft', '=', false)
    .order('publishedAt', 'DESC')
    .all();

  return all.filter(item => item.path !== articlePath).slice(0, 3);
});

useSeoMeta({
  title: article.value.seo.title,
  description: article.value.seo.description || undefined,
});

useOgMeta({
  title: article.value.seo.title,
  description: article.value.seo.description || undefined,
  image: article.value.cover?.src,
  type: 'article',
});

// микроразметка: Article + хлебные крошки
const site = useSiteConfig();

useSchemaOrg([
  defineArticle({
    headline: article.value.title,
    description: article.value.description,
    image: article.value.cover ? site.url + article.value.cover.src : undefined,
    datePublished: article.value.publishedAt,
    dateModified: article.value.updatedAt || undefined,
  }),
  defineBreadcrumb({
    itemListElement: [
      { name: 'Главная', item: '/' },
      { name: 'Новости', item: '/blog/' },
      { name: article.value.title },
    ],
  }),
]);

const SectionVideoBand = resolveComponent('SectionVideoBand');

// без обложки hero остается синей заливкой
const heroProps = computed(() => (article.value?.cover ?
  { image: article.value.cover, sizes: 'xs:200vw sm:200vw md:100vw lg:100vw xl:1440px', isPriority: true } :
  {}));

function formatDate(iso: string) {
  return new Date(iso).toLocaleDateString('ru-RU', { day: 'numeric', month: 'long', year: 'numeric' });
}
</script>

<template>
  <main v-if="article">
    <component
      :is="article.cover ? SectionVideoBand : 'section'"
      v-bind="heroProps"
      class="hero"
    >
      <div class="container inner">
        <p
          v-reveal
          class="date"
        >
          <time :datetime="article.publishedAt">{{ formatDate(article.publishedAt) }}</time>
        </p>

        <h1
          v-reveal="{ delay: 100 }"
          class="title"
        >
          {{ article.title }}
        </h1>
      </div>
    </component>

    <section class="article">
      <div class="container layout">
        <div class="content body">
          <ContentRenderer :value="article" />
        </div>

        <p
          v-if="labels"
          class="back"
        >
          <UiButton
            variant="outline-dark"
            size="lg"
            to="/blog/"
          >
            {{ labels.backLabel }}
          </UiButton>
        </p>
      </div>
    </section>

    <section
      v-if="labels && others?.length"
      class="more"
    >
      <div class="container">
        <h2
          v-reveal
          class="more-title"
        >
          {{ labels.moreTitle }}
        </h2>

        <ul class="list">
          <li
            v-for="(item, index) in others"
            :key="item.path"
            v-reveal="{ delay: Math.min(index, 2) * 120 }"
          >
            <BlogCard
              :path="item.path"
              :title="item.title"
              :publishedAt="item.publishedAt"
              :cover="item.cover"
            />
          </li>
        </ul>
      </div>
    </section>

    <SectionDialog />
  </main>
</template>

<style scoped lang="scss">
// hero ниже, чем на разделах (800/700): до текста новости должно быть близко
.hero {
  --band-min-height: 35rem;

  background: var(--color-brand-mid);
  color: var(--color-paper);
}

.inner {
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  min-height: var(--band-min-height);
  padding-top: calc(var(--spacing) * 32);
  padding-bottom: calc(var(--spacing) * 12);

  @include from-md {
    padding-bottom: calc(var(--spacing) * 10.75);
  }
}

.date {
  margin-bottom: calc(var(--spacing) * 2.5);
  @include text-body;

  @include from-md {
    @include text-lead;
  }
}

.title {
  font-size: 2.5rem; // мобилка 40/48, как заголовки секций
  font-weight: 500;
  line-height: 1.2;
  overflow-wrap: break-word;
  hyphens: auto;

  @include from-md {
    max-width: 58rem;
    @include text-h2;
    line-height: 1.2;
  }
}

.article {
  padding-block: calc(var(--spacing) * 10) calc(var(--spacing) * 15);
  background: var(--color-paper);

  @include from-lg {
    padding-block: calc(var(--spacing) * 15) calc(var(--spacing) * 25);
  }
}

// десктоп: кнопка "Все новости" слева, текст с x427, как колонки остальных страниц
.layout {
  display: flex;
  flex-direction: column;
  gap: calc(var(--spacing) * 10);

  @include from-lg {
    display: grid;
    grid-template-columns: 24.1875rem minmax(0, 45rem);
    align-items: start;
    gap: 0;
  }
}

.body {
  @include text-body-sm;

  @include from-lg {
    grid-column: 2;
    grid-row: 1;
    @include text-body;
    line-height: 1.6;
  }

  :deep(> div > :first-child) {
    margin-top: 0;
  }

  // первый абзац - вводка
  :deep(> div > p:first-child) {
    @include text-body;
    line-height: 1.5;
    font-weight: 500;

    @include from-lg {
      @include text-lead;
      line-height: 1.5;
      font-weight: 500;
    }
  }
}

.back {
  @include from-lg {
    grid-column: 1;
    grid-row: 1;
    position: sticky;
    top: calc(var(--spacing) * 10);
  }
}

.more {
  padding-block: 0 calc(var(--spacing) * 15);
  background: var(--color-paper);

  @include from-lg {
    padding-bottom: calc(var(--spacing) * 25);
  }
}

.more-title {
  margin-bottom: calc(var(--spacing) * 7.5);
  font-size: 2.5rem;
  font-weight: 500;
  line-height: 1.2;

  @include from-lg {
    margin-bottom: calc(var(--spacing) * 15);
    @include text-h2;
    line-height: 1.2;
  }
}

.list {
  display: grid;
  gap: calc(var(--spacing) * 5);

  @include from-md {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: calc(var(--spacing) * 3.75);
  }
}
</style>
