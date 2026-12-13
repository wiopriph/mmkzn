<script setup lang="ts">
// Лента блога по макету Figma "NY 90" (раздел "БЛОГ"): фреймы 13228:6079 / 13228:5887
// и моб. 13229:6463 / 13229:6431. Hero и сетка карточек BlogCard 390x580 (моб. 366x501).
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
            <BlogCard
              :path="article.path"
              :title="article.title"
              :publishedAt="article.publishedAt"
              :cover="article.cover"
            />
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

.empty {
  color: var(--color-ink-muted);
}
</style>
