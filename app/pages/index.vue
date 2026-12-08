<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
const title = computed(() => b.value?.title || 'Dental Clinic')
const description = computed(() => `Visit ${b.value?.title || 'our dental clinic'} in ${b.value?.complete_address?.city || 'Karachi'} for professional dental care.`)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${title.value} | Dental Clinic in Karachi`,
  meta: [{ name: 'description', content: description.value }]
})

useSeoMeta({
  title: `${title.value} | Dental Clinic`,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Formatting
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const getPhone = () => b.value?.phone || ''

// Navigation state
const isMenuOpen = ref(false)
const toggleMenu = () => (isMenuOpen.value = !isMenuOpen.value)

// Contact form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@azmatdental.pk'}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #075985; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold text-(--brand-ink)">{{ b?.title }}</a>
        <div class="hidden md:flex gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#location" class="text-sm font-medium hover:text-(--brand)">Location</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${getPhone()}`" color="cyan" variant="solid">Call Now</UButton>
      </nav>
    </header>

    <main id="hero" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
      <!-- Hero -->
      <section class="text-center space-y-6">
        <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight">{{ b?.title }}</h1>
        <p class="text-xl text-gray-600 max-w-2xl mx-auto">Professional dental care services in Korangi, Karachi. Dedicated to your smile's health.</p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" size="xl" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark)">Send Enquiry</UButton>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 grid md:grid-cols-2 gap-12 items-center">
        <div class="space-y-4">
          <h2 class="text-3xl font-bold">Comprehensive Dental Care</h2>
          <p class="text-gray-600 leading-relaxed">
            Located in Gulzar Colony, Sector 32 B Korangi, {{ b?.title }} provides quality dental treatments.
            Our team is committed to providing professional care to all our patients.
          </p>
        </div>
        <div class="bg-(--brand-soft) p-8 rounded-2xl border border-cyan-100 space-y-4">
          <h3 class="font-bold text-(--brand-ink)">Clinic Hours</h3>
          <div class="grid grid-cols-2 gap-2 text-sm text-gray-700">
            <template v-for="(hours, day) in b?.open_hours" :key="day">
              <span class="font-medium">{{ day }}:</span>
              <span>{{ hours?.[0] || 'Closed' }}</span>
            </template>
          </div>
        </div>
      </section>

      <!-- Location -->
      <section id="location" class="py-20 border-t border-gray-100">
        <h2 class="text-3xl font-bold mb-12">Visit Our Clinic</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div class="space-y-4">
            <p class="text-lg">{{ b?.complete_address?.street }}</p>
            <p class="text-lg">{{ b?.complete_address?.borough }}, {{ b?.complete_address?.city }}</p>
            <UButton :to="`tel:${getPhone()}`" icon="i-lucide-phone" variant="ghost">{{ getPhone() }}</UButton>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-20 border-t border-gray-100">
        <h2 class="text-3xl font-bold mb-12">Get In Touch</h2>
        <div class="max-w-xl mx-auto bg-gray-50 p-8 rounded-2xl">
          <form @submit.prevent="submitForm" class="space-y-4">
            <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true" />
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required rows="4" class="w-full p-2 border rounded-md"></textarea>
            </div>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" :disabled="status === 'sending'" class="bg-(--brand) hover:bg-(--brand-dark)">Send Message</UButton>
          </form>
          <p v-if="status === 'success'" class="mt-4 text-sm text-(--brand-ink)">Your email app should have opened.</p>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-12 text-center">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>
