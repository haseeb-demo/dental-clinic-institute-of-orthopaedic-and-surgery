<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import {
  defineWebPage,
  defineWebSite,
  defineLocalBusiness,
  useSchemaOrg,
  useSeoMeta,
  useHead,
  defineOgImage
} from '#imports'

// --- Metadata & Schema ---

const { data: b } = await useFetch('/api/info.json', { default: () => null })

const businessName = computed(() => b.value?.title || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const category = computed(() => b.value?.category || 'Dental Clinic')

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `${businessName.value} provides professional dental care services in ${city.value}. Expert treatments, patient-focused care, and reliable dental solutions.`,
  ogTitle: `${businessName.value} | ${category.value} in ${city.value}`,
  ogDescription: `${businessName.value} provides professional dental care services in ${city.value}. Expert treatments, patient-focused care, and reliable dental solutions.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value} | ${category.value} in ${city.value}`,
  twitterDescription: `${businessName.value} provides professional dental care services in ${city.value}. Expert treatments, patient-focused care, and reliable dental solutions.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineWebPage({ name: 'Homepage' }),
  defineWebSite({ name: businessName.value }),
  defineLocalBusiness({
    name: businessName.value,
    address: b.value?.address || '',
    telephone: b.value?.phone || '',
    geo: { latitude: b.value?.latitude || 0, longitude: b.value?.longitude || 0 }
  })
])

// --- Styles ---

const cssVars = {
  '--brand': '#0ea5e9',
  '--brand-dark': '#0284c7',
  '--brand-soft': '#f0f9ff',
  '--brand-ink': '#0369a1'
}

// --- Navigation ---

const isMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

// --- Utils ---

const safeArray = (val: any) => Array.isArray(val) ? val : []

// --- Form ---

const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function submitForm() {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const body = `Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone || 'N/A'}\n\nMessage:\n${form.value.message}`
  const mailto = `mailto:${b.value?.emails?.[0] || ''}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(body)}`
  window.location.href = mailto
  status.value = 'success'
}

// --- Date Handling ---

const today = ref<number | null>(null)
onMounted(() => {
  today.value = new Date().getDay()
})
</script>

<template>
  <div :style="cssVars" class="min-h-dvh bg-white text-slate-900">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="font-bold text-xl text-(--brand-ink)">{{ businessName }}</div>
        
        <nav class="hidden md:flex gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium hover:text-(--brand-ink)">{{ link.name }}</a>
        </nav>

        <UButton :to="`tel:${b?.phone}`" class="hidden md:flex bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" class="md:hidden border-t p-4 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="text-lg">{{ link.name }}</a>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="py-20 md:py-32 px-4 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-4xl md:text-6xl font-bold mb-6 text-balance">{{ businessName }}</h1>
            <p class="text-lg text-slate-600 mb-8 max-w-lg">Providing professional dental care with a gentle touch. Experienced, skilled, and reliable dental services in the heart of {{ city }}.</p>
            <div class="flex flex-wrap gap-4">
              <UButton to="#contact" class="px-8 py-3 bg-(--brand) hover:bg-(--brand-dark) rounded-full">Book an Appointment</UButton>
              <UButton to="#services" variant="outline" class="px-8 py-3 rounded-full border-(--brand) text-(--brand-ink)">View Services</UButton>
            </div>
            <div class="mt-8 flex items-center gap-2">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" />
              </div>
              <span class="font-semibold">{{ b?.review_rating }} rating ({{ b?.review_count }} reviews)</span>
            </div>
          </div>
          <img v-if="b?.thumbnail" :src="b.thumbnail" alt="" class="rounded-2xl shadow-xl aspect-video object-cover" width="600" height="400" loading="eager" fetchpriority="high" referrerpolicy="no-referrer">
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div v-for="(val, label) in { 'Rating': b?.review_rating, 'Reviews': b?.review_count, 'Category': category, 'Location': city }" :key="label" class="text-center p-4">
            <div class="text-3xl font-bold text-(--brand-ink)">{{ val }}</div>
            <div class="text-slate-500 text-sm">{{ label }}</div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-slate-50">
        <div class="max-w-5xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in safeArray(b?.user_reviews).slice(0, 4)" :key="review.review_id" class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
                <div>
                  <div class="font-semibold">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <p class="text-slate-600 italic line-clamp-4">"{{ review.text_original || review.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="contact" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-8">Contact Us</h2>
            <div class="space-y-6">
              <p class="flex items-start gap-4"><UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" /> {{ b?.address }}</p>
              <p class="flex items-center gap-4"><UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" /> <a :href="`tel:${b?.phone}`">{{ b?.phone }}</a></p>
            </div>
          </div>
          
          <form @submit.prevent="submitForm" class="bg-slate-50 p-8 rounded-2xl border border-slate-100">
            <h3 class="text-xl font-semibold mb-6">Send us a message</h3>
            <input type="text" name="website" tabindex="-1" class="hidden" aria-hidden="true" v-model="form.website" />
            <div class="space-y-4">
              <label class="block">
                <span class="text-sm font-medium">Name</span>
                <input v-model="form.name" required maxlength="100" class="w-full mt-1 p-2 border rounded-md" />
              </label>
              <label class="block">
                <span class="text-sm font-medium">Email</span>
                <input v-model="form.email" type="email" required maxlength="254" class="w-full mt-1 p-2 border rounded-md" />
              </label>
              <label class="block">
                <span class="text-sm font-medium">Message</span>
                <textarea v-model="form.message" required maxlength="2000" rows="4" class="w-full mt-1 p-2 border rounded-md"></textarea>
              </label>
              <button type="submit" class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-3 rounded-md" :disabled="status === 'sending'">
                {{ status === 'sending' ? 'Opening email...' : 'Send Message' }}
              </button>
              <p v-if="status === 'success'" class="text-sm text-(--brand-ink)">This form opens your email app with your message ready to send. If it did not, please contact us directly.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 bg-slate-900 text-slate-400">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="font-bold text-white mb-2">{{ businessName }}</p>
        <p class="text-sm">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center bg-(--brand)">Call</UButton>
      <UButton to="#contact" class="flex-1 justify-center bg-slate-900">Message</UButton>
    </div>
  </div>
</template>

<style>
/* Base typography */
html { font-family: sans-serif; }
</style>
