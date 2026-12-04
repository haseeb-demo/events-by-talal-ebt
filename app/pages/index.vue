<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  name: "Events By Talal -EBT",
  category: "Event planner",
  address: "Office No 7B, Malik Arcade, Central Ave, Phase 6 Bahria Town, Islamabad, 44000, Pakistan",
  phone: "+92 316 5122300",
  rating: 4.6,
  reviewCount: 19,
  lat: 33.5593781,
  lng: 73.1356139,
  place_id: "ChIJmYSNM1nt3zgR9mhXZ6tYqr8",
  link: "https://www.google.com/maps/place/Events+By+Talal+-EBT/data=!4m7!3m6!1s0x38dfed59338d8499:0xbfaa58ab675768f6!8m2!3d33.5593781!4d73.1356139!16s%2Fg%2F11gjj2l3lb!19sChIJmYSNM1nt3zgR9mhXZ6tYqr8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  reviews: [
    { name: "Hamd Shah", rating: 5, date: "October 2025", text: "Talal did an amazing job planning my Nikkah setup! Everything was beautifully done, on time, and within budget. He handled everything with honesty and professionalism. If you're planning an event, Talal is definitely the one to go to!" },
    { name: "Sheheryar Tariq", rating: 5, date: "May 2023", text: "Amazing hardworking team to guide you through the process of handling your big events and moments you care about. Tremendous communication and attention to detail. Recently had an event organized by them. Turned out totally amazing. You’ll know you’ve hired a team of professionals when you meet them." },
    { name: "Maida Iqbal", rating: 5, date: "October 2022", text: "Fantastic, very easy to deal with. Great at organising. Managed everything. My Brother wedding turned out exactly how I wanted it. Very energetic team in twin cities. Definitely recommended." }
  ]
}

useSeoMeta({
  title: `${business.name} | ${business.category} in Islamabad`,
  description: `Professional event planning services in Phase 6 Bahria Town, Islamabad. Rated 4.6/5 stars by clients for weddings, Nikkahs, and special events. Contact us at ${business.phone}.`,
  ogTitle: `${business.name} | Event Planning in Islamabad`,
  ogDescription: `Professional event planning services in Phase 6 Bahria Town, Islamabad. Rated 4.6/5 stars by clients for weddings, Nikkahs, and special events.`,
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.name}`,
  twitterDescription: `Professional event planning services in Islamabad.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const nav = [
  { name: 'Home', href: '#home' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

const isMenuOpen = ref(false)
const accent = { '--brand': '#E11D48', '--brand-dark': '#BE123C', '--brand-soft': '#FFF1F2', '--brand-ink': '#9F1239' }
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="accent">
    <a href="#main" class="sr-only">Skip to content</a>

    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <span class="font-bold text-xl tracking-tight">{{ business.name }}</span>
        <div class="hidden md:flex gap-6 items-center">
          <a v-for="item in nav" :key="item.name" :href="item.href" class="text-sm font-medium text-stone-600 hover:text-(--brand-ink)">{{ item.name }}</a>
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="px-4 py-2 bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-semibold rounded-full transition-colors">Call Now</a>
        </div>
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" class="md:hidden border-t border-stone-200 p-4 flex flex-col gap-4">
        <a v-for="item in nav" :key="item.name" :href="item.href" class="text-lg font-medium" @click="isMenuOpen = false">{{ item.name }}</a>
      </div>
    </header>

    <main id="main">
      <section id="home" class="py-20 px-4 scroll-mt-24">
        <div class="max-w-4xl mx-auto text-center">
          <h1 class="text-5xl md:text-7xl font-serif font-bold mb-6 text-balance">{{ business.name }}</h1>
          <p class="text-xl text-stone-600 mb-8 text-pretty">Professional event planning services in Phase 6 Bahria Town, Islamabad, dedicated to creating memorable experiences for your special moments.</p>
          <div class="flex gap-4 justify-center">
            <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="px-8 py-3 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full transition-colors text-lg">Call Now</a>
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="px-8 py-3 bg-stone-100 hover:bg-stone-200 text-stone-900 font-semibold rounded-full transition-colors text-lg">Get Directions</a>
          </div>
          <div class="mt-8 flex justify-center items-center gap-2 text-stone-600">
            <UIcon name="i-lucide-star" class="text-(--brand-ink)" />
            <span class="font-bold text-stone-900">{{ business.rating }}</span>
            <span>· {{ business.reviewCount }} reviews</span>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Expert Event Planning</h2>
            <p class="text-lg text-stone-700 leading-relaxed mb-4">Clients consistently praise the team for their professionalism, attention to detail, and ability to execute events beautifully and within budget.</p>
            <p class="text-lg text-stone-700 leading-relaxed">Whether planning a wedding, Nikkah, or any significant celebration, we handle the logistics so you can enjoy your big moments.</p>
          </div>
          <div class="rounded-2xl overflow-hidden shadow-lg border border-stone-200">
            <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLclzfc5RsSq3fp9d4xXxYSvqk2uWBntbN6hzTabmZ93U98R-ZeKzd3-gnbSyhAvdXjTf1GbH3KqIkfEzLu0XcM97ThclIDJVUzU9uk4MoXyGEokx8WXgfIe2MbvWQwHB14w3L9W=w1200-k-no" alt="Events By Talal Event Setup" width="800" height="500" class="w-full h-auto" loading="lazy" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="review in business.reviews" :key="review.name" class="bg-white border border-stone-200 p-6 rounded-xl shadow-sm">
              <div class="flex items-center gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.rating ? 'text-(--brand-ink)' : 'text-stone-300'" class="size-4" />
              </div>
              <p class="text-stone-700 mb-6 italic whitespace-pre-line line-clamp-6">"{{ review.text }}"</p>
              <div class="font-semibold">{{ review.name }}</div>
              <div class="text-sm text-stone-500">{{ review.date }}</div>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-stone-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-8">Visit Us</h2>
            <div class="flex flex-col gap-6">
              <div class="flex gap-4">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                <p>{{ business.address }}</p>
              </div>
              <div class="flex gap-4">
                <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="hover:underline">{{ business.phone }}</a>
              </div>
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-block mt-4 px-6 py-3 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full transition-colors w-fit">Get Directions on Google Maps</a>
            </div>
          </div>
          <div class="h-80 w-full rounded-xl overflow-hidden border border-stone-700">
            <iframe :src="`https://www.google.com/maps?q=${business.lat},${business.lng}&output=embed`" width="100%" height="100%" loading="lazy" :title="`Map of ${business.name}`" referrerpolicy="no-referrer-when-downgrade" class="border-0"></iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="py-8 border-t border-stone-200 text-center text-stone-500 text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ business.name }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

html {
  scroll-behavior: smooth;
}
</style>
