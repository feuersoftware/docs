<script setup lang="ts">
const { data: latestPosts } = useAsyncData('blog-teaser', () =>
  queryCollection('blog').order('date', 'DESC').limit(3).all()
)
</script>

<template>
  <UPageSection v-if="latestPosts?.length">
    <template #title>Neuigkeiten und Updates</template>
    <template #description>
      Neue Funktionen, Updates und Artikel rund um FeuerSoftware Produkte.
    </template>

    <div class="max-w-3xl mx-auto w-full">
      <!-- Same post layout as the blog index (app/pages/blog/index.vue). -->
      <UBlogPosts orientation="vertical">
        <UBlogPost
          v-for="post in latestPosts"
          :key="post.path"
          variant="naked"
          orientation="horizontal"
          :to="post.path"
          :title="post.title"
          :description="post.description"
          :image="post.image"
          :date="post.date"
          :author="post.author"
          :badge="post.minRead ? { label: `${post.minRead} Min. Lesezeit`, color: 'neutral' } : undefined"
          :ui="{
            root: 'lg:grid lg:grid-cols-[220px_1fr] lg:items-start gap-x-6',
            header: 'relative overflow-hidden rounded-lg w-full h-36 pointer-events-none shadow-lg shrink-0',
            image: 'object-cover w-full h-full'
          }"
        />
      </UBlogPosts>

      <div class="mt-8 flex justify-center">
        <UButton
          to="/blog"
          color="neutral"
          variant="outline"
          trailing-icon="i-lucide-arrow-right"
        >
          Alle Beiträge
        </UButton>
      </div>
    </div>
  </UPageSection>
</template>
