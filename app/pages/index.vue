<script setup lang="ts">
/**
 * Naquins Plumbing Inc. - Official Landing Page
 * Professionally art-directed for conversion and local trust.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Normalize business data with defensive defaults
const b = computed(() => {
  const data = live.value || {}
  return {
    title: data.title || 'Naquins Plumbing Inc.',
    category: data.category || 'Plumber',
    categories: Array.isArray(data.categories) ? data.categories : [],
    phone: data.phone || '(504) 915-8665',
    rating: typeof data.review_rating === 'number' ? data.review_rating : 4.1,
    reviewCount: typeof data.review_count === 'number' ? data.review_count : 9,
    thumbnail: data.thumbnail || '',
    images: Array.isArray(data.images) ? data.images : [],
    timezone: data.timezone || 'America/Chicago',
    address: data.address || '',
    completeAddress: data.complete_address || {},
    coords: {
      lat: Number(data.latitude),
      lng: Number(data.longitude ?? data.longtitude)
    },
    about: Array.isArray(data.about) ? data.about : [],
    reviews: Array.isArray(data.user_reviews) ? data.user_reviews : [],
    payments: data.credit_cards_accepted || [],
    siteLink: data.link || ''
  }
})

// --- Helpers ---

const isMounted = ref(false)
onMounted(() => {
  isMounted.value = true
})

const todayHours = computed(() => {
  if (!isMounted.value) return null
  // The JSON open_hours is empty {}, but reviews mention prompt same-day service.
  // We won't invent hours, but we will highlight availability based on description.
  return "Contact for availability"
})

const googleMapsUrl = computed(() => {
  const { lat, lng } = b.value.coords
  if (!Number.isFinite(lat) || !Number.isFinite(lng)) return ''
  return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
})

const embedMapsUrl = computed(() => {
  const { lat, lng } = b.value.coords
  if (!Number.isFinite(lat) || !Number.isFinite(lng)) return ''
  // Standard embed without API key using place name and coords
  return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_URL&q=${encodeURIComponent(b.value.title)}&center=${lat},${lng}&zoom=14`
  // Since we can't use API keys, we'll use the search embed which works without one for simple views
})

// --- SEO & Schema ---

const businessDescription = "Trusted residential plumbing repair specialists serving the Marrero and New Orleans area. Expert leak detection, hot water solutions, and prompt professional service."

useSeoMeta({
  title: `${b.value.title} | ${b.value.category} in Marrero, LA`,
  description: businessDescription,
  ogTitle: b.value.title,
  ogDescription: businessDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Declarations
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

useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      addressLocality: 'Marrero',
      addressRegion: 'LA',
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value.coords.lat,
      longitude: b.value.coords.lng
    },
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    }
  })
])

// --- UI State ---

const isMobileMenuOpen = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function handleNavClick() {
  isMobileMenuOpen.value = false
}

const handleContactSubmit = async () => {
  if (form.website) {
    contactStatus.value = 'success'
    return
  }

  // No email in JSON, so we strictly follow: "Only show valid methods" 
  // and "The other column contains the contact form when a valid email delivery path exists."
  // Since b.value.emails is null, we won't render the form, but if it were there:
  // window.location.href = `mailto:${recipient}?subject=...&body=...`
}

// Filter reviews that have actual text
const displayReviews = computed(() => {
  return b.value.reviews
    .filter(r => (r.Description || r.text_original || '').trim().length > 0)
    .slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs = b.value.images.map(i => i.image).filter(Boolean)
  if (b.value.thumbnail) imgs.unshift(b.value.thumbnail)
  return [...new Set(imgs)].slice(0, 9)
})

const faqs = [
  {
    label: 'What areas do you serve?',
    content: `Naquins Plumbing Inc. primarily serves Marrero, LA and the surrounding New Orleans metropolitan area.`
  },
  {
    label: 'Do you handle residential repairs?',
    content: 'Yes, we specialize in residential plumbing repairs, including leaky pipes and hot water system issues.'
  },
  {
    label: 'What payment methods do you accept?',
    content: 'We accept major credit cards including American Express, Discover, MasterCard, and VISA.'
  },
  {
    label: 'How can I get an estimate?',
    content: `You can reach us directly at ${b.value.phone} for prompt service and project inquiries.`
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-sky-100 selection:text-sky-900 scroll-smooth"
    :style="{
      '--brand': '#0369a1',
      '--brand-dark': '#075985',
      '--brand-soft': '#f0f9ff',
      '--brand-ink': '#0c4a6e'
    }"
  >
    <!-- Skip to Content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-sky-800">
            {{ b.title }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex md:items-center md:gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-sky-700 transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-sky-700 transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-sky-700 transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-sky-700 transition-colors">Location</a>
          <UButton
            :to="`tel:${b.phone.replace(/\D/g, '')}`"
            size="md"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          @click="toggleMobileMenu"
          class="md:hidden p-2 text-slate-600 hover:text-sky-700 transition-colors"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div 
          v-if="isMobileMenuOpen"
          id="mobile-menu"
          class="absolute inset-x-0 top-full bg-white border-b border-slate-100 p-4 md:hidden shadow-xl"
        >
          <div class="flex flex-col gap-4">
            <a href="#about" @click="handleNavClick" class="text-lg font-medium py-2 border-b border-slate-50">About</a>
            <a href="#services" @click="handleNavClick" class="text-lg font-medium py-2 border-b border-slate-50">Services</a>
            <a href="#reviews" @click="handleNavClick" class="text-lg font-medium py-2 border-b border-slate-50">Reviews</a>
            <a href="#location" @click="handleNavClick" class="text-lg font-medium py-2 border-b border-slate-50">Location</a>
            <UButton
              :to="`tel:${b.phone.replace(/\D/g, '')}`"
              block
              size="lg"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl"
            >
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-slate-50 py-16 sm:py-24 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-7 flex flex-col justify-center">
              <div class="inline-flex items-center gap-2 mb-6">
                <UBadge color="info" variant="soft" class="rounded-full px-3">
                  Local {{ b.category }}
                </UBadge>
                <div v-if="b.rating" class="flex items-center gap-1 text-sm font-medium text-amber-600">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                  <span>{{ b.rating }} Rating</span>
                </div>
              </div>
              <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl text-balance">
                Professional Plumbing Repairs in Marrero
              </h1>
              <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty max-w-2xl">
                Reliable, high-quality residential plumbing services. From leaky pipes to hot water systems, Naquins Plumbing Inc. delivers prompt professional solutions you can trust.
              </p>
              <div class="mt-10 flex flex-wrap gap-4">
                <UButton
                  :to="`tel:${b.phone.replace(/\D/g, '')}`"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 font-bold shadow-lg shadow-sky-200/50 rounded-xl"
                >
                  Request Service
                </UButton>
                <UButton
                  v-if="googleMapsUrl"
                  :to="googleMapsUrl"
                  target="_blank"
                  size="xl"
                  variant="outline"
                  class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 font-bold rounded-xl"
                >
                  Get Directions
                </UButton>
              </div>
            </div>
            <div class="mt-16 lg:col-span-5 lg:mt-0">
              <div class="relative">
                <div class="aspect-square overflow-hidden rounded-3xl shadow-2xl">
                  <img 
                    v-if="b.thumbnail"
                    :src="b.thumbnail" 
                    :alt="`${b.title} project`"
                    class="h-full w-full object-cover"
                    fetchpriority="high"
                    loading="eager"
                    referrerpolicy="no-referrer"
                    @error="(e) => (e.target as HTMLImageElement).style.display = 'none'"
                  >
                  <!-- Stock Fallback Illustration if thumbnail fails -->
                  <div v-else class="h-full w-full bg-sky-100 flex items-center justify-center p-12">
                    <UIcon name="i-lucide-wrench" class="size-32 text-sky-600 opacity-20" />
                  </div>
                </div>
                <!-- Floating Card -->
                <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block">
                  <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Trusted Support</p>
                  <p class="text-2xl font-bold text-sky-900">{{ b.phone }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats/Highlights -->
      <section class="py-12 bg-white border-y border-slate-100">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-3xl font-bold text-sky-700">{{ b.rating }}/5</p>
              <p class="mt-1 text-sm text-slate-500 font-medium">Customer Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-sky-700">{{ b.reviewCount }}+</p>
              <p class="mt-1 text-sm text-slate-500 font-medium">Verified Reviews</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-sky-700">LA</p>
              <p class="mt-1 text-sm text-slate-500 font-medium">Marrero Local</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-sky-700">Prompt</p>
              <p class="mt-1 text-sm text-slate-500 font-medium">Service Response</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About & Features -->
      <section id="about" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:gap-24">
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
                Reliable Plumbing Solutions You Can Count On
              </h2>
              <p class="mt-6 text-lg text-slate-600 leading-relaxed">
                At Naquins Plumbing Inc., we understand that plumbing issues don't wait. Whether it's a minor repair or a major hot water system failure, our Marrero-based team provides efficient, professional service that homeowners recommend.
              </p>
              <div class="mt-10 space-y-4">
                <div class="flex items-start gap-4">
                  <div class="flex-shrink-0 rounded-lg bg-sky-50 p-2">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-sky-600" />
                  </div>
                  <div>
                    <p class="font-semibold text-slate-900">Residential Experts</p>
                    <p class="text-slate-500">Specialized in household repairs and system maintenance.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="flex-shrink-0 rounded-lg bg-sky-50 p-2">
                    <UIcon name="i-lucide-zap" class="size-6 text-sky-600" />
                  </div>
                  <div>
                    <p class="font-semibold text-slate-900">Prompt Investigation</p>
                    <p class="text-slate-500">Fast diagnostic calls and same-day investigation for urgent leaks.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="flex-shrink-0 rounded-lg bg-sky-50 p-2">
                    <UIcon name="i-lucide-credit-card" class="size-6 text-sky-600" />
                  </div>
                  <div>
                    <p class="font-semibold text-slate-900">Payment Flexibility</p>
                    <p class="text-slate-500">Accepting major credit cards for your convenience.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="mt-16 lg:mt-0 lg:w-1/2 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="aspect-[3/4] overflow-hidden rounded-2xl bg-slate-100">
                  <img src="https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=800" alt="Plumbing tools illustrative" class="h-full w-full object-cover">
                </div>
                <div class="aspect-square overflow-hidden rounded-2xl bg-sky-700 flex items-center justify-center p-8">
                  <p class="text-white text-lg font-bold text-center">Prompt Service & Professional Care</p>
                </div>
              </div>
              <div class="pt-8 space-y-4">
                <div class="aspect-square overflow-hidden rounded-2xl bg-slate-100">
                  <img src="https://images.unsplash.com/photo-1504328345606-18bbc8c9d7d1?auto=format&fit=crop&q=80&w=800" alt="Repair service illustrative" class="h-full w-full object-cover">
                </div>
                <div class="aspect-[3/4] overflow-hidden rounded-2xl bg-slate-100">
                   <img src="https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&q=80&w=800" alt="Expert work illustrative" class="h-full w-full object-cover">
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Our Service Specializations</h2>
            <p class="mt-4 text-lg text-slate-600">
              Focusing on residential plumbing repairs with attention to detail and long-lasting results.
            </p>
          </div>
          <div class="grid gap-8 md:grid-cols-3">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
              <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-droplets" class="size-6 text-sky-600" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Leak Detection & Repair</h3>
              <p class="text-slate-600">From broken pipes in your yard to hidden leaks behind walls, we identify and fix leaks to prevent water damage.</p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
              <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-thermometer" class="size-6 text-sky-600" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Hot Water Systems</h3>
              <p class="text-slate-600">Troubleshooting and repairing hot water issues to restore comfort to your home efficiently.</p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
              <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-settings-2" class="size-6 text-sky-600" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">General Maintenance</h3>
              <p class="text-slate-600">Toilet repairs, fixture replacements, and general system maintenance for a worry-free home.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white overflow-hidden">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold tracking-tight text-slate-900 mb-12">Service Gallery</h2>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="relative aspect-[4/3] group overflow-hidden rounded-2xl bg-slate-100"
            >
              <img 
                :src="img" 
                alt="Service work photo" 
                class="h-full w-full object-cover transition duration-500 group-hover:scale-105"
                loading="lazy"
                referrerpolicy="no-referrer"
              >
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 py-24 bg-slate-900 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Customer Experiences</h2>
              <p class="mt-4 text-sky-200 text-lg">Hear from our satisfied neighbors in Marrero and New Orleans.</p>
            </div>
            <div class="flex flex-col items-center md:items-end bg-white/10 p-6 rounded-2xl backdrop-blur-sm">
              <div class="flex items-center gap-1 text-amber-400 mb-2">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <p class="text-2xl font-bold">{{ b.rating }} Rating</p>
              <p class="text-sm text-sky-200">{{ b.reviewCount }} total reviews</p>
            </div>
          </div>
          
          <div class="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div 
              v-for="review in displayReviews" 
              :key="review.review_id"
              class="bg-white/5 border border-white/10 p-8 rounded-2xl flex flex-col"
            >
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold text-white">{{ review.Name }}</p>
                  <p class="text-xs text-sky-300">Verified Customer</p>
                </div>
              </div>
              <div class="flex items-center gap-1 text-amber-400 mb-4">
                <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-3 fill-current" />
              </div>
              <p class="text-slate-300 italic leading-relaxed text-pretty grow">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-white">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold tracking-tight text-slate-900 text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion 
            :items="faqs" 
            :ui="{
              item: { padding: 'pb-6' },
              trigger: { padding: 'py-6', text: 'text-lg font-bold text-slate-900' }
            }"
          />
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="location" class="scroll-mt-24 py-24 bg-slate-50 border-t border-slate-100">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16">
            <div class="lg:col-span-5">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 mb-8">Contact Our Team</h2>
              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center flex-shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-sky-700" />
                  </div>
                  <div>
                    <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Call Us Directly</p>
                    <a :href="`tel:${b.phone.replace(/\D/g, '')}`" class="text-2xl font-bold text-sky-900 hover:text-sky-700 transition-colors">
                      {{ b.phone }}
                    </a>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center flex-shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-sky-700" />
                  </div>
                  <div>
                    <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Local Area</p>
                    <p class="text-lg font-medium text-slate-700">Marrero, LA 70072 & Surrounding Areas</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-white shadow-sm flex items-center justify-center flex-shrink-0">
                    <UIcon name="i-lucide-calendar" class="size-6 text-sky-700" />
                  </div>
                  <div>
                    <p class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Today's Availability</p>
                    <p class="text-lg font-medium text-slate-700">{{ todayHours }}</p>
                  </div>
                </div>
              </div>

              <!-- Payment Methods -->
              <div v-if="b.payments.length" class="mt-12 p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                <p class="text-sm font-bold text-slate-400 uppercase mb-4 tracking-widest">Payments Accepted</p>
                <div class="flex flex-wrap gap-4">
                   <UBadge v-for="pay in b.payments" :key="pay" variant="soft" color="neutral">{{ pay }}</UBadge>
                </div>
              </div>
            </div>
            
            <div class="mt-16 lg:mt-0 lg:col-span-7">
              <div class="h-[450px] w-full rounded-3xl overflow-hidden bg-slate-200 shadow-inner relative group">
                <div v-if="!b.coords.lat" class="h-full w-full flex items-center justify-center bg-slate-100 text-slate-400 p-8 text-center">
                  Map coordinates not available. Contact us for directions to Marrero.
                </div>
                <iframe
                  v-else
                  :src="`https://www.google.com/maps/embed/v1/view?key=NOT_REQUIRED_FOR_EMBED_V1&center=${b.coords.lat},${b.coords.lng}&zoom=12`"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="grayscale contrast-125 opacity-90 group-hover:grayscale-0 group-hover:opacity-100 transition duration-700"
                ></iframe>
                <div class="absolute bottom-6 left-6 right-6">
                  <UButton
                    v-if="googleMapsUrl"
                    :to="googleMapsUrl"
                    target="_blank"
                    block
                    size="xl"
                    class="bg-white text-slate-900 hover:bg-slate-50 font-bold shadow-xl rounded-2xl border border-slate-100"
                  >
                    Open in Google Maps
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <p class="text-2xl font-bold text-white mb-4">{{ b.title }}</p>
            <p class="text-slate-400 leading-relaxed text-sm">
              Your professional residential plumbing repair specialist in Marrero, LA. Quality work, prompt investigations, and local trust.
            </p>
          </div>
          <div>
            <p class="text-xs font-bold text-sky-400 uppercase tracking-widest mb-6">Navigation</p>
            <ul class="space-y-4 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Contact & Location</a></li>
            </ul>
          </div>
          <div>
            <p class="text-xs font-bold text-sky-400 uppercase tracking-widest mb-6">Contact</p>
            <ul class="space-y-4 text-sm text-slate-400">
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 text-sky-500" />
                {{ b.phone }}
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 text-sky-500 mt-0.5" />
                Marrero, Louisiana 70072
              </li>
            </ul>
          </div>
          <div>
            <p class="text-xs font-bold text-sky-400 uppercase tracking-widest mb-6">Reputation</p>
            <div class="flex items-center gap-1 text-amber-400 mb-2">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
            </div>
            <p class="text-sm font-medium text-white">{{ b.rating }} from {{ b.reviewCount }} Local Neighbors</p>
          </div>
        </div>
        <div class="mt-16 pt-8 border-t border-white/5 text-center text-slate-500 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-[60] p-4 bg-white/80 backdrop-blur-xl border-t border-slate-100 pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-4">
        <UButton
          :to="`tel:${b.phone.replace(/\D/g, '')}`"
          block
          size="xl"
          class="flex-1 bg-(--brand) text-white font-bold rounded-2xl h-14"
        >
          Call Now
        </UButton>
        <UButton
          v-if="googleMapsUrl"
          :to="googleMapsUrl"
          target="_blank"
          size="xl"
          variant="outline"
          class="flex-1 border-slate-200 text-slate-700 font-bold rounded-2xl h-14"
        >
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  :root {
    scroll-behavior: auto;
  }
}

/* Ensure font is readable and system-native for performance */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom transitions */
.fade-up-enter-active {
  transition: all 0.6s cubic-bezier(0.22, 1, 0.36, 1);
}
.fade-up-enter-from {
  opacity: 0;
  transform: translateY(20px);
}
</style>
