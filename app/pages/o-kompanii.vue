<script setup lang="ts">
// "О компании" по макету Figma "NY 90" (раздел "О КОМПАНИИ").
// Тексты секций и SEO-мета - content/_data/about.yml.
definePageMeta({ headerTheme: 'overlay' });

interface Photo { src: string; alt: string }

interface About {
  seo: { title: string; description: string; ogImage?: string }
  hero: { title: string; text: string; image: Photo; video?: string; videoMobile?: string }
  intro: { lead: string; paragraphs: string[] }
  scale: { title: string; textBefore: string; address: string; textAfter: string }
  facilities: { title: string; items: { title: string; text: string; image: Photo }[] }
  park: { title: string; text: string; prevLabel: string; nextLabel: string; openLabel: string; closeLabel: string; photos: Photo[] }
  bands: { image: Photo; video?: string; videoMobile?: string }[]
  portfolio: { title: string; subtitle: string; items: { title: string; points: string[] }[] }
  why: { title: string; titleMobile: string; items: { title: string; text: string }[] }
  dialog: { title: string }
}

const { data: about } = await useAsyncData('about', async () => {
  const doc = await queryCollection('data').where('stem', 'LIKE', '%about')
    .first();

  return unwrapDataDoc<About>(doc);
});

if (!about.value) {
  throw createError({ statusCode: 404 });
}

useSeoMeta({
  title: about.value.seo.title,
  description: about.value.seo.description,
});

useOgMeta({
  title: about.value.seo.title,
  description: about.value.seo.description,
  image: about.value.seo.ogImage,
});

useSchemaOrg([
  defineBreadcrumb({
    itemListElement: [{ name: 'Главная', item: '/' }, { name: 'О компании' }],
  }),
  defineWebPage({ '@type': ['WebPage', 'AboutPage'] }),
]);

const [firstBand, secondBand] = about.value.bands;
</script>

<template>
  <main v-if="about">
    <SectionPageHero v-bind="about.hero" />

    <AboutIntro v-bind="about.intro" />

    <AboutScale v-bind="about.scale" />

    <AboutFacilities v-bind="about.facilities" />

    <AboutPark v-bind="about.park" />

    <SectionVideoBand
      v-if="firstBand"
      v-bind="firstBand"
      class="video-band"
    />

    <AboutPortfolio v-bind="about.portfolio" />

    <AboutWhy v-bind="about.why" />

    <SectionVideoBand
      v-if="secondBand"
      v-bind="secondBand"
      class="video-band"
    />

    <SectionDialog :title="about.dialog.title" />
  </main>
</template>

<style scoped lang="scss">
// моб. фреймы видеополос 12936:3594 и 12936:4336 - 800px, десктопные - 700px
.video-band {
  @include below-md {
    --band-min-height: 50rem;
  }
}
</style>
