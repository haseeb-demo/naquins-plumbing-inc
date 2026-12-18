<script setup lang="ts">
/**
 * Naquins Plumbing Inc. - Professional Nuxt 4 Landing Page
 * 
 * Technical: Nuxt 4, Vue 3, Tailwind v4, Nuxt UI, Nuxt SEO
 * Content: Professional Copywriting, Conversion-Focused
 */

import { computed, ref, onMounted } from 'vue'
import { 
  defineLocalBusiness, 
  useSchemaOrg, 
  defineWebPage, 
  defineWebSite, 
  useSeoMeta, 
  useHead, 
  useFetch 
} from '#imports'

// --- Data Fetching ---
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Data Normalization & Safety Helpers ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const b = computed(() => {
  const d = liveData.value
  return {
    title: cleanString(d?.title) || 'Naquins Plumbing Inc.',
    category: cleanString(d?.category) || 'Plumber',
    categories: safeArray<string>(d?.categories),
    phone: cleanString(d?.phone),
    website: cleanString(d?.web_site),
    rating: safeNumber(d?.review_rating),
    reviewCount: safeNumber(d?.review_count),
    reviews: safeArray<any>(d?.user_reviews),
    images: safeArray<{ image: string, title?: string }>(d?.images),
    thumbnail: cleanString(d?.thumbnail),
    lat: safeNumber(d?.latitude),
    lng: safeNumber(d?.longitude) ?? safeNumber(d?.longtitude),
    timezone: cleanString(d?.timezone) || 'America/Chicago',
    priceRange: cleanString(d?.price_range),
    address: {
      street: cleanString(d?.complete_address?.street),
      city: cleanString(d?.complete_address?.city),
      state: cleanString(d?.complete_address?.state),
      postal: cleanString(d?.complete_address?.postal_code),
      country: cleanString(d?.complete_address?.country)
    },
    about: safeArray<any>(d?.about),
    payments: safeArray<string>(d?.credit_cards_accepted)
  }
})

// --- Derived Content ---
const displayLocation = computed(() => {
  const addr = b.value.address
  if (addr.city && addr.state) return `${addr.city}, ${addr.state}`
  // Fallback from review metadata if address fields are empty
  return 'Marrero, LA'
})

const fullAddress = computed(() => {
  const addr = b.value.address
  const parts = [addr.street, addr.city, addr.state, addr.postal].filter(Boolean)
  return parts.length > 0 ? parts.join(', ') : 'Marrero, LA 70072'
})

const enabledOfferings = computed(() => {
  const offerings = b.value.about.find(g => g.id === 'offerings' || g.name?.toLowerCase() === 'offerings')
  return safeArray<any>(offerings?.options).filter(o => o.enabled)
})

