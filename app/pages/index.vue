<script setup lang="ts">
/**
 * Sutherland Construction | Professional Contracting Services in Fresno, CA
 * Built for Nuxt 4 with a focus on performance, accessibility, and conversion.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source
const b = computed(() => live.value || {
  title: "Sutherland Construction",
  category: "Contractor",
  address: "2006 S Sierra Vista Ave, Fresno, CA 93702",
  phone: "(559) 720-4008",
  complete_address: {
    street: "2006 S Sierra Vista Ave",
    city: "Fresno",
    postal_code: "93702",
    state: "California",
    country: "US"
  },
  latitude: 36.7231034,
  longitude: -119.7410066,
  about: [
    {
      name: "Accessibility",
      options: [{ name: "Wheelchair accessible parking lot", enabled: true }]
    }
  ],
  thumbnail: "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=wIsMVT7QNg2eHelf1G7LEg&cb_client=search.gws-prod.grass&w=408&h=240&yaw=270.1335&pitch=0&thumbfov=100"
})

// Utilities
const clean = (val: any) => typeof val === 'string' ? val.trim() : ''
const isDefined = (val: any) => val !== null && val !== undefined && val !== ''
const safeArr = (val: any) => Array.isArray(val) ? val : []

// Brand Colors (Safety Orange / Construction Navy)
const brandVars = {
  '--brand': '#f97316',
  '--brand-dark': '#ea580c',
  '--brand-soft': '#fff7ed',
  '--brand-ink': '#7c2d12',
}

// 2. SEO & Meta
const siteTitle = computed(() => {
  const name = b.value?.title || 'Sutherland Construction'
  const city = b.value?.complete_address?.city || 'Fresno'
  return `${name} | Professional ${b.value?.category || 'Contractor'} in ${city}`
})

const siteDesc = computed(() => {
  return `Sutherland Construction provides professional contracting services in ${b.value?.complete_address?.city || 'Fresno'}. Contact us for quality workmanship and reliable project management.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: siteTitle,
  description: siteDesc,
  ogTitle: siteTitle,
  ogDescription: siteDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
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

// 3. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    telephone: b.value?.phone,
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude
    }
  })
])

// 4. Reactive State
const isMenuOpen = ref(false)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

// Time Logic
const today = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})

// Contact Form Logic
const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'sutherlandconstruction559@gmail.com' // Fallback if missing
  const subject = encodeURIComponent(`Inquiry from ${form.name} | Sutherland Construction Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
  }
}

// 5. Sections Data
const services = [
  {
    title: 'General Contracting',
    desc: 'Comprehensive project management for residential and commercial construction. We handle the details so you can focus on the vision.',
    icon: 'i-lucide-hard-hat'
  },
  {
    title: 'Residential Remodeling',
    desc: 'Transforming existing spaces into functional, modern environments. From kitchens to additions, we bring quality craft to every room.',
    icon: 'i-lucide-home'
  },
  {
    title: 'Commercial Improvements',
    desc: 'Professional building solutions for Fresno businesses. We specialize in efficient, high-standard improvements for retail and office spaces.',
    icon: 'i-lucide-building-2'
  },
  {
    title: 'Structural Repairs',
    desc: 'Expert assessment and repair for foundations, framing, and essential structural components ensuring the longevity of your property.',
    icon: 'i-lucide-hammer'
  }
]

const galleryImages = [
  { url: 'https://images.unsplash.com/photo-1541888946425-d81bb19240f5?q=80&w=800&auto=format&fit=crop', alt: 'Professional construction site management' },
  { url: 'https://images.unsplash.com/photo-1503387762-592dea58ef23?q=80&w=800&auto=format&fit=crop', alt: 'Modern architectural building details' },
  { url: 'https://images.unsplash.com/photo-1581094794329-c8112a89af12?q=80&w=800&auto=format&fit=crop', alt: 'Skilled technical construction work' },
  { url: 'https://images.unsplash.com/photo-1504307651254-35680f356dfd?q=80&w=800&auto=format&fit=crop', alt: 'Construction equipment and precision' }
]

const faqs = computed(() => {
  const city = b.value?.complete_address?.city || 'Fresno'
  return [
    { q: `What areas does Sutherland Construction serve?`, a: `We are primarily based in ${city}, California, serving the greater Roosevelt and Fresno County areas.` },
    { q: `How can I request a quote for a project?`, a: `You can reach us by phone at ${b.value?.phone} or fill out our contact form below to start a conversation about your specific needs.` },
    { q: `Is your location accessible?`, a: `Yes, we offer wheelchair accessible parking at our ${b.value?.complete_address?.city} location.` },
    { q: `What types of construction do you specialize in?`, a: `As a licensed contractor, we handle a wide range of services including residential remodeling, commercial improvements, and general contracting.` }
  ]
})
</script>

<template>
  <div :style="brandVars" class="min-h-screen bg-white font-sans text-slate-900 selection:bg-(--brand) selection:text-white">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-slate-100 bg-white/95 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="bg-(--brand) flex size-10 items-center justify-center rounded-lg shadow-sm">
            <UIcon name="i-lucide-hammer" class="size-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b?.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center space-x-8 md:flex">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">Services</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink)">Location</a>
          <a href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-5 py-2.5 text-sm font-semibold text-white shadow-xs transition-colors">
            Get a Quote
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMenu"
          class="flex size-10 items-center justify-center rounded-md text-slate-600 md:hidden"
          :aria-expanded="isMenuOpen"
          aria-label="Toggle Menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-[-10px] opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-[-10px] opacity-0"
      >
        <div v-if="isMenuOpen" class="absolute inset-x-0 border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <div class="flex flex-col space-y-4">
            <a @click="closeMenu" href="#about" class="text-lg font-medium text-slate-900">About</a>
            <a @click="closeMenu" href="#services" class="text-lg font-medium text-slate-900">Services</a>
            <a @click="closeMenu" href="#location" class="text-lg font-medium text-slate-900">Location</a>
            <a @click="closeMenu" href="#contact" class="bg-(--brand) block rounded-lg py-3 text-center font-bold text-white">Get a Quote</a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="relative z-10 text-center lg:text-left">
              <UBadge 
                v-if="b?.category" 
                variant="subtle" 
                class="bg-(--brand-soft) text-(--brand-ink) mb-6 border-none px-3 py-1 text-sm font-semibold uppercase tracking-wider"
              >
                {{ b.category }}
              </UBadge>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
                Reliable Building & <span class="text-(--brand)">Contracting</span> Excellence
              </h1>
              <p class="mx-auto mt-6 max-w-2xl text-pretty text-lg leading-8 text-slate-600 lg:mx-0">
                Sutherland Construction delivers professional, high-standard building solutions across {{ b?.complete_address?.city || 'Fresno' }}. From residential remodels to commercial upgrades, we build with integrity.
              </p>
              <div class="mt-10 flex flex-col items-center justify-center gap-4 sm:flex-row lg:justify-start">
                <a href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) flex w-full items-center justify-center rounded-xl px-8 py-4 text-lg font-bold text-white shadow-lg transition-all sm:w-auto">
                  Start Your Project
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="border-slate-200 hover:bg-slate-50 flex w-full items-center justify-center gap-2 rounded-xl border-2 bg-white px-8 py-4 text-lg font-bold text-slate-900 transition-all sm:w-auto">
                  <UIcon name="i-lucide-phone" class="size-5" />
                  {{ b.phone }}
                </a>
              </div>
              
              <!-- Quick Stats -->
              <div class="mt-12 flex flex-wrap justify-center gap-8 lg:justify-start">
                <div class="flex items-center gap-3">
                  <div class="bg-slate-100 flex size-10 items-center justify-center rounded-full">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-slate-600" />
                  </div>
                  <span class="text-sm font-semibold text-slate-600">{{ b?.complete_address?.city }}, {{ b?.complete_address?.state }}</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="bg-slate-100 flex size-10 items-center justify-center rounded-full">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-slate-600" />
                  </div>
                  <span class="text-sm font-semibold text-slate-600">Licensed Professional</span>
                </div>
              </div>
            </div>

            <!-- Hero Image Visual -->
            <div class="relative lg:ml-10">
              <div class="bg-(--brand) absolute -top-4 -right-4 size-full rounded-2xl opacity-10"></div>
              <div class="relative aspect-square overflow-hidden rounded-2xl shadow-2xl lg:aspect-4/5">
                <img 
                  src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?q=80&w=1200&auto=format&fit=crop" 
                  alt="Professional Construction Site"
                  class="size-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 to-transparent"></div>
              </div>
              <!-- Floating info card -->
              <div class="absolute -bottom-6 -left-6 hidden w-64 rounded-xl bg-white p-6 shadow-xl lg:block">
                <div class="flex items-center gap-4">
                  <div class="bg-green-100 flex size-10 shrink-0 items-center justify-center rounded-full">
                    <UIcon name="i-lucide-truck" class="size-5 text-green-600" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-500 uppercase">Local Service</p>
                    <p class="text-sm font-bold text-slate-900">Fresno County Ready</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="bg-slate-50 py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase">What We Offer</h2>
            <p class="mt-2 text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">Expert Contracting Services</p>
            <p class="mt-4 text-lg text-slate-600">Providing the Central Valley with durable construction and meticulous attention to detail across every project phase.</p>
          </div>

          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="group hover:ring-(--brand) rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-md hover:ring-2"
            >
              <div class="bg-slate-50 group-hover:bg-(--brand-soft) mb-6 flex size-12 items-center justify-center rounded-xl transition-colors">
                <UIcon :name="service.icon" class="text-slate-600 group-hover:text-(--brand-ink) size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="mt-3 text-sm leading-relaxed text-slate-600">
                {{ service.desc }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-16 lg:grid-cols-2">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <img 
                  v-for="(img, idx) in galleryImages" 
                  :key="idx"
                  :src="img.url" 
                  :alt="img.alt"
                  class="aspect-square rounded-xl object-cover shadow-sm transition-transform hover:scale-105"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">Committed to Fresno's Community Development</h2>
              <p class="mt-6 text-lg leading-relaxed text-slate-600">
                Sutherland Construction is a locally owned contracting business serving {{ b?.complete_address?.city || 'Fresno' }}. We understand that construction is more than just material and labor—it's about building spaces where people live, work, and thrive.
              </p>
              <p class="mt-4 text-lg leading-relaxed text-slate-600">
                Our team focuses on clear communication, technical proficiency, and meeting specific client requirements with precision. Whether it's a minor renovation or a major structural improvement, we treat every project with professional dedication.
              </p>
              
              <ul class="mt-8 space-y-4">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand) mt-1 size-5 shrink-0" />
                  <span class="font-medium text-slate-700">Wheelchair accessible facilities and parking</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand) mt-1 size-5 shrink-0" />
                  <span class="font-medium text-slate-700">Locally licensed and insured for your peace of mind</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand) mt-1 size-5 shrink-0" />
                  <span class="font-medium text-slate-700">Dedicated Roosevelt-area specialist</span>
                </li>
              </ul>

              <div class="mt-10">
                <a href="#contact" class="text-(--brand) flex items-center gap-2 font-bold hover:underline">
                  Learn more about our process
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="bg-slate-900 py-16">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-8 md:flex-row">
            <div class="text-center md:text-left">
              <h2 class="text-3xl font-bold text-white">Ready to start your next build?</h2>
              <p class="mt-2 text-lg text-slate-400">Get a professional consultation and quote for your property.</p>
            </div>
            <div class="flex shrink-0 flex-col gap-4 sm:flex-row">
              <a href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) rounded-xl px-8 py-4 font-bold text-white transition-all shadow-lg">
                Request a Free Quote
              </a>
              <a v-if="b?.phone" :href="`tel:${b.phone}`" class="bg-white/10 hover:bg-white/20 rounded-xl px-8 py-4 font-bold text-white backdrop-blur-sm transition-all border border-white/20">
                Call: {{ b.phone }}
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="bg-slate-50 py-24 scroll-mt-24">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 text-center">
            <h2 class="text-3xl font-extrabold text-slate-900">Frequently Asked Questions</h2>
            <p class="mt-4 text-lg text-slate-600">Find quick answers about our services and process.</p>
          </div>
          
          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqs" 
              :key="idx"
              class="group rounded-xl border border-slate-200 bg-white p-6 shadow-sm [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex cursor-pointer items-center justify-between gap-4">
                <h3 class="text-lg font-bold text-slate-900">{{ faq.q }}</h3>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 leading-relaxed text-slate-600">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            
            <!-- Contact Info & Map -->
            <div>
              <h2 class="text-3xl font-extrabold text-slate-900">Find Us in Fresno</h2>
              <p class="mt-4 text-lg text-slate-600">Located conveniently in the Roosevelt area, we serve projects across the Central Valley.</p>
              
              <div class="mt-8 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="bg-(--brand-soft) flex size-12 shrink-0 items-center justify-center rounded-xl">
                    <UIcon name="i-lucide-map-pin" class="text-(--brand-ink) size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Office Address</h3>
                    <p class="text-slate-600">{{ b?.address || '2006 S Sierra Vista Ave, Fresno, CA 93702' }}</p>
                    <a 
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" 
                      target="_blank" 
                      rel="noopener noreferrer"
                      class="text-(--brand) mt-2 inline-block text-sm font-bold hover:underline"
                    >
                      Get Directions
                    </a>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="bg-(--brand-soft) flex size-12 shrink-0 items-center justify-center rounded-xl">
                    <UIcon name="i-lucide-phone" class="text-(--brand-ink) size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Phone Support</h3>
                    <p class="text-slate-600">General inquiries and scheduling</p>
                    <a :href="`tel:${b.phone}`" class="text-(--brand) mt-1 block text-lg font-bold">
                      {{ b.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div v-if="b?.latitude && b?.longitude" class="mt-10 overflow-hidden rounded-2xl border border-slate-200 shadow-sm">
                <iframe
                  width="100%"
                  height="300"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACEME_WITH_NO_KEY_IF_POSSIBLE_BUT_LAT_LNG_FALLBACK_LINK_WORKS_INSTEAD&q=${b.latitude},${b.longitude}`"
                  v-if="false"
                ></iframe>
                <!-- Fallback Static Map Concept or Link -->
                <div class="bg-slate-100 flex h-[300px] flex-col items-center justify-center p-8 text-center">
                  <UIcon name="i-lucide-map" class="mb-4 size-12 text-slate-300" />
                  <p class="text-slate-600">View our location on Google Maps</p>
                  <a 
                    :href="b?.link" 
                    target="_blank" 
                    class="bg-(--brand) mt-4 rounded-lg px-6 py-2 text-sm font-bold text-white shadow-sm"
                  >
                    Open in Maps
                  </a>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div id="contact" class="scroll-mt-24">
              <div class="rounded-3xl border border-slate-100 bg-white p-8 shadow-2xl lg:p-12">
                <h2 class="text-2xl font-bold text-slate-900">Send an Inquiry</h2>
                <p class="mt-2 text-slate-600">Tell us about your project and we'll get back to you shortly.</p>
                
                <form @submit.prevent="handleContact" class="mt-8 space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid gap-6 sm:grid-cols-2">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        type="text" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden transition-all focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden transition-all focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="(555) 000-0000"
                      class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden transition-all focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Project Details *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Tell us about your project needs, timeline, and location..."
                      class="w-full rounded-xl border border-slate-200 px-4 py-3 outline-hidden transition-all focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft)"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'success'" class="bg-green-50 border-green-100 rounded-xl border p-4 text-center" aria-live="polite">
                    <p class="font-bold text-green-800">Your email application should have opened.</p>
                    <p class="mt-1 text-sm text-green-700">If it did not, contact us directly at {{ b?.emails?.[0] || 'sutherlandconstruction559@gmail.com' }}</p>
                  </div>

                  <div v-if="formStatus === 'error'" class="bg-red-50 border-red-100 rounded-xl border p-4 text-center" aria-live="polite">
                    <p class="font-bold text-red-800">Something went wrong.</p>
                    <p class="mt-1 text-sm text-red-700">Please try calling us directly instead.</p>
                  </div>

                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) flex w-full items-center justify-center gap-2 rounded-xl py-4 font-bold text-white shadow-lg transition-all disabled:opacity-50"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    <span>Open Email Application</span>
                  </button>
                  <p class="text-center text-xs text-slate-500">This form opens your email app with your message ready to send.</p>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 pt-16 pb-8 text-white">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 pb-12 lg:grid-cols-4">
          <div class="col-span-1 lg:col-span-2">
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-hammer" class="text-(--brand) size-8" />
              <span class="text-2xl font-bold tracking-tight">{{ b?.title }}</span>
            </div>
            <p class="mt-4 max-w-md text-slate-400">
              Professional contracting and building solutions in Fresno, CA. Dedicated to high-standard construction and community integrity.
            </p>
          </div>
          
          <div>
            <h3 class="text-sm font-bold tracking-widest text-white uppercase">Navigation</h3>
            <ul class="mt-4 space-y-2 text-slate-400">
              <li><a href="#about" class="hover:text-white">Our Story</a></li>
              <li><a href="#services" class="hover:text-white">Services</a></li>
              <li><a href="#location" class="hover:text-white">Find Us</a></li>
              <li><a href="#contact" class="hover:text-white">Get a Quote</a></li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-bold tracking-widest text-white uppercase">Contact</h3>
            <ul class="mt-4 space-y-3 text-slate-400">
              <li v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                <span>{{ b.phone }}</span>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="mt-1 size-4" />
                <span class="text-sm">{{ b?.address }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="border-t border-white/10 pt-8 text-center text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed inset-x-0 bottom-0 z-40 bg-white/90 p-4 backdrop-blur-md shadow-2xl md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-4">
        <a v-if="b?.phone" :href="`tel:${b.phone}`" class="bg-(--brand) flex flex-1 items-center justify-center gap-2 rounded-xl py-4 font-bold text-white shadow-lg">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </a>
        <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" target="_blank" class="border-slate-200 flex flex-1 items-center justify-center gap-2 rounded-xl border bg-white py-4 font-bold text-slate-900">
          <UIcon name="i-lucide-map" class="size-5" />
          Directions
        </a>
      </div>
    </div>

  </div>
</template>

<style>
/* Nuxt UI Overrides */
.u-badge {
  @apply rounded-full;
}

/* Base Variable Overrides */
:root {
  --brand: #f97316;
  --brand-dark: #ea580c;
  --brand-soft: #fff7ed;
  --brand-ink: #7c2d12;
}

.text-brand { color: var(--brand); }
.bg-brand { background-color: var(--brand); }
.hover\:bg-brand-dark:hover { background-color: var(--brand-dark); }
.bg-brand-soft { background-color: var(--brand-soft); }
.text-brand-ink { color: var(--brand-ink); }
</style>

<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})
</script>
