<script setup lang="ts">
// "Контакты" по макету Figma "NY 90" (раздел "КОНТАКТЫ").
// Тексты страницы и SEO-мета - content/_data/contacts-page.yml,
// телефоны, адрес и мессенджеры - общий contacts.yml.
definePageMeta({ headerTheme: 'overlay' });

interface ContactsPage {
  seo: { title: string; description: string }
  hero: { title: string; text: string; image?: { src: string; alt: string }; video?: string; videoMobile?: string }
  info: { title: string; telegramLabel: string; maxLabel: string }
  map: { title: string; image: { src: string; alt: string }; openLabel: string; frameTitle: string; widget: string }
  dialog: { title: string }
}

const { data: page } = await useAsyncData('contacts-page', async () => {
  const doc = await queryCollection('data').where('stem', 'LIKE', '%contacts-page')
    .first();

  return unwrapDataDoc<ContactsPage>(doc);
});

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
    itemListElement: [{ name: 'Главная', item: '/' }, { name: 'Контакты' }],
  }),
  defineWebPage({ '@type': ['WebPage', 'ContactPage'] }),
]);
</script>

<template>
  <main v-if="page">
    <SectionPageHero v-bind="page.hero" />

    <ContactsInfo v-bind="page.info" />

    <ContactsMap v-bind="page.map" />

    <SectionDialog :title="page.dialog.title" />
  </main>
</template>
