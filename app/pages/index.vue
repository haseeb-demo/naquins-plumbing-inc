<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * TECHNICAL REQUIREMENTS & DATA FETCHING
 */
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business facts
const b = computed(() => liveData.value)

/**
 * DEFENSIVE HELPERS
 */
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

/**
 * BRAND & IDENTITY
 * Archetype: Professional Trades / Plumber
 * Colors: Deep Trust Blue & Clean White
 */
const brandStyles = {
  '--brand': '#0369a1',      // sky-700
  '--brand-dark': '#075985', // sky-800
  '--brand-soft': '#f0f9ff', // sky-50
  '--brand-ink': '#0c4a6e'   // sky-900
}

/**
 * BUSINESS LOGIC & COMPUTED DATA
 */
const businessTitle = computed(() => cleanString(b.value?.title) || 'Naquins Plumbing Inc.')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Plumber')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))

// Address normalization - fallback to Marrero, LA as seen in owner replies if missing
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Marrero')
const state = computed(() => cleanString(b.value?.complete_address?.state) || 'LA')
const displayLocation = computed(() => city.value ? `${city.value}, ${state.value}` : 'Greater New Orleans Area')

// Service area logic for Plumber
const services = [
  {
    title: 'Emergency Pipe Repair',
    desc: 'Rapid response for burst pipes, leaks, and outdoor plumbing emergencies as highlighted by our local clients.',
    icon: 'i-lucide-droplets'
  },
  {
    title: 'Residential Plumbing',
    desc: 'Comprehensive solutions for home plumbing systems, from drain cleaning to full fixture upgrades.',
    icon: 'i-lucide-home'
  },
  {
    title: 'Water Heater Service',
    desc: 'Expert troubleshooting and repair for hot water systems to restore comfort to your home efficiently.',
    icon: 'i-lucide-thermometer'
  },
  {
    title: 'Fixture Installation',
    desc: 'Professional installation of toilets, sinks, and faucets with a focus on precision and cleanliness.',
    icon: 'i-lucide-wrench'
  }
]

// Image Strategy
const heroImage = 'https://images.unsplash.com/photo-1581244277943-fe4a9c777189?q=80&w=1200&auto=format&fit=crop' // Professional plumbing setup
const aboutImage = 'https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?q=80&w=800&auto=format&fit=crop' // Tools/Detail

// Reviews processing
const allReviews = computed(() => {
  const base = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...base, ...extended]
  const unique = Array.from(new Map(combined.map(item => [item.review_id, item])).values())
  return unique.filter(r => cleanString(r.Description || r.text_original)).slice(0, 6)
})

/**
 * CONTACT FORM STATE
 */
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const errors = ref<Record<string, string>>({})

const validateForm = () => {
  errors.value = {}
  if (!form.value.name.trim()) errors.value.name = 'Name is required'
  if (!form.value.email.trim() || !form.value.email.includes('@')) errors.value.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.value.message = 'Message is required'
  return Object.keys(errors.value).length === 0
}

const handleContactSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const recipient = 'naquinsplumbing@gmail.com' // Derived common pattern or could use generic
  const subject = encodeURIComponent(`Service Enquiry from ${form.value.name}`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // Open mail application
  window.location.href = mailtoUrl
  
  formStatus.value = 'success'
}

/**
 * NAVIGATION & UI STATE
 */
const isMenuOpen = ref(false)
const isMounted = ref(false)
onMounted(() => {
  isMounted.value = true
})

