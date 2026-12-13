<script setup lang="ts">
// Лента блога по макету Figma "NY 90" (раздел "БЛОГ"): фреймы 13228:6079 / 13228:5887
// и моб. 13229:6463 / 13229:6431. Синий hero и сетка карточек 390x580 (моб. 366x501):
// фото, затемнение снизу, заголовок слева внизу, дата справа.
// Тексты и SEO-мета - content/_data/blog.yml, новости - content/articles (без черновиков).
definePageMeta({ headerTheme: 'overlay' });

interface BlogPage {
  seo: { title: string; description: string }
  hero: { title: string; text: string; image?: { src: string; alt: string }; video?: string; videoMobile?: string }
  listTitle: string
  empty: string
}

const { data: page } = await useAsyncData('blog-page', async () => {
  const doc = await queryCollection('data').where('stem', 'LIKE', '%blog')
    .first();

  return unwrapDataDoc<BlogPage>(doc);
});

const { data: articles } = await useAsyncData('blog-list', () =>
  queryCollection('articles')
    .where('draft', '=', false)
    .order('publishedAt', 'DESC')
    .all());

if (!page.value) {
  throw createError({ statusCode: 404 });
}

useSeoMeta({
  title: page.value.seo.title,
  description: page.value.seo.description,
});

useOgMeta({
  title: page.value.seo.title,
  description: page.value.seo.description,
});

useSchemaOrg([
  defineBreadcrumb({
    itemListElement: [{ name: 'Главная', item: '/' }, { name: 'Новости' }],
  }),
]);

function formatDate(iso: string) {
  return new Date(iso).toLocaleDateString('ru-RU', { day: '2-digit', month: '2-digit', year: '2-digit' });
}
</script>

<template>
  <main v-if="page">
    <SectionPageHero v-bind="page.hero" />

    <section class="feed">
      <div class="container">
        <h2 class="visually-hidden">
          {{ page.listTitle }}
        </h2>

        <ul
          v-if="articles?.length"
          class="list"
        >
          <li
            v-for="(article, index) in articles"
            :key="article.path"
            v-reveal="{ delay: Math.min(index, 2) * 120 }"
          >
            <NuxtLink
              :to="`${article.path}/`"
              class="card"
            >
              <NuxtImg
                v-if="article.cover"
                format="webp"
                :src="article.cover.src"
                :alt="article.cover.alt"
                width="780"
                height="1160"
                fit="cover"
                sizes="100vw md:390px"
                loading="lazy"
                class="cover"
              />

              <span
                aria-hidden="true"
                class="shade"
              />

              <span class="caption">
                <span class="card-title">{{ article.title }}</span>

                <span class="date">{{ formatDate(article.publishedAt) }}</span>
              </span>
            </NuxtLink>
          </li>
        </ul>

        <p
          v-else
          class="empty"
        >
          {{ page.empty }}
        </p>
      </div>
    </section>
  </main>
</template>

<style scoped lang="scss">
.feed {
  padding-block: calc(var(--spacing) * 10) calc(var(--spacing) * 24.5);
  background: var(--color-paper);

  @include from-md {
    padding-block: calc(var(--spacing) * 15) calc(var(--spacing) * 25);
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

.card {
  position: relative;
  display: block;
  aspect-ratio: 366 / 501;
  overflow: hidden;
  background: var(--color-brand-mid);

  @include from-md {
    aspect-ratio: 390 / 580;
  }

  &:hover .cover,
  &:focus-visible .cover {
    transform: scale(1.05);
  }
}

.cover {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s;
}

.shade {
  position: absolute;
  inset: 0;
  background: var(--gradient-hero-bottom);
}

.caption {
  position: absolute;
  inset-inline: 0;
  bottom: 0;
  padding: calc(var(--spacing) * 3.25);
  color: var(--color-paper);

  @include from-md {
    padding: calc(var(--spacing) * 5);
  }
}

// дата стоит в правом нижнем углу, первая строка заголовка может идти над ней
.card-title {
  display: block;
  max-width: 15.5rem;
  font-size: 0.9375rem; // мобилка 15/21.1, токена нет
  font-weight: 500;
  line-height: 1.4;
  text-transform: uppercase;

  @include from-md {
    max-width: 21rem;
    font-size: var(--text-card);
    line-height: 1.3;
  }
}

.date {
  position: absolute;
  right: calc(var(--spacing) * 3.25);
  bottom: calc(var(--spacing) * 3.25);
  font-size: 0.9375rem;
  line-height: 1.4;

  @include from-md {
    right: calc(var(--spacing) * 5);
    bottom: calc(var(--spacing) * 5);
    @include text-caption;
  }
}

.empty {
  color: var(--color-ink-muted);
}
</style>
