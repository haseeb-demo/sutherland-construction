<script setup lang="ts">
/**
 * Sutherland Construction - Professional Contractor Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || null)

// Helper functions for safe data access
const cleanString = (val: unknown) => (typeof val === 'string' ? val.trim() : '')
const safeArray = (val: unknown) => (Array.isArray(val) ? val : [])
const isFiniteNum = (val: unknown): val is number => typeof val === 'number' && Number.isFinite(val)

// Business Facts
const businessName = computed(() => b.value?.title || 'Sutherland Construction')
const category = computed(() => b.value?.category || b.value?.categories?.[0] || 'Contractor')
const phone = computed(() => cleanString(b.value?.phone))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const state = computed(() => cleanString(b.value?.complete_address?.state) || 'CA')
const fullAddress = computed(() => cleanString(b.value?.address))
const lat = computed(() => b.value?.latitude)
const lng = computed(() => b.value?.longtitude ?? b.value?.longitude)

// 2. SEO & Metadata
const seoTitle = `${businessName.value} | Professional ${category.value} in ${city.value}, ${state.value}`
const seoDesc = `Sutherland Construction is a professional ${category.value} serving ${city.value} and surrounding areas. Contact us for quality craftsmanship and reliable building services.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: city.value,
      addressRegion: state.value,
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: 'US'
    },
    geo: isFiniteNum(lat.value) && isFiniteNum(lng.value) ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    telephone: phone.value,
    image: b.value?.thumbnail || undefined
  })
])

// 3. State Management
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// 4. Contact Form Logic
const handleContact = () => {
  if (form.website) {
    // Honeypot triggered
    contactStatus.value = 'success'
    return
  }

  contactStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@sutherlandconstruction.com' // Fallback for UX
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // Open email client
  window.location.href = mailtoUrl
  
  contactStatus.value = 'success'
}

// 5. Navigation Links
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

const closeMenu = () => { isMenuOpen.value = false }

// Design Tokens (Brand Color: Professional Safety Orange)
const brandStyles = {
  '--brand': '#f97316',
  '--brand-dark': '#ea580c',
  '--brand-soft': '#fff7ed',
  '--brand-ink': '#7c2d12',
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-orange-100 selection:text-orange-900" :style="brandStyles">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-md rounded-md outline-hidden ring-2 ring-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="container mx-auto px-4 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0 shadow-sm">
            <UIcon name="i-lucide-hard-hat" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 line-clamp-1">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-dark) transition-colors">
            {{ link.label }}
          </a>
          <UButton :to="'tel:' + phone" v-if="phone" color="primary" variant="solid" class="rounded-full px-6 bg-(--brand) hover:bg-(--brand-dark)">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 right-0 bg-white border-b border-slate-100 shadow-xl md:hidden">
          <div class="container mx-auto px-4 py-6 flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu" class="text-lg font-medium text-slate-900 p-2 hover:bg-slate-50 rounded-lg">
              {{ link.label }}
            </a>
            <div class="pt-4 border-t border-slate-100">
              <UButton :to="'tel:' + phone" v-if="phone" block size="lg" color="primary" class="bg-(--brand) hover:bg-(--brand-dark)">
                Contact Us
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative min-h-[80vh] flex items-center overflow-hidden bg-slate-900">
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80&w=1200" 
            alt="Construction site representing quality craftsmanship"
            class="w-full h-full object-cover opacity-40"
            fetchpriority="high"
            decoding="async"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-950 via-slate-900/60 to-transparent"></div>
        </div>

        <div class="container mx-auto px-4 relative z-10 py-20">
          <div class="max-w-3xl">
            <UBadge variant="subtle" class="mb-6 bg-white/10 text-orange-400 border-white/20 px-3 py-1 text-sm uppercase tracking-wider font-semibold">
              Professional {{ category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-bold text-white mb-6 leading-[1.1] text-balance">
              {{ businessName }}
            </h1>
            <p class="text-lg md:text-xl text-slate-300 mb-10 leading-relaxed text-pretty max-w-2xl">
              Building the future of {{ city }} with integrity, precision, and a commitment to excellence. Your trusted local partner for quality construction services.
            </p>
            <div class="flex flex-wrap gap-4">
              <UButton v-if="phone" :to="'tel:' + phone" size="xl" class="rounded-lg px-8 bg-(--brand) hover:bg-(--brand-dark) text-white shadow-lg shadow-orange-500/20">
                Get a Free Quote
              </UButton>
              <UButton href="#services" variant="outline" size="xl" class="rounded-lg px-8 border-white/30 text-white hover:bg-white/10 transition-all">
                Our Services
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <div class="bg-white border-b border-slate-100 py-8 relative z-20 -mt-10 mx-4 md:mx-auto max-w-5xl rounded-xl shadow-xl">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 px-8">
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) shrink-0">
              <UIcon name="i-lucide-map-pin" class="size-6" />
            </div>
            <div>
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Location</p>
              <p class="font-semibold text-slate-900">{{ city }}, {{ state }}</p>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) shrink-0">
              <UIcon name="i-lucide-phone" class="size-6" />
            </div>
            <div>
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Contact</p>
              <p class="font-semibold text-slate-900">{{ phone || 'Enquire Today' }}</p>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) shrink-0">
              <UIcon name="i-lucide-shield-check" class="size-6" />
            </div>
            <div>
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Expertise</p>
              <p class="font-semibold text-slate-900">{{ category }} Services</p>
            </div>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Sutherland Construction premises in Fresno"
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center">
                  <UIcon name="i-lucide-building-2" class="size-20 text-slate-200" />
                </div>
              </div>
              <div class="absolute -bottom-6 -right-6 bg-white p-8 rounded-xl shadow-xl hidden md:block max-w-xs border border-slate-100">
                <p class="text-(--brand-ink) font-bold text-3xl mb-1 italic">Quality First</p>
                <p class="text-slate-600 text-sm">We take pride in every project, ensuring excellence from foundation to finish.</p>
              </div>
            </div>
            <div>
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">About Sutherland Construction</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6 leading-tight">
                Trusted Building & Construction Services in {{ city }}
              </h3>
              <div class="prose prose-slate prose-lg max-w-none text-slate-600 mb-8">
                <p>
                  Sutherland Construction is a locally owned and operated {{ category.toLowerCase() }} business based in {{ city }}, {{ state }}. We specialize in providing professional construction solutions tailored to meet the unique needs of our residential and commercial clients.
                </p>
                <p>
                  With a focus on quality, safety, and customer satisfaction, we bring expertise and dedication to every site. Whether you're planning a new build or a renovation, our team is committed to delivering results that stand the test of time.
                </p>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-10">
                <div v-for="opt in b?.about?.[0]?.options?.filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-500 shrink-0" />
                  <span class="text-sm font-medium">{{ opt.name }}</span>
                </div>
              </div>
              <UButton href="#contact" variant="ghost" class="text-(--brand-ink) font-bold group">
                Learn more about our process
                <template #trailing>
                  <UIcon name="i-lucide-arrow-right" class="group-hover:translate-x-1 transition-transform" />
                </template>
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Our Services</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Expert Contracting Solutions</h3>
            <p class="text-slate-600 text-lg">As a premier {{ category.toLowerCase() }} in {{ city }}, we offer a comprehensive suite of construction services to bring your vision to life.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="(service, idx) in [
              { title: 'General Contracting', desc: 'End-to-end management of construction projects with a focus on quality and budget.', icon: 'i-lucide-wrench' },
              { title: 'Renovations & Remodels', desc: 'Transforming existing spaces into modern, functional environments.', icon: 'i-lucide-hammer' },
              { title: 'Commercial Construction', desc: 'Robust building solutions for businesses and professional spaces.', icon: 'i-lucide-briefcase' },
            ]" :key="idx" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-all group">
              <div class="size-14 rounded-xl bg-orange-50 flex items-center justify-center text-(--brand) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h4>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 border-t border-slate-100">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div>
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Why Choose Us</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8">Building Trust Through Quality Work</h3>
              
              <div class="space-y-8">
                <div v-for="(item, idx) in [
                  { title: 'Local Expertise', desc: 'Deeply rooted in Fresno, we understand the local building codes and environment.', icon: 'i-lucide-map' },
                  { title: 'Integrity First', desc: 'Honest communication and transparent pricing on every single project.', icon: 'i-lucide-handshake' },
                  { title: 'Reliable Scheduling', desc: 'We respect your time and strive to meet all project milestones as planned.', icon: 'i-lucide-calendar-check' }
                ]" :key="idx" class="flex gap-6">
                  <div class="size-12 rounded-lg bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon :name="item.icon" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-2">{{ item.title }}</h4>
                    <p class="text-slate-600">{{ item.desc }}</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="bg-slate-900 rounded-3xl p-10 text-white relative overflow-hidden">
              <div class="relative z-10">
                <h4 class="text-2xl font-bold mb-6">Need a Project Quote?</h4>
                <p class="text-slate-300 mb-8 leading-relaxed">
                  Every project starts with a conversation. We're here to discuss your ideas, provide expert advice, and offer a detailed estimate for your next construction project in {{ city }}.
                </p>
                <ul class="space-y-4 mb-10">
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check" class="size-5 text-(--brand)" />
                    <span>On-site assessments</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check" class="size-5 text-(--brand)" />
                    <span>Detailed budget proposals</span>
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check" class="size-5 text-(--brand)" />
                    <span>Professional project consultation</span>
                  </li>
                </ul>
                <UButton :to="'tel:' + phone" v-if="phone" size="xl" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4">
                  Call {{ phone }}
                </UButton>
              </div>
              <div class="absolute -right-20 -bottom-20 size-80 bg-orange-500/10 rounded-full blur-3xl"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Location</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Find Us in {{ city }}</h3>
            <p class="text-slate-600 text-lg">{{ fullAddress }}</p>
          </div>

          <div class="rounded-3xl overflow-hidden shadow-xl bg-white border border-slate-200">
            <div class="grid lg:grid-cols-3">
              <div class="p-10 lg:col-span-1">
                <div class="space-y-8">
                  <div>
                    <h4 class="font-bold text-slate-900 mb-4 flex items-center gap-2">
                      <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                      Address
                    </h4>
                    <p class="text-slate-600 leading-relaxed">{{ fullAddress }}</p>
                    <UButton 
                      :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`"
                      target="_blank"
                      variant="link"
                      class="p-0 text-(--brand-ink) font-bold mt-2"
                    >
                      Get Directions
                    </UButton>
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-4 flex items-center gap-2">
                      <UIcon name="i-lucide-phone" class="text-(--brand)" />
                      Phone
                    </h4>
                    <p class="text-slate-600">{{ phone || 'Contact for phone number' }}</p>
                  </div>
                  <div v-if="b?.complete_address?.borough">
                    <h4 class="font-bold text-slate-900 mb-4 flex items-center gap-2">
                      <UIcon name="i-lucide-navigation" class="text-(--brand)" />
                      Service Area
                    </h4>
                    <p class="text-slate-600">Serving {{ b.complete_address.borough }} and the Roosevelt area.</p>
                  </div>
                </div>
              </div>
              <div class="lg:col-span-2 min-h-[400px]">
                <iframe
                  v-if="fullAddress"
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(fullAddress)}&zoom=15`"
                ></iframe>
                <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center">
                  <p class="text-slate-400">Map unavailable</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Contact Us</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8">Let's Discuss Your Next Build</h3>
              <p class="text-slate-600 text-lg mb-10 text-pretty">
                Ready to start your project or have questions about our services? Use the form below or call us directly. We're here to help you build something great.
              </p>
              
              <div class="space-y-6">
                <div v-if="phone" class="flex items-center gap-4 p-4 rounded-xl border border-slate-100 hover:border-(--brand) transition-colors">
                  <div class="size-12 rounded-lg bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Call Directly</p>
                    <a :href="'tel:' + phone" class="font-bold text-lg text-slate-900">{{ phone }}</a>
                  </div>
                </div>
                <div v-if="b?.emails?.[0]" class="flex items-center gap-4 p-4 rounded-xl border border-slate-100 hover:border-(--brand) transition-colors">
                  <div class="size-12 rounded-lg bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Email Us</p>
                    <a :href="'mailto:' + b.emails[0]" class="font-bold text-lg text-slate-900">{{ b.emails[0] }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 md:p-10 rounded-3xl shadow-2xl border border-slate-100">
              <form @submit.prevent="handleContact" class="space-y-6">
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input 
                      id="name"
                      v-model="form.name"
                      type="text" 
                      required 
                      maxlength="100"
                      placeholder="John Doe"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      id="email"
                      v-model="form.email"
                      type="email" 
                      required 
                      maxlength="254"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="tel" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    id="tel"
                    v-model="form.phone"
                    type="tel" 
                    maxlength="30"
                    placeholder="(559) 000-0000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                  />
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Project Details</label>
                  <textarea 
                    id="message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Tell us about your project..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                  ></textarea>
                </div>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="pt-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    :loading="contactStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg shadow-orange-500/20"
                  >
                    Send Enquiry
                  </UButton>
                </div>

                <p class="text-xs text-slate-400 text-center italic">
                  This form opens your email app with your message ready to send.
                </p>

                <div v-if="contactStatus === 'success'" aria-live="polite" class="p-4 bg-emerald-50 border border-emerald-100 rounded-xl text-emerald-800 text-sm">
                  Your email application should have opened. If it did not, please contact us directly at <span class="font-bold">{{ b?.emails?.[0] || 'info@sutherlandconstruction.com' }}</span>.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="city" class="py-24 bg-slate-950 text-white">
        <div class="container mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">FAQ</h2>
            <h3 class="text-3xl md:text-4xl font-bold mb-6">Common Questions</h3>
          </div>

          <div class="max-w-3xl mx-auto space-y-4">
            <details v-for="(faq, idx) in [
              { q: `What areas does ${businessName} serve?`, a: `We primarily serve ${city} and the surrounding Roosevelt area in ${state}.` },
              { q: 'Do you provide free estimates?', a: 'Yes, we provide detailed, no-obligation estimates for all construction and renovation projects.' },
              { q: 'Are you a licensed contractor?', a: `Yes, ${businessName} is a professional ${category.toLowerCase()} business operating in ${state}.` },
              { q: 'How do I schedule a consultation?', a: 'You can call us directly or use our contact form to request an on-site visit for your project.' }
            ]" :key="idx" class="group bg-white/5 border border-white/10 rounded-2xl overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer hover:bg-white/10 transition-colors list-none">
                <span class="font-bold text-lg pr-4">{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-400 leading-relaxed border-t border-white/10">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 pt-20 pb-10">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white shrink-0">
                <UIcon name="i-lucide-hard-hat" class="size-5" />
              </div>
              <span class="font-bold text-xl tracking-tight text-slate-900">{{ businessName }}</span>
            </div>
            <p class="text-slate-500 mb-8 max-w-sm leading-relaxed">
              Quality building and construction services serving the {{ city }} area. Built on trust, delivered with excellence.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-500 hover:text-(--brand) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6">Business Details</h4>
            <ul class="space-y-4">
              <li v-if="phone" class="flex items-center gap-3 text-slate-500">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                {{ phone }}
              </li>
              <li v-if="city" class="flex items-start gap-3 text-slate-500">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) mt-1 shrink-0" />
                {{ fullAddress }}
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-sm text-slate-400">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex items-center gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-(--brand) transition-colors" aria-label="Find us on Maps">
              <UIcon name="i-lucide-map" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="phone" class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,1rem)] shadow-[0_-10px_30px_rgba(0,0,0,0.05)]">
      <div class="flex gap-4">
        <UButton :to="'tel:' + phone" block size="xl" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) grow">
          <template #leading>
            <UIcon name="i-lucide-phone" />
          </template>
          Call Now
        </UButton>
        <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" target="_blank" block size="xl" variant="outline" class="grow border-slate-200">
          <template #leading>
            <UIcon name="i-lucide-map-pin" />
          </template>
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions and scroll behavior handled via Tailwind classes */
.scroll-smooth {
  scroll-behavior: smooth;
}

/* Hide scrollbar for mobile menu if needed */
#mobile-menu {
  max-height: calc(100vh - 80px);
  overflow-y: auto;
}
</style>
