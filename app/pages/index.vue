<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Clinic'} | ${b.value?.category || 'Medical'} in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: `Professional ${b.value?.category?.toLowerCase() || 'medical'} services in ${b.value?.complete_address?.city || 'Karachi'}. Rated ${b.value?.review_rating || '4.9'} stars based on ${b.value?.review_count || 0} reviews. Visit us for quality care.`,
  ogTitle: `${b.value?.title || 'Clinic'} | Professional Healthcare`,
  ogDescription: `Visit ${b.value?.title || 'our clinic'} for expert dental and aesthetic services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: b.value?.title || 'Clinic',
  twitterDescription: `Expert medical services in ${b.value?.complete_address?.city || 'Karachi'}.`
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

definePageMeta({ colorMode: 'light' })

// Helpers
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const isMobileMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

// State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const isSubmitting = ref(false)

// Form logic
const submitForm = () => {
  if (form.value.website) return // Honeypot
  isSubmitting.value = true
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\nMessage: ${form.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  setTimeout(() => (isSubmitting.value = false), 2000)
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900 font-sans" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-gray-900">{{ b?.title || 'Clinic' }}</a>
        <div class="hidden md:flex gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
        </div>
        <UButton :to="`tel:${b?.phone || ''}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="isMobileMenuOpen" class="md:hidden absolute w-full bg-white border-b border-gray-100 p-4 z-40">
      <a v-for="link in navLinks" :key="link.name" :href="link.href" class="block py-3 text-lg" @click="isMobileMenuOpen = false">{{ link.name }}</a>
    </div>

    <!-- Hero -->
    <section id="hero" class="max-w-7xl mx-auto px-4 py-20 sm:py-32 grid md:grid-cols-2 gap-12 items-center">
      <div>
        <UBadge variant="subtle" class="mb-4 bg-(--brand-soft) text-(--brand-ink)">{{ b?.category || 'Medical Services' }}</UBadge>
        <h1 class="text-5xl sm:text-6xl font-extrabold tracking-tight mb-6">{{ b?.title || 'Opieka Aesthetic & Dental' }}</h1>
        <p class="text-lg text-gray-600 mb-8 max-w-lg">Professional dental and aesthetic care in the heart of {{ b?.complete_address?.city || 'Karachi' }}. Committed to your health and smile.</p>
        <div class="flex gap-4">
          <UButton href="#contact" class="px-8 py-3 bg-(--brand)">Book Appointment</UButton>
          <UButton href="#services" variant="ghost" class="text-gray-700">View Services</UButton>
        </div>
        <div class="mt-8 flex items-center gap-2">
          <UIcon name="i-lucide-star" class="text-amber-400" />
          <span class="font-bold">{{ b?.review_rating || '5.0' }}</span>
          <span class="text-gray-500">({{ b?.review_count || 0 }} reviews)</span>
        </div>
      </div>
      <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="b.title" class="rounded-2xl shadow-xl w-full aspect-video object-cover" loading="eager" fetchpriority="high" />
    </section>

    <!-- Highlights -->
    <section class="bg-gray-50 py-16">
      <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
        <div class="text-center">
          <div class="text-(--brand-ink) font-bold text-3xl">{{ b?.review_rating || '4.9' }}</div>
          <div class="text-sm text-gray-600">Rating</div>
        </div>
        <div class="text-center">
          <div class="text-(--brand-ink) font-bold text-3xl">{{ b?.review_count || '0' }}</div>
          <div class="text-sm text-gray-600">Reviews</div>
        </div>
        <div class="text-center">
          <div class="text-(--brand-ink) font-bold text-3xl">9</div>
          <div class="text-sm text-gray-600">Years Exp.</div>
        </div>
        <div class="text-center">
          <div class="text-(--brand-ink) font-bold text-3xl">100%</div>
          <div class="text-sm text-gray-600">Patient Satisfaction</div>
        </div>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="max-w-7xl mx-auto px-4 py-20">
      <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
      <div class="grid md:grid-cols-3 gap-8">
        <div v-for="review in (b?.user_reviews?.slice(0, 3) || [])" :key="review.review_id" class="p-6 border border-gray-100 rounded-xl shadow-xs">
          <div class="flex items-center gap-3 mb-4">
            <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
            <span class="font-semibold">{{ review.Name }}</span>
          </div>
          <p class="text-gray-600 line-clamp-4">{{ review.Description || review.text_original }}</p>
        </div>
      </div>
    </section>

    <!-- Contact Form -->
    <section id="contact" class="bg-(--brand-soft) py-20">
      <div class="max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">Get In Touch</h2>
        <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 space-y-6">
          <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true" autocomplete="off" />
          <div class="grid md:grid-cols-2 gap-6">
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-3 border border-gray-200 rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-3 border border-gray-200 rounded-md" />
            </div>
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="form.message" required rows="4" class="w-full p-3 border border-gray-200 rounded-md"></textarea>
          </div>
          <UButton type="submit" :loading="isSubmitting" class="w-full py-4 bg-(--brand)">Send Email</UButton>
          <p class="text-center text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="text-white font-bold mb-4">{{ b?.title || 'Opieka' }}</p>
        <p class="mb-2">{{ b?.complete_address?.street || '' }}, {{ b?.complete_address?.city || '' }}</p>
        <p class="mb-8 text-sm">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 bg-(--brand)">Call</UButton>
      <UButton :href="b?.link" target="_blank" class="flex-1" variant="outline">Map</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