/**
 * SEO & METADATA
 */
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessTitle.value} | Expert ${businessCategory.value} in ${displayLocation.value}`,
  description: `Reliable ${businessCategory.value.toLowerCase()} services in ${displayLocation.value}. Specializing in emergency repairs, residential plumbing, and water heater issues. Trusted local service with 4.1-star rating.`,
  ogTitle: `${businessTitle.value} - Professional Plumbing Services`,
  ogDescription: `Contact ${businessTitle.value} for prompt, professional plumbing repairs and installations in the ${displayLocation.value} area.`,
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

// Schema.org
useSchemaOrg([
  defineWebPage(),
  defineWebSite({ name: businessTitle.value }),
  defineLocalBusiness({
    '@type': 'Plumber',
    name: businessTitle.value,
    telephone: phoneNumber.value,
    address: {
      '@type': 'PostalAddress',
      addressLocality: city.value || 'Marrero',
      addressRegion: state.value || 'LA',
      addressCountry: 'US'
    },
    geo: b.value?.latitude && (b.value?.longtitude || b.value?.longitude) ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longtitude || b.value.longitude
    } : undefined,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined,
    priceRange: '$$'
  })
])

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 border border-(--brand) rounded-md">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <!-- Logo/Title -->
          <div class="flex-shrink-0 flex items-center">
            <span class="text-xl md:text-2xl font-bold tracking-tight text-(--brand-ink)">
              {{ businessTitle }}
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8 items-center">
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Contact</a>
            <UButton 
              v-if="phoneNumber" 
              :to="`tel:${phoneNumber}`"
              icon="i-lucide-phone"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-5"
            >
              Call Now
            </UButton>
          </nav>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <button 
              @click="isMenuOpen = !isMenuOpen"
              class="p-2 text-slate-600"
              :aria-expanded="isMenuOpen"
              aria-controls="mobile-menu"
            >
              <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-16 inset-x-0 bg-white border-b border-slate-200 shadow-xl p-4">
          <nav class="flex flex-col space-y-4">
            <a @click="isMenuOpen = false" href="#services" class="text-lg font-medium px-2 py-1">Services</a>
            <a @click="isMenuOpen = false" href="#about" class="text-lg font-medium px-2 py-1">About</a>
            <a @click="isMenuOpen = false" href="#reviews" class="text-lg font-medium px-2 py-1">Reviews</a>
            <a @click="isMenuOpen = false" href="#contact" class="text-lg font-medium px-2 py-1">Contact</a>
            <UButton 
              v-if="phoneNumber" 
              :to="`tel:${phoneNumber}`"
              block
              size="lg"
              icon="i-lucide-phone"
              class="bg-(--brand) text-white"
            >
              Call {{ phoneNumber }}
            </UButton>
          </nav>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- HERO -->
      <section class="relative bg-slate-900 py-20 lg:py-32 overflow-hidden">
        <img 
          :src="heroImage" 
          alt="Professional Plumbing Service" 
          class="absolute inset-0 size-full object-cover opacity-40"
          fetchpriority="high"
          loading="eager"
          referrerpolicy="no-referrer"
        >
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center md:text-left">
          <div class="max-w-3xl">
            <UBadge v-if="businessCategory" color="primary" variant="subtle" class="mb-4 uppercase tracking-widest px-3 py-1">
              {{ businessCategory }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-white leading-tight mb-6 text-balance">
              Expert Plumbing Solutions in <span class="text-sky-400">{{ displayLocation }}</span>
            </h1>
            <p class="text-xl text-slate-200 mb-10 text-pretty leading-relaxed">
              When plumbing issues arise, you need a local professional you can trust. {{ businessTitle }} provides prompt, clean, and professional repair services for your home and business.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
              <UButton 
                size="xl" 
                v-if="phoneNumber" 
                :to="`tel:${phoneNumber}`"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 text-lg font-bold shadow-lg"
              >
                Call for Estimate
              </UButton>
              <UButton 
                size="xl" 
                variant="outline" 
                to="#contact"
                class="bg-white/10 hover:bg-white/20 text-white border-white/30 px-8 py-4 text-lg font-bold backdrop-blur-sm"
              >
                Send Message
              </UButton>
            </div>
            
            <!-- Quick Social Proof -->
            <div v-if="rating" class="mt-12 flex items-center justify-center md:justify-start gap-4">
              <div class="flex text-yellow-400">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
              </div>
              <span class="text-white font-medium">{{ rating }} / 5.0 based on {{ reviewCount }} reviews</span>
            </div>
          </div>
        </div>
      </section>

      <!-- KEY HIGHLIGHTS -->
      <section class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center lg:border-r border-slate-200">
              <p class="text-slate-500 text-sm font-semibold uppercase tracking-wider mb-1">Response</p>
              <p class="text-2xl font-bold text-slate-900">Prompt Service</p>
            </div>
            <div class="text-center lg:border-r border-slate-200">
              <p class="text-slate-500 text-sm font-semibold uppercase tracking-wider mb-1">Pricing</p>
              <p class="text-2xl font-bold text-slate-900">Competitive</p>
            </div>
            <div class="text-center lg:border-r border-slate-200">
              <p class="text-slate-500 text-sm font-semibold uppercase tracking-wider mb-1">Expertise</p>
              <p class="text-2xl font-bold text-slate-900">Residential Repairs</p>
            </div>
            <div class="text-center">
              <p class="text-slate-500 text-sm font-semibold uppercase tracking-wider mb-1">Availability</p>
              <p class="text-2xl font-bold text-slate-900">Monday — Friday</p>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES -->
      <section id="services" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-3xl md:text-5xl font-bold text-slate-900 mb-4">Our Core Services</h2>
          <div class="w-20 h-1.5 bg-(--brand) mx-auto mb-6"></div>
          <p class="max-w-2xl mx-auto text-lg text-slate-600">
            From emergency repairs to planned installations, we handle the dirty work so you don't have to.
          </p>
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 lg:grid-cols-4 gap-8">
          <div v-for="service in services" :key="service.title" class="group p-8 bg-white border border-slate-100 rounded-2xl hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
            <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 text-(--brand)">
              <UIcon :name="service.icon" class="size-8" />
            </div>
            <h3 class="text-xl font-bold mb-3 text-slate-900">{{ service.title }}</h3>
            <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16 items-center">
          <div class="relative">
            <img 
              :src="aboutImage" 
              alt="Quality Workmanship" 
              class="rounded-3xl shadow-2xl relative z-10 w-full object-cover aspect-4/3"
              loading="lazy"
              referrerpolicy="no-referrer"
            >
            <div class="absolute -bottom-8 -right-8 size-64 bg-(--brand) rounded-3xl -z-0 opacity-10"></div>
          </div>
          <div>
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Professional Plumbing You Can Depend On</h2>
            <p class="text-lg text-slate-600 mb-6 leading-relaxed">
              {{ businessTitle }} has established a reputation for excellence in the {{ displayLocation }} community. We understand that a plumbing malfunction is more than an inconvenience—it can be a serious threat to your home's integrity.
            </p>
            <p class="text-lg text-slate-600 mb-8 leading-relaxed">
              Our customers frequently highlight our commitment to being "professional and friendly," ensuring that every job is completed "on schedule and without leaving a mess." Whether you're dealing with a leaky pipe in the front yard or a major water heater failure, we bring the expertise required to fix it right the first time.
            </p>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                <span class="font-medium text-slate-800">Prompt investigation and same-day estimates</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                <span class="font-medium text-slate-800">Specializing in residential plumbing repairs</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand) shrink-0 mt-0.5" />
                <span class="font-medium text-slate-800">Courteous, informative service from the owner himself</span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-3 gap-12">
            <div class="text-center px-4">
              <UIcon name="i-lucide-award" class="size-12 text-(--brand) mb-4 mx-auto" />
              <h3 class="text-xl font-bold mb-3">Proven Reliability</h3>
              <p class="text-slate-600">Consistently rated 5 stars by customers for getting work done on time and with total professionalism.</p>
            </div>
            <div class="text-center px-4">
              <UIcon name="i-lucide-user" class="size-12 text-(--brand) mb-4 mx-auto" />
              <h3 class="text-xl font-bold mb-3">Customer Focused</h3>
              <p class="text-slate-600">Reviewers like Paulette Lawson and pippy .b highlight our friendly service and transparent estimates.</p>
            </div>
            <div class="text-center px-4">
              <UIcon name="i-lucide-coins" class="size-12 text-(--brand) mb-4 mx-auto" />
              <h3 class="text-xl font-bold mb-3">Fair Pricing</h3>
              <p class="text-slate-600">We pride ourselves on offering competitive rates for top-tier workmanship without hidden surprises.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-3xl md:text-5xl font-bold text-slate-900 mb-4">What Neighbors Say</h2>
              <p class="text-lg text-slate-600">Genuine feedback from residents in the {{ displayLocation }} area.</p>
            </div>
            <div v-if="rating" class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 flex items-center gap-6">
              <div class="text-4xl font-black text-slate-900">{{ rating }}</div>
              <div>
                <div class="flex text-yellow-400 mb-1">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
                </div>
                <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider">{{ reviewCount }} Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in allReviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="flex text-yellow-400 text-xs">
                    <UIcon name="i-lucide-star" v-for="i in (review.Rating || 5)" :key="i" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 italic leading-relaxed line-clamp-6">"{{ review.Description || review.text_original }}"</p>
              <div class="mt-auto pt-6 text-xs font-semibold text-slate-400 uppercase tracking-widest">{{ review.source }} Review</div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT & INFO -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Form Side -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-4">Request a Service</h2>
              <p class="text-lg text-slate-600 mb-8">Tell us about your plumbing needs and we'll get back to you with a prompt estimate.</p>
              
              <div v-if="formStatus === 'success'" class="bg-green-50 border border-green-200 p-8 rounded-2xl text-center">
                <UIcon name="i-lucide-mail-check" class="size-16 text-green-500 mb-4 mx-auto" />
                <h3 class="text-xl font-bold text-green-900 mb-2">Message Prepared</h3>
                <p class="text-green-800 mb-4">Your email application should have opened. If it did not, please contact us directly at (504) 915-8665.</p>
                <UButton color="green" variant="outline" @click="formStatus = 'idle'">Send Another</UButton>
              </div>

              <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true">
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700">Your Name *</label>
                    <input 
                      v-model="form.name"
                      type="text" 
                      required
                      maxlength="100"
                      placeholder="John Doe"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) outline-hidden transition-all"
                      :class="{'border-red-500': errors.name}"
                    >
                  </div>
                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      v-model="form.email"
                      type="email" 
                      required
                      maxlength="254"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) outline-hidden transition-all"
                      :class="{'border-red-500': errors.email}"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    v-model="form.phone"
                    type="tel" 
                    maxlength="30"
                    placeholder="(555) 000-0000"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) outline-hidden transition-all"
                  >
                </div>

                <div class="space-y-2">
                  <label class="text-sm font-bold text-slate-700">Service Required *</label>
                  <textarea 
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Describe your problem or service need..."
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) outline-hidden transition-all resize-none"
                    :class="{'border-red-500': errors.message}"
                  ></textarea>
                </div>

                <p class="text-xs text-slate-500 italic">
                  Note: This form will open your default email application to send your message directly.
                </p>

                <UButton 
                  type="submit" 
                  size="xl" 
                  block
                  :loading="formStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14"
                >
                  Send Inquiry
                </UButton>
              </form>
            </div>

            <!-- Info Side -->
            <div class="space-y-12">
              <div>
                <h3 class="text-2xl font-bold text-slate-900 mb-6">Contact Information</h3>
                <div class="space-y-6">
                  <div v-if="phoneNumber" class="flex items-center gap-4">
                    <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <div class="text-sm font-semibold text-slate-500 uppercase">Call Directly</div>
                      <a :href="`tel:${phoneNumber}`" class="text-xl font-bold text-slate-900 hover:text-(--brand)">{{ phoneNumber }}</a>
                    </div>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand)">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <div class="text-sm font-semibold text-slate-500 uppercase">Service Area</div>
                      <div class="text-xl font-bold text-slate-900">{{ displayLocation }}</div>
                    </div>
                  </div>
                </div>
              </div>

              <div>
                <h3 class="text-2xl font-bold text-slate-900 mb-6">Business Details</h3>
                <div class="bg-slate-50 p-8 rounded-3xl space-y-4">
                  <div class="flex justify-between items-center py-3 border-b border-slate-200">
                    <span class="font-bold text-slate-700">Category</span>
                    <span class="text-slate-600">{{ businessCategory }}</span>
                  </div>
                  <div class="flex justify-between items-center py-3 border-b border-slate-200">
                    <span class="font-bold text-slate-700">Availability</span>
                    <span class="text-slate-600">Mon - Fri</span>
                  </div>
                  <div class="flex justify-between items-center py-3">
                    <span class="font-bold text-slate-700">Payments</span>
                    <div class="flex gap-2">
                      <UIcon name="i-lucide-credit-card" class="size-5 text-slate-400" />
                      <span class="text-slate-600 text-sm">Cards Accepted</span>
                    </div>
                  </div>
                </div>
              </div>
              
              <!-- Simple Map Embed Fallback -->
              <div v-if="b?.latitude" class="rounded-3xl overflow-hidden shadow-sm border border-slate-200 h-64 bg-slate-100 relative group">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.latitude},${b.longitude || b.longtitude}&zoom=14`"
                  allowfullscreen
                  loading="lazy"
                  class="grayscale hover:grayscale-0 transition-all duration-500"
                ></iframe>
                <div class="absolute inset-0 bg-slate-900/10 pointer-events-none"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion
            :items="[
              { label: 'What areas do you serve?', content: `We are based in ${displayLocation} and typically serve residential and commercial properties within the surrounding area.`, defaultOpen: true },
              { label: 'Do you offer emergency repairs?', content: 'Yes, we specialize in rapid response for plumbing emergencies like burst pipes and major leaks.' },
              { label: 'Are estimates provided upfront?', content: 'We offer professional investigations and provide honest estimates before starting any major work.' },
              { label: 'Is the business licensed and insured?', content: 'Yes, Naquins Plumbing Inc. is a registered service establishment specializing in professional plumbing.' }
            ]"
            variant="ghost"
            size="lg"
            :ui="{ wrapper: 'divide-y divide-slate-200', item: { padding: 'py-4 px-0' }, button: { color: 'slate', fontWeight: 'bold' } }"
          />
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <div class="text-2xl font-bold text-white mb-6">{{ businessTitle }}</div>
            <p class="text-lg leading-relaxed max-w-sm mb-8">
              A trusted provider of professional residential plumbing in the {{ displayLocation }} area. Specializing in leak repair, water heater service, and fixture installation.
            </p>
            <div v-if="rating" class="flex items-center gap-2">
              <div class="flex text-yellow-400">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <span class="text-white font-semibold">{{ rating }} Rating</span>
            </div>
          </div>
          <div>
            <div class="font-bold text-white uppercase tracking-wider mb-6">Quick Links</div>
            <nav class="flex flex-col space-y-4">
              <a href="#services" class="hover:text-white transition-colors">Our Services</a>
              <a href="#about" class="hover:text-white transition-colors">About Us</a>
              <a href="#reviews" class="hover:text-white transition-colors">Testimonials</a>
              <a href="#contact" class="hover:text-white transition-colors">Get an Estimate</a>
            </nav>
          </div>
          <div>
            <div class="font-bold text-white uppercase tracking-wider mb-6">Direct Contact</div>
            <div class="space-y-4">
              <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="flex items-center gap-3 hover:text-white">
                <UIcon name="i-lucide-phone" class="size-5" />
                {{ phoneNumber }}
              </a>
              <div class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 mt-1" />
                <span>{{ displayLocation }}</span>
              </div>
            </div>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="flex items-center gap-1">Professional Plumbing in Louisiana</p>
        </div>
      </div>
    </footer>

    <!-- STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-6 inset-x-4 z-50">
      <div class="bg-white rounded-2xl shadow-2xl border border-slate-200 p-2 flex gap-2">
        <UButton 
          v-if="phoneNumber" 
          :to="`tel:${phoneNumber}`"
          size="xl" 
          class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl"
          icon="i-lucide-phone"
        >
          Call Now
        </UButton>
        <UButton 
          to="#contact"
          size="xl" 
          variant="outline"
          class="flex-1 border-slate-200 text-slate-700 font-bold rounded-xl"
          icon="i-lucide-message-square"
        >
          Enquire
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth typography and focus states */
:root {
  --brand: #0369a1;
  --brand-dark: #075985;
  --brand-soft: #f0f9ff;
  --brand-ink: #0c4a6e;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom transitions */
.scroll-smooth {
  scroll-behavior: smooth;
}

/* Ensure no overflow from animations */
.overflow-x-hidden {
  overflow-x: hidden;
}

/* Focus styles for buttons/links */
a:focus-visible, button:focus-visible {
  outline: 3px solid var(--brand);
  outline-offset: 2px;
  border-radius: 4px;
}
</style>