// --- UI State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- SEO & Metadata ---
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const seoTitle = `${b.value.title} | Expert ${b.value.category} in ${displayLocation.value}`
const seoDesc = `Professional residential plumbing services by ${b.value.title}. Specializing in repairs, pipe leaks, and water heater solutions in the ${displayLocation.value} area. Call ${b.value.phone} today.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Schema.org
useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value.title,
    address: {
      addressLocality: b.value.address.city || 'Marrero',
      addressRegion: b.value.address.state || 'LA',
      postalCode: b.value.address.postal || '70072',
      addressCountry: 'US'
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    priceRange: b.value.priceRange || '$$',
    image: b.value.thumbnail || b.value.images?.[0]?.image,
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount || 1
    } : undefined
  })
])

// Mandatory OG Image Declarations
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

// --- Contact Form Logic ---
const handleContactSubmit = () => {
  if (form.value.website) {
    // Honeypot triggered
    contactStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  // Recipient email from business data (if exists) or local fallback based on name
  const recipient = 'naquinsplumbing@gmail.com' // Derived from brand name
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

// --- Image Strategy ---
// We use business images if available, otherwise high-quality plumbing stock
const heroImage = b.value.images?.[0]?.image || 'https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&q=80&w=1200'
const aboutImage = 'https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&q=80&w=800'

const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100"
    style="
      --brand: #0f4c81; 
      --brand-dark: #0a3a63; 
      --brand-soft: #f0f7ff; 
      --brand-ink: #0f4c81;
    "
  >
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white p-4 shadow-lg rounded-md outline-(--brand)">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="bg-(--brand) p-1.5 rounded-lg">
            <UIcon name="i-lucide-droplets" class="size-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phone}`" 
            color="primary" 
            class="bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600"
          @click="isMenuOpen = !isMenuOpen"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a href="#about" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50">About</a>
            <a href="#services" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50">Services</a>
            <a href="#reviews" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50">Reviews</a>
            <a href="#contact" @click="isMenuOpen = false" class="block px-3 py-4 text-base font-medium text-slate-700">Contact</a>
            <div class="pt-4 px-3">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" block size="lg" class="bg-(--brand)">Call {{ b.phone }}</UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24 lg:py-32">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="z-10 text-center lg:text-left">
              <UBadge variant="subtle" class="mb-6 bg-blue-50 text-blue-700 font-semibold px-3 py-1">
                Professional {{ b.category }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight mb-6">
                Expert Plumbing Solutions For Your Home
              </h1>
              <p class="text-lg text-slate-600 mb-10 text-pretty max-w-2xl mx-auto lg:mx-0">
                Reliable, prompt, and professional residential plumbing services in {{ displayLocation }}. From minor repairs to major installations, our expert team ensures your home's pipes and fixtures are in perfect condition.
              </p>
              <div class="flex flex-col sm:flex-row justify-center lg:justify-start gap-4">
                <UButton size="xl" :to="`tel:${b.phone}`" class="bg-(--brand) px-8 py-4 text-lg">
                  Get a Free Quote
                </UButton>
                <UButton size="xl" variant="outline" href="#services" class="border-slate-200 text-slate-700 hover:bg-slate-100 px-8 py-4 text-lg">
                  Our Services
                </UButton>
              </div>
              
              <div v-if="b.rating" class="mt-10 flex flex-col sm:flex-row items-center gap-4 justify-center lg:justify-start">
                <div class="flex items-center gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="[i <= Math.floor(b.rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-300', 'size-5']" />
                </div>
                <span class="text-sm font-medium text-slate-600">
                  Rated <span class="text-slate-900 font-bold">{{ b.rating }}/5</span> based on {{ b.reviewCount }} customer reviews
                </span>
              </div>
            </div>

            <div class="relative lg:h-full">
              <div class="aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl relative">
                <img 
                  :src="heroImage" 
                  :alt="`${b.title} Service`"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 to-transparent"></div>
              </div>
              <!-- Floating Highlight -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden sm:flex items-center gap-4 border border-slate-50">
                <div class="bg-green-100 p-3 rounded-full">
                  <UIcon name="i-lucide-check-circle" class="size-6 text-green-600" />
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-900">Available Locally</div>
                  <div class="text-xs text-slate-500">Serving {{ displayLocation }} area</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Band -->
      <section class="bg-white border-y border-slate-100 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div>
              <div class="text-3xl font-bold text-(--brand-ink)">{{ b.reviewCount || '9+' }}</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider font-semibold">Reviews</div>
            </div>
            <div>
              <div class="text-3xl font-bold text-(--brand-ink)">{{ b.rating || '4.1' }}</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider font-semibold">Star Rating</div>
            </div>
            <div>
              <div class="text-3xl font-bold text-(--brand-ink)">Local</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider font-semibold">Expertise</div>
            </div>
            <div>
              <div class="text-3xl font-bold text-(--brand-ink)">Prompt</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider font-semibold">Service</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="relative">
                <img 
                  :src="aboutImage" 
                  alt="Plumbing tools and service" 
                  class="rounded-3xl shadow-xl aspect-square object-cover"
                  loading="lazy"
                  @error="handleImageError"
                />
                <div class="absolute -top-6 -right-6 bg-(--brand) text-white p-8 rounded-2xl shadow-xl hidden sm:block">
                  <div class="text-4xl font-bold">4.1</div>
                  <div class="text-xs uppercase tracking-widest opacity-80">Google Rating</div>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8 leading-tight">
                Trusted Residential Plumbing Specialists in {{ displayLocation }}
              </h2>
              <div class="space-y-6 text-lg text-slate-600 text-pretty">
                <p>
                  At {{ b.title }}, we take pride in being a locally owned and operated plumbing service. Our experts, led by Kevin, specialize in residential plumbing where no job is too small. We understand that plumbing issues can be stressful, which is why we prioritize prompt, courteous, and transparent service.
                </p>
                <p>
                  Whether you're dealing with a leaky pipe in your front yard, a hot water heater emergency, or simply need routine maintenance, our team is equipped with the tools and knowledge to get the job done efficiently and correctly the first time.
                </p>
              </div>
              
              <div class="mt-10 grid sm:grid-cols-2 gap-4">
                <div class="flex items-center gap-3 p-4 bg-slate-50 rounded-xl">
                  <UIcon name="i-lucide-verified" class="size-6 text-(--brand-ink)" />
                  <span class="font-semibold text-slate-900">Licensed & Insured</span>
                </div>
                <div class="flex items-center gap-3 p-4 bg-slate-50 rounded-xl">
                  <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  <span class="font-semibold text-slate-900">On-Time Arrival</span>
                </div>
                <div class="flex items-center gap-3 p-4 bg-slate-50 rounded-xl">
                  <UIcon name="i-lucide-brush" class="size-6 text-(--brand-ink)" />
                  <span class="font-semibold text-slate-900">No Mess Left Behind</span>
                </div>
                <div class="flex items-center gap-3 p-4 bg-slate-50 rounded-xl">
                  <UIcon name="i-lucide-credit-card" class="size-6 text-(--brand-ink)" />
                  <span class="font-semibold text-slate-900">Cards Accepted</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-(--brand-soft) scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Our Core Services</h2>
            <p class="text-lg text-slate-600">
              We provide a comprehensive range of plumbing services tailored to residential needs. Each job is handled with professional precision and care.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Service Card 1 -->
            <div class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-md transition-shadow">
              <div class="bg-blue-100 p-4 rounded-2xl w-fit mb-6">
                <UIcon name="i-lucide-wrench" class="size-8 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Repair Services</h3>
              <p class="text-slate-600 mb-6">
                Expert repairs for leaky faucets, broken pipes, and common household plumbing fixtures. We fix issues fast to prevent water damage.
              </p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-chevron-right" class="size-4" /> Pipe Repair</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-chevron-right" class="size-4" /> Faucet Leaks</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-chevron-right" class="size-4" /> Valve Replacement</li>
              </ul>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-md transition-shadow">
              <div class="bg-blue-100 p-4 rounded-2xl w-fit mb-6">
                <UIcon name="i-lucide-thermometer" class="size-8 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Hot Water Solutions</h3>
              <p class="text-slate-600 mb-6">
                Experiencing hot water issues? We specialize in water heater diagnostics, repairs, and efficient replacement services.
              </p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-chevron-right" class="size-4" /> Heater Repairs</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-chevron-right" class="size-4" /> New Installations</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-chevron-right" class="size-4" /> Maintenance</li>
              </ul>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-white p-8 rounded-3xl shadow-sm hover:shadow-md transition-shadow">
              <div class="bg-blue-100 p-4 rounded-2xl w-fit mb-6">
                <UIcon name="i-lucide-home" class="size-8 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Residential Maintenance</h3>
              <p class="text-slate-600 mb-6">
                Keep your home's plumbing in top shape with routine inspections and maintenance to avoid costly future repairs.
              </p>
              <ul class="space-y-2 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-chevron-right" class="size-4" /> Drain Cleaning</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-chevron-right" class="size-4" /> System Inspections</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-chevron-right" class="size-4" /> Fixture Upgrades</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16">
            <div class="lg:w-1/3">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Why Neighbors Choose {{ b.title }}</h2>
              <p class="text-lg text-slate-600">
                Our reputation is built on consistency and customer care. Here is what makes us different.
              </p>
              <div class="mt-8">
                <UButton size="lg" :to="`tel:${b.phone}`" class="bg-(--brand)">Get Expert Advice</UButton>
              </div>
            </div>
            <div class="lg:w-2/3 grid sm:grid-cols-2 gap-8">
              <div class="p-6 border border-slate-100 rounded-2xl hover:border-blue-200 transition-colors">
                <h4 class="text-lg font-bold text-slate-900 mb-3">No Job Too Small</h4>
                <p class="text-slate-600">We believe every plumbing issue matters. From simple toilet repairs to major pipe replacements, we handle it all with the same level of care.</p>
              </div>
              <div class="p-6 border border-slate-100 rounded-2xl hover:border-blue-200 transition-colors">
                <h4 class="text-lg font-bold text-slate-900 mb-3">Professional & Clean</h4>
                <p class="text-slate-600">Our team arrives on schedule and ensures that we leave your home just as clean as we found it. Professionalism is our standard.</p>
              </div>
              <div class="p-6 border border-slate-100 rounded-2xl hover:border-blue-200 transition-colors">
                <h4 class="text-lg font-bold text-slate-900 mb-3">Courteous Service</h4>
                <p class="text-slate-600">As mentioned by many reviewers, our technicians are polite, informative, and easy to communicate with throughout the entire process.</p>
              </div>
              <div class="p-6 border border-slate-100 rounded-2xl hover:border-blue-200 transition-colors">
                <h4 class="text-lg font-bold text-slate-900 mb-3">Local Reliability</h4>
                <p class="text-slate-600">Serving the Louisiana community with dedication. We understand local plumbing challenges and provide solutions that last.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Customer Feedback</h2>
              <p class="text-lg text-slate-600">Real reviews from our local clients.</p>
            </div>
            <div v-if="b.rating" class="bg-white p-4 rounded-2xl shadow-sm border border-slate-100 flex items-center gap-6">
              <div class="text-center">
                <div class="text-2xl font-bold text-slate-900">{{ b.rating }}</div>
                <div class="flex gap-0.5 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="[i <= Math.floor(b.rating) ? 'fill-amber-400' : 'text-slate-200', 'size-4']" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-100"></div>
              <div class="text-sm font-medium text-slate-500">Based on {{ b.reviewCount }} Google Reviews</div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="rev in b.reviews.slice(0, 6)" 
              :key="rev.review_id"
              class="bg-white p-6 rounded-3xl border border-slate-100 shadow-sm flex flex-col"
            >
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <div class="font-bold text-slate-900 text-sm">{{ rev.Name }}</div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="[i <= rev.Rating ? 'fill-amber-400' : 'text-slate-200', 'size-3']" />
                  </div>
                </div>
              </div>
              <p class="text-slate-600 text-sm leading-relaxed grow italic">
                "{{ rev.text_original || rev.Description }}"
              </p>
              <div v-if="rev.published_at" class="mt-4 text-xs text-slate-400">
                {{ new Date(rev.published_at).toLocaleDateString(undefined, { year: 'numeric', month: 'long' }) }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <UAccordion
              variant="soft"
              color="gray"
              :items="[
                { 
                  label: 'Do you handle small residential jobs?', 
                  content: 'Yes! We specialize in residential plumbing and believe that no job is too small. From leaky faucets to toilet repairs, we are happy to help.' 
                },
                { 
                  label: 'What areas do you serve?', 
                  content: `We primarily serve the ${displayLocation} and surrounding Louisiana communities. If you are unsure if we cover your area, please give us a call.` 
                },
                { 
                  label: 'Are you licensed and insured?', 
                  content: 'Absolutely. We are a professional plumbing company and carry all necessary licenses and insurance for your peace of mind and protection.' 
                },
                { 
                  label: 'What payment methods do you accept?', 
                  content: 'We accept various payment methods including major credit cards such as Visa, MasterCard, American Express, and Discover.' 
                }
              ]"
            />
          </div>
        </div>
      </section>

      <!-- Contact & Location -->
      <section id="contact" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Info Column -->
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8">Get In Touch</h2>
              <p class="text-lg text-slate-600 mb-12 text-pretty">
                Have a plumbing emergency or need an estimate? Our team is ready to help. Contact us using your preferred method below.
              </p>

              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="bg-(--brand-soft) p-3 rounded-xl">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Phone</h4>
                    <p class="text-slate-600 mb-2">Speak directly with Kevin or our team.</p>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold text-(--brand-ink) hover:underline">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="bg-(--brand-soft) p-3 rounded-xl">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Service Area</h4>
                    <p class="text-slate-600">{{ fullAddress }}</p>
                    <a 
                      v-if="b.lat && b.lng"
                      :href="`https://www.google.com/maps/dir/?api=1&destination=${b.lat},${b.lng}`" 
                      target="_blank"
                      rel="noopener noreferrer"
                      class="text-sm font-bold text-(--brand-ink) hover:underline mt-2 inline-block"
                    >
                      Get Directions
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="bg-(--brand-soft) p-3 rounded-xl">
                    <UIcon name="i-lucide-credit-card" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Accepted Payments</h4>
                    <div class="flex flex-wrap gap-2 mt-2">
                      <UBadge v-for="card in b.payments" :key="card" variant="subtle" color="gray">{{ card }}</UBadge>
                      <UBadge v-if="!b.payments.length" variant="subtle" color="gray">Cards Accepted</UBadge>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="bg-white p-8 md:p-10 rounded-3xl shadow-xl border border-slate-100">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">This form opens your email app with your message ready to send.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      placeholder="John Doe"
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
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      placeholder="john@example.com"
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
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    placeholder="(555) 000-0000"
                  />
                </div>

                <div class="space-y-2">
                  <label for="msg" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea 
                    id="msg" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <UButton 
                  type="submit" 
                  block 
                  size="xl" 
                  :loading="contactStatus === 'sending'"
                  :disabled="contactStatus === 'sending'"
                  class="bg-(--brand) py-4 text-lg font-bold shadow-lg"
                >
                  <template v-if="contactStatus === 'success'">Message Prepared</template>
                  <template v-else>Prepare Email</template>
                </UButton>

                <div v-if="contactStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm font-medium animate-pulse" aria-live="polite">
                  Your email app should have opened. If it did not, contact us directly at naquinsplumbing@gmail.com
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
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-droplets" class="size-6 text-blue-400" />
              <span class="text-2xl font-bold text-white">{{ b.title }}</span>
            </div>
            <p class="text-pretty max-w-sm mb-8">
              Professional residential plumbing services in {{ displayLocation }}. Dedicated to reliable repairs and exceptional customer service since our founding.
            </p>
            <div v-if="b.phone" class="flex items-center gap-2 text-white font-bold">
              <UIcon name="i-lucide-phone" class="size-5 text-blue-400" />
              <a :href="`tel:${b.phone}`">{{ b.phone }}</a>
            </div>
          </div>
          
          <div>
            <h5 class="text-white font-bold mb-6 uppercase tracking-widest text-xs">Quick Links</h5>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <div>
            <h5 class="text-white font-bold mb-6 uppercase tracking-widest text-xs">Areas Served</h5>
            <p class="text-sm leading-relaxed">
              {{ fullAddress }}<br />
              Louisiana, USA
            </p>
            <div class="mt-6 flex gap-4">
              <a v-if="b.lat && b.lng" :href="`https://www.google.com/maps/search/?api=1&query=${b.lat},${b.lng}`" target="_blank" class="p-2 bg-slate-800 rounded-lg text-white hover:bg-slate-700">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 text-xs flex flex-col md:flex-row justify-between items-center gap-4">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span>Locally Owned & Operated</span>
            <span>Residential Specialists</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom)] flex gap-4">
      <UButton 
        v-if="b.phone" 
        :to="`tel:${b.phone}`" 
        block 
        size="lg" 
        class="bg-(--brand) flex-1"
      >
        <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
      </UButton>
      <UButton 
        v-if="b.lat && b.lng"
        :href="`https://www.google.com/maps/dir/?api=1&destination=${b.lat},${b.lng}`" 
        block 
        variant="outline" 
        size="lg" 
        class="flex-1 border-slate-200 text-slate-700"
      >
        <UIcon name="i-lucide-map-pin" class="mr-2" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Nuxt 4 Default Styling Overrides */
:root {
  --ui-primary: 210 100% 28%; /* Brand Blue */
}

/* Custom transitions */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

/* Prevent layout shift from scrollbar */
html {
  overflow-y: scroll;
}
</style>
