<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * Technical Requirements & Nuxt 4 Auto-imports
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * 1. DATA FETCHING & NORMALIZATION
 */
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single Source of Truth helper
const b = computed(() => liveData.value)

// Helper functions for safe data access
function clean(val: any): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArr<T>(arr: any): T[] {
  return Array.isArray(arr) ? arr : []
}

// Brand Identity - "Studio Dental" Refined Medical Palette
const brandColors = {
  primary: '#0d9488', // Teal 600
  dark: '#0f766e',    // Teal 700
  soft: '#f0fdfa',    // Teal 50
  ink: '#134e4a'      // Teal 900
}

/**
 * 2. SEO & METADATA
 */
const businessTitle = computed(() => clean(b.value?.title) || 'Studio Dental by Dr Minhaj Ahmed')
const businessCity = computed(() => clean(b.value?.complete_address?.city) || 'Karachi')
const businessCategory = computed(() => clean(b.value?.category) || 'Dental Clinic')

const seoTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`)
const seoDesc = computed(() => {
  const reviews = b.value?.review_rating ? `Rated ${b.value.review_rating}/5 by ${b.value.review_count} patients. ` : ''
  return `${reviews}Professional dental care in ${businessCity.value} specializing in cosmetic dentistry, dental implants, and emergency services at Studio Dental by Dr Minhaj Ahmed.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: clean(b.value?.complete_address?.street),
      addressLocality: clean(b.value?.complete_address?.city),
      postalCode: clean(b.value?.complete_address?.postal_code),
      addressCountry: clean(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: clean(b.value?.phone),
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: safeArr(times)[0]?.split('–')[0] || '13:00',
      closes: safeArr(times)[0]?.split('–')[1] || '21:30'
    })),
    aggregateRating: b.value?.review_rating ? {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

/**
 * 3. STATE & UI LOGIC
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const closeMenu = () => { isMenuOpen.value = false }

// Primary Action: WhatsApp is king for this region
const primaryAction = computed(() => {
  const wa = safeArr<{link: string}>(b.value?.order_online).find(o => o.link?.includes('wa.me'))
  return {
    label: 'Book via WhatsApp',
    link: wa?.link || `https://wa.me/${b.value?.phone?.replace(/\D/g, '')}`,
    icon: 'i-lucide-message-circle'
  }
})

/**
 * 4. FORM HANDLING (Mailto)
 */
const handleContact = () => {
  if (form.value.website) { // Honeypot
    formStatus.value = 'success'
    return
  }
  
  if (!form.value.name || !form.value.email || !form.value.message) return

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const recipient = b.value?.emails?.[0] || 'studio.dental@example.com' // Fallback if missing
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

/**
 * 5. SERVICES & CONTENT MAPPING
 */
const services = computed(() => [
  {
    title: 'Cosmetic Dentistry',
    desc: 'Transform your smile with professional whitening, veneers, and aesthetic restorations tailored to your facial features.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Dental Implants',
    desc: 'Restore function and confidence with high-quality dental implants. A permanent, natural-looking solution for missing teeth.',
    icon: 'i-lucide-anchor'
  },
  {
    title: 'Emergency Services',
    desc: 'Immediate care for toothaches, fractures, and urgent dental issues. We prioritize emergency patients to provide swift relief.',
    icon: 'i-lucide-clock'
  },
  {
    title: 'Orthodontics',
    desc: 'Professional braces and alignment treatments to correct bite issues and create a perfectly straight smile.',
    icon: 'i-lucide-smile'
  }
])

// Filter enabled attributes
const attributes = computed(() => {
  const about = safeArr<any>(b.value?.about)
  const accessibility = about.find(a => a.id === 'accessibility')
  return safeArr<any>(accessibility?.options).filter(o => o.enabled)
})

const reviews = computed(() => {
  return safeArr<any>(b.value?.user_reviews)
    .filter(r => clean(r.text_original || r.Description))
    .slice(0, 6)
})

// Images Logic
const displayImages = computed(() => {
  const imgs = [...new Set(safeArr<string>(b.value?.images))]
  if (imgs.length < 3) {
    // Fallback stock imagery for dental clinic
    return [
      { url: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&q=80&w=800', alt: 'Modern Dental Treatment Room' },
      { url: 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&q=80&w=800', alt: 'Professional Dental Equipment' },
      { url: 'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?auto=format&fit=crop&q=80&w=800', alt: 'Dentist Consultation' }
    ]
  }
  return imgs.map(url => ({ url, alt: businessTitle.value }))
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 selection:bg-teal-100 selection:text-teal-900 font-sans"
    :style="{
      '--brand': brandColors.primary,
      '--brand-dark': brandColors.dark,
      '--brand-soft': brandColors.soft,
      '--brand-ink': brandColors.ink
    }"
  >
    <!-- Accessibility: Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md shadow-lg">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-stethosccope" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-800 line-clamp-1">
            Studio Dental
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
             :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ item }}
          </a>
          <UButton 
            :to="primaryAction.link" 
            target="_blank" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 py-2.5 shadow-sm transition-all active:scale-95"
            :icon="primaryAction.icon"
          >
            {{ primaryAction.label }}
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full px-4 py-8 shadow-xl">
          <div class="flex flex-col gap-6 items-center">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" 
               :href="`#${item.toLowerCase()}`" 
               @click="closeMenu"
               class="text-lg font-semibold text-slate-800">
              {{ item }}
            </a>
            <UButton 
              :to="primaryAction.link" 
              target="_blank" 
              block
              class="bg-(--brand) hover:bg-(--brand-dark) text-white h-12 rounded-xl text-lg font-bold"
              :icon="primaryAction.icon"
            >
              {{ primaryAction.label }}
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-24 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-12 items-center">
          <div class="relative z-10" data-enter>
            <UBadge variant="subtle" class="mb-6 bg-teal-50 text-(--brand-ink) border-teal-100 px-3 py-1 text-sm rounded-full">
              {{ businessCategory }} in {{ businessCity }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 leading-[1.1] text-balance mb-6">
              Modern Clinical Care. <br />
              <span class="text-(--brand)">Tailored for You.</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 text-pretty leading-relaxed">
              Experience professional dentistry at <strong>{{ businessTitle }}</strong>. From advanced cosmetic procedures to dental implants and emergency relief, Dr. Minhaj Ahmed provides top-tier care in a state-of-the-art environment.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                :to="primaryAction.link" 
                target="_blank" 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-2xl shadow-lg shadow-teal-200/50"
                :icon="primaryAction.icon"
              >
                {{ primaryAction.label }}
              </UButton>
              <UButton 
                to="#contact" 
                size="xl" 
                variant="outline" 
                class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 rounded-2xl"
                icon="i-lucide-map-pin"
              >
                Find Our Clinic
              </UButton>
            </div>
            
            <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <p class="text-slate-500 text-sm">
                <span class="font-bold text-slate-900">{{ b.review_rating }}/5</span> based on {{ b.review_count }} patient reviews
              </p>
            </div>
          </div>

          <div class="relative">
            <div class="aspect-[4/5] rounded-[2rem] overflow-hidden shadow-2xl relative">
              <img 
                :src="b?.thumbnail || 'https://images.unsplash.com/photo-1598256989800-fe5f95da9787?auto=format&fit=crop&q=80&w=800'" 
                :alt="businessTitle"
                class="w-full h-full object-cover"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent"></div>
            </div>
            <!-- Decorative accent -->
            <div class="absolute -bottom-6 -left-6 size-48 bg-teal-100 rounded-full blur-3xl opacity-50 -z-10"></div>
            <div class="absolute -top-10 -right-10 size-64 bg-(--brand-soft) rounded-full blur-3xl opacity-60 -z-10"></div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Comprehensive Oral Health Services</h2>
            <p class="text-lg text-slate-600">
              We provide a full spectrum of dental care using modern diagnostic tools and advanced clinical techniques to ensure lasting results.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="bg-white p-8 rounded-3xl border border-slate-100 hover:border-teal-200 transition-all hover:shadow-xl group">
              <div class="size-14 bg-(--brand-soft) text-(--brand) rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed text-pretty">
                {{ service.desc }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <img v-for="(img, idx) in displayImages.slice(0, 2)" :key="idx" 
                     :src="img.url" :alt="img.alt"
                     class="w-full aspect-square object-cover rounded-2xl shadow-md first:mt-8" />
              </div>
            </div>
            
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8">The Studio Experience: Beyond Traditional Dentistry</h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed text-pretty">
                <p>
                  At <strong>Studio Dental by Dr Minhaj Ahmed</strong>, we believe dental visits should be informative, comfortable, and effective. Located in the heart of {{ businessCity }}, our clinic was established to provide an elevated standard of dental care.
                </p>
                <p>
                  Our facility is equipped with top-notch equipment to facilitate precise diagnostics and painless treatments. Whether you're visiting for a routine scaling or a complex orthodontic procedure, our professional staff ensures a friendly and professional environment for every patient.
                </p>
              </div>

              <!-- Accessibility Highlights -->
              <div v-if="attributes.length" class="mt-10 grid sm:grid-cols-2 gap-4">
                <div v-for="attr in attributes" :key="attr.name" class="flex items-center gap-3 text-slate-700 bg-slate-50 p-3 rounded-xl border border-slate-100">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-teal-500 shrink-0" />
                  <span class="text-sm font-medium">{{ attr.name }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="displayImages.length >= 3" class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-center text-3xl font-bold mb-16">Clinical Excellence in Focus</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in displayImages.slice(0, 9)" :key="idx" 
                 class="group relative aspect-video overflow-hidden rounded-3xl bg-slate-200">
              <img 
                :src="img.url" 
                :alt="img.alt"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">What Our Patients Say</h2>
              <p class="text-lg text-slate-600">
                Join thousands of satisfied patients who have achieved their best smiles at Studio Dental. Real feedback from our community.
              </p>
            </div>
            <div v-if="b?.review_rating" class="bg-white p-6 rounded-3xl border border-slate-100 shadow-xl flex items-center gap-6">
              <div class="text-center">
                <div class="text-4xl font-black text-slate-900">{{ b.review_rating }}</div>
                <div class="text-sm font-bold text-slate-400 uppercase tracking-widest">Rating</div>
              </div>
              <div class="w-px h-12 bg-slate-100"></div>
              <div class="text-center">
                <div class="text-4xl font-black text-slate-900">{{ b.review_count }}</div>
                <div class="text-sm font-bold text-slate-400 uppercase tracking-widest">Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-3xl border border-slate-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="lg"
                  class="bg-(--brand-soft) text-(--brand-ink)"
                />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="flex text-amber-400 size-3">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="fill-current" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-600 italic leading-relaxed flex-grow">
                "{{ clean(review.text_original || review.Description) }}"
              </blockquote>
              <div class="mt-6 text-xs font-semibold text-slate-400 uppercase tracking-wider">
                Posted {{ review.When }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10">
          <h2 class="text-3xl md:text-5xl font-bold mb-8 text-balance">Ready for a Healthier Smile?</h2>
          <p class="text-xl text-teal-50 mb-10 max-w-2xl mx-auto text-pretty">
            Contact us today to schedule your consultation or emergency appointment. Our team is ready to provide the professional care you deserve.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-6">
            <UButton 
              :to="primaryAction.link" 
              target="_blank" 
              size="xl" 
              class="bg-white text-(--brand) hover:bg-teal-50 px-10 rounded-2xl text-lg font-bold shadow-xl shadow-black/10"
              :icon="primaryAction.icon"
            >
              {{ primaryAction.label }}
            </UButton>
            <UButton 
              :to="`tel:${b?.phone}`" 
              size="xl" 
              variant="outline" 
              class="border-white/40 text-white hover:bg-white/10 px-10 rounded-2xl text-lg font-bold"
              icon="i-lucide-phone"
            >
              Call Us Directly
            </UButton>
          </div>
        </div>
        <!-- Abstract background pattern -->
        <div class="absolute top-0 right-0 size-96 bg-white/5 rounded-full -translate-y-1/2 translate-x-1/2 blur-3xl"></div>
        <div class="absolute bottom-0 left-0 size-96 bg-black/5 rounded-full translate-y-1/2 -translate-x-1/2 blur-3xl"></div>
      </section>

      <!-- Info & Contact -->
      <section id="contact" class="py-24 scroll-mt-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            
            <!-- Left: Contact Methods & Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Studio</h2>
              
              <div class="space-y-8 mb-12">
                <div class="flex items-start gap-4">
                  <div class="size-12 bg-white rounded-2xl flex items-center justify-center text-(--brand) shadow-sm border border-slate-100 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Our Location</h4>
                    <address class="not-italic text-slate-600 mt-1">
                      {{ b?.address }}
                    </address>
                    <a :href="b?.link" target="_blank" rel="noopener" class="text-sm font-bold text-(--brand) mt-2 inline-flex items-center gap-1">
                      Get Directions <UIcon name="i-lucide-external-link" class="size-3" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 bg-white rounded-2xl flex items-center justify-center text-(--brand) shadow-sm border border-slate-100 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Phone</h4>
                    <a :href="`tel:${b?.phone}`" class="text-slate-600 hover:text-(--brand) transition-colors">
                      {{ b?.phone }}
                    </a>
                  </div>
                </div>

                <div v-if="b?.open_hours" class="flex items-start gap-4">
                  <div class="size-12 bg-white rounded-2xl flex items-center justify-center text-(--brand) shadow-sm border border-slate-100 shrink-0">
                    <UIcon name="i-lucide-calendar" class="size-6" />
                  </div>
                  <div class="w-full">
                    <h4 class="font-bold text-slate-900 mb-3">Opening Hours</h4>
                    <div class="bg-white rounded-2xl border border-slate-100 overflow-hidden shadow-sm">
                      <div v-for="(hours, day) in b.open_hours" :key="day" 
                           class="flex justify-between px-4 py-2 border-b last:border-0 text-sm"
                           :class="todayDay === day ? 'bg-teal-50 font-bold text-(--brand-ink)' : 'text-slate-600'">
                        <span>{{ day }}</span>
                        <span>{{ safeArr(hours)[0] || 'Closed' }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map (Defensive Embed) -->
              <div v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="aspect-video bg-slate-200 rounded-[2rem] overflow-hidden shadow-inner border border-slate-100">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&hl=en&z=15&output=embed`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>

            <!-- Right: Professional Contact Form -->
            <div class="bg-white p-8 md:p-12 rounded-[2.5rem] shadow-2xl border border-slate-100 relative">
              <h3 class="text-2xl font-bold text-slate-900 mb-4">Send an Enquiry</h3>
              <p class="text-slate-600 mb-8">
                Have questions about our services or need to check availability? Send us a message and we'll get back to you shortly.
              </p>

              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" class="sr-only" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700 ml-1">Full Name *</label>
                    <input 
                      id="name" v-model="form.name" required type="text" maxlength="100"
                      class="w-full px-5 py-3.5 bg-slate-50 border-slate-100 border-2 rounded-2xl focus:border-(--brand) focus:bg-white focus:outline-hidden transition-all"
                      placeholder="Jane Doe"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700 ml-1">Email Address *</label>
                    <input 
                      id="email" v-model="form.email" required type="email" maxlength="254"
                      class="w-full px-5 py-3.5 bg-slate-50 border-slate-100 border-2 rounded-2xl focus:border-(--brand) focus:bg-white focus:outline-hidden transition-all"
                      placeholder="jane@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700 ml-1">Phone Number (Optional)</label>
                  <input 
                    id="phone" v-model="form.phone" type="tel" maxlength="30"
                    class="w-full px-5 py-3.5 bg-slate-50 border-slate-100 border-2 rounded-2xl focus:border-(--brand) focus:bg-white focus:outline-hidden transition-all"
                    placeholder="+92 3XX XXXXXXX"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700 ml-1">Message *</label>
                  <textarea 
                    id="message" v-model="form.message" required rows="4" maxlength="2000"
                    class="w-full px-5 py-3.5 bg-slate-50 border-slate-100 border-2 rounded-2xl focus:border-(--brand) focus:bg-white focus:outline-hidden transition-all resize-none"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 rounded-2xl font-bold shadow-lg shadow-teal-200/50"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
                  </UButton>
                </div>

                <p class="text-xs text-center text-slate-400 mt-4 leading-relaxed">
                  This form will open your email application with your message ready to send. 
                  Alternatively, you can reach us directly at {{ b?.emails?.[0] || 'Studio Dental' }}.
                </p>

                <div v-if="formStatus === 'success'" class="mt-4 p-4 bg-teal-50 border border-teal-200 rounded-2xl text-center text-(--brand-ink) font-medium animate-pulse" aria-live="polite">
                  Your email application should have opened. If not, please contact us directly.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6 text-white">
              <UIcon name="i-lucide-stethoscope" class="size-8 text-(--brand)" />
              <span class="text-2xl font-bold tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-lg leading-relaxed max-w-md">
              A premium dental studio in Karachi dedicated to providing expert clinical care in cosmetic dentistry, orthodontics, and restorative treatments. Lead by Dr. Minhaj Ahmed.
            </p>
          </div>
          
          <div>
            <h5 class="text-white font-bold mb-6">Quick Navigation</h5>
            <ul class="space-y-4">
              <li v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item">
                <a :href="`#${item.toLowerCase()}`" class="hover:text-white transition-colors">{{ item }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="text-white font-bold mb-6">Clinic Info</h5>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-slate-500" />
                <span>{{ b?.complete_address?.borough }}, Karachi</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-slate-500" />
                <span>{{ b?.phone }}</span>
              </li>
              <li v-if="b?.review_rating" class="flex items-center gap-3">
                <UIcon name="i-lucide-star" class="size-4 shrink-0 text-amber-400" />
                <span>{{ b.review_rating }} Rating ({{ b.review_count }} Patients)</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener" class="hover:text-white transition-colors">Google Profile</a>
            <a v-if="primaryAction.link" :href="primaryAction.link" target="_blank" rel="noopener" class="hover:text-white transition-colors">WhatsApp Support</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex gap-4 shadow-2xl">
      <UButton 
        :to="`tel:${b?.phone}`" 
        block 
        class="flex-1 h-14 bg-slate-100 text-slate-900 hover:bg-slate-200 font-bold rounded-2xl"
        icon="i-lucide-phone"
      >
        Call
      </UButton>
      <UButton 
        :to="primaryAction.link" 
        target="_blank" 
        block 
        class="flex-1 h-14 bg-(--brand) text-white font-bold rounded-2xl"
        :icon="primaryAction.icon"
      >
        WhatsApp
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom Layout Refinements */
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}

[data-enter] {
  animation: enter 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes enter {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  [data-enter] { animation: none; }
  .transition-all { transition: none !important; }
}

/* Ensure no horizontal overflow at 320px */
html, body {
  overflow-x: hidden;
  max-width: 100%;
}
</style>
