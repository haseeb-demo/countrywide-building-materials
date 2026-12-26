<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * Technical Configuration & SEO
 */
definePageMeta({
  colorMode: 'light'
})

const language = 'en-US'

// Data fetching from the provided runtime API
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => liveData.value || null)

// SEO Metadata
const businessName = computed(() => b.value?.title || 'Countrywide Building Materials')
const city = computed(() => b.value?.complete_address?.city || 'Fresno')
const category = computed(() => b.value?.category || 'Hardware Store')

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Find high-quality lumber and hardware at ${businessName.value}. A respected family-owned business in Fresno for DIY home repairs and professional building supplies.`,
  ogTitle: `${businessName.value} - Hardware & Lumber in ${city.value}`,
  ogDescription: `Your local community store for hard-to-find hardware items, lumber, and home improvement supplies in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    type: 'HardwareStore',
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone || '',
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, ranges]) => ({
      dayOfWeek: day,
      opens: Array.isArray(ranges) && ranges[0] ? ranges[0].split('–')[0] : '',
      closes: Array.isArray(ranges) && ranges[0] ? ranges[0].split('–')[1] : ''
    })),
    image: b.value?.thumbnail || ''
  })
])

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

/**
 * State & Utilities
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = new Date().getDay()
  todayDay.value = days[today]
})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

const images = computed(() => {
  const list: string[] = []
  if (b.value?.thumbnail) list.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    b.value.images.forEach(img => { if (img) list.push(img) })
  }
  // Collect customer photos from reviews
  if (Array.isArray(b.value?.user_reviews)) {
    b.value.user_reviews.forEach(rev => {
      if (Array.isArray(rev.Images)) {
        rev.Images.forEach((img: string) => { if (img) list.push(img) })
      }
    })
  }
  return [...new Set(list)].slice(0, 9)
})

const reviews = computed(() => {
  const raw = [...(b.value?.user_reviews || []), ...(b.value?.user_reviews_extended || [])]
  const unique = Array.from(new Map(raw.filter(r => r?.review_id).map(r => [r.review_id, r])).values())
  return unique
    .filter(r => cleanString(r?.Description || r?.text_original || r?.text_translated))
    .slice(0, 6)
})

/**
 * Contact Form Logic
 */
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})

const validateForm = () => {
  const errors: Record<string, string> = {}
  if (!form.value.name.trim()) errors.name = 'Name is required'
  if (!form.value.email.trim() || !/^\S+@\S+\.\S+$/.test(form.value.email)) errors.email = 'Valid email is required'
  if (!form.value.message.trim()) errors.message = 'Message is required'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

const handleFormSubmit = () => {
  if (formStatus.value === 'sending') return
  
  if (!validateForm()) return

  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'countrywidebuilds@example.com' // Fallback if no email in data
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // Interaction
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-blue-100 scroll-smooth" :style="{
    '--brand': '#1e40af',
    '--brand-dark': '#1e3a8a',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e40af'
  }">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-blue-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white text-sm font-semibold rounded-lg hover:bg-(--brand-dark) transition-all shadow-sm">
            Contact Us
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg outline-hidden focus-visible:ring-2 focus-visible:ring-blue-500"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          @click="isMenuOpen = !isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          <span class="sr-only">Toggle menu</span>
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 shadow-xl overflow-hidden">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a href="#about" @click="isMenuOpen = false" class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">About</a>
            <a href="#services" @click="isMenuOpen = false" class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">Services</a>
            <a href="#reviews" @click="isMenuOpen = false" class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">Reviews</a>
            <a href="#hours" @click="isMenuOpen = false" class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">Hours</a>
            <a href="#contact" @click="isMenuOpen = false" class="block px-4 py-3 text-base font-medium text-(--brand-ink) font-semibold hover:bg-(--brand-soft) rounded-lg">Contact Us</a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-slate-900 py-20 lg:py-32 overflow-hidden">
        <!-- Illustrative Background Image -->
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&q=80&w=2000" 
            alt="Hardware store and building materials illustrative background"
            class="w-full h-full object-cover opacity-30"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-b from-slate-900/50 via-slate-900/80 to-slate-900"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-blue-500/10 border border-blue-400/20 rounded-full text-blue-300 text-sm font-medium mb-6">
              <UIcon name="i-lucide-map-pin" class="size-4" />
              {{ city }}, California
            </div>
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-white tracking-tight text-balance mb-6">
              {{ businessName }}
            </h1>
            <p class="text-xl text-slate-300 mb-8 text-pretty">
              Your trusted community hardware and lumber store. We specialize in hard-to-find items, DIY home fixings, and professional-grade building materials for the Fresno area.
            </p>
            
            <div class="flex flex-wrap gap-4 items-center">
              <a href="#contact" class="px-8 py-4 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-blue-500/25 flex items-center gap-2">
                Get an Estimate
                <UIcon name="i-lucide-arrow-right" class="size-5" />
              </a>
              <a :href="`tel:${b?.phone}`" class="px-8 py-4 bg-white/10 text-white font-semibold rounded-xl hover:bg-white/20 transition-all border border-white/10 flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-5" />
                {{ b?.phone || 'Call Us' }}
              </a>
            </div>

            <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="[i <= Math.floor(b.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-600']" class="size-5" />
              </div>
              <span class="text-white font-medium">
                {{ b.review_rating }} / 5 rating
              </span>
              <span class="text-slate-400">
                ({{ b.review_count }} verified reviews)
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="relative z-20 -mt-8 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
          <div class="bg-white p-6 rounded-2xl shadow-md border border-slate-100 text-center">
            <p class="text-sm text-slate-500 mb-1 font-medium">Categories</p>
            <p class="text-lg font-bold text-slate-900">{{ category }} & Lumber</p>
          </div>
          <div class="bg-white p-6 rounded-2xl shadow-md border border-slate-100 text-center">
            <p class="text-sm text-slate-500 mb-1 font-medium">Service Area</p>
            <p class="text-lg font-bold text-slate-900">{{ city }}, CA</p>
          </div>
          <div class="bg-white p-6 rounded-2xl shadow-md border border-slate-100 text-center">
            <p class="text-sm text-slate-500 mb-1 font-medium">Accessibility</p>
            <p class="text-lg font-bold text-slate-900">Wheelchair Friendly</p>
          </div>
          <div class="bg-white p-6 rounded-2xl shadow-md border border-slate-100 text-center">
            <p class="text-sm text-slate-500 mb-1 font-medium">Expertise</p>
            <p class="text-lg font-bold text-slate-900">Knowledgeable Staff</p>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div>
              <h2 class="text-blue-600 font-bold tracking-wider uppercase text-sm mb-4">Our Store</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-6 tracking-tight">
                A Family Tradition of Helping Fresno Build Better
              </h3>
              <div class="space-y-4 text-lg text-slate-600">
                <p>
                  {{ businessName }} is more than just a hardware store; we are a community institution. For generations, local families and professionals have turned to us for the essential fixings and building materials that keep Fresno standing strong.
                </p>
                <p>
                  As a family-owned and well-respected local business, we pride ourselves on providing the kind of personalized service you won't find at big-box retailers. Our staff are highly knowledgeable and dedicated to helping you find exactly what you need, whether it's a specific piece of lumber or a hard-to-find hardware component.
                </p>
              </div>
              
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div class="flex items-start gap-3">
                  <div class="p-2 bg-blue-50 rounded-lg text-blue-600">
                    <UIcon name="i-lucide-users" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Community Focused</h4>
                    <p class="text-slate-500 text-sm">Respected local store with deep roots in the Edison neighborhood.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-2 bg-blue-50 rounded-lg text-blue-600">
                    <UIcon name="i-lucide-wrench" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">DIY Support</h4>
                    <p class="text-slate-500 text-sm">From dog houses to dream houses, we have the fixings you need.</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="mt-12 lg:mt-0 relative">
              <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl relative">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="businessName + ' storefront'"
                  class="w-full h-full object-cover"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1589939705384-5185137a7f0f?auto=format&fit=crop&q=80&w=1200'"
                />
                <img 
                  v-else
                  src="https://images.unsplash.com/photo-1589939705384-5185137a7f0f?auto=format&fit=crop&q=80&w=1200"
                  alt="Building materials and construction site"
                  class="w-full h-full object-cover"
                />
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block">
                <p class="text-3xl font-black text-blue-600 mb-1">4.5★</p>
                <p class="text-sm font-bold text-slate-900">Customer Rating</p>
                <p class="text-xs text-slate-500">Based on 87+ reviews</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-blue-600 font-bold tracking-wider uppercase text-sm mb-4">What We Offer</h2>
            <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-6">Expert Supplies for Every Project</h3>
            <p class="text-lg text-slate-600">
              We carry a wide variety of hardware and construction materials to serve both professional contractors and home DIYers.
            </p>
          </div>
          
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-600 text-white rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-construction" class="size-6" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Lumber & Building</h4>
              <p class="text-slate-600 mb-6">High-quality wood and essential framing materials for construction, repairs, and landscaping projects.</p>
              <ul class="space-y-3 text-slate-600">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" /> Quality Lumber</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" /> Construction Grade Wood</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" /> Decking & Fencing</li>
              </ul>
            </div>
            
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-600 text-white rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-nut" class="size-6" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Hardware & Tools</h4>
              <p class="text-slate-600 mb-6">We specialize in hard-to-find items and standard hardware that big stores often miss.</p>
              <ul class="space-y-3 text-slate-600">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" /> Fasteners & Fixings</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" /> Hard-to-find components</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" /> Essential hand tools</li>
              </ul>
            </div>
            
            <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-600 text-white rounded-2xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-home" class="size-6" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Home Repair</h4>
              <p class="text-slate-600 mb-6">Materials and advice for everyday home maintenance and DIY improvement projects.</p>
              <ul class="space-y-3 text-slate-600">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" /> DIY Project Supplies</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" /> Window Screen Services</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-500" /> Expert Advice</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Image Gallery -->
      <section v-if="images.length >= 3" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-blue-600 font-bold tracking-wider uppercase text-sm mb-4">Gallery</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Our Inventory & Store</h3>
            </div>
          </div>
          
          <div class="grid grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in images" :key="idx" class="aspect-square rounded-2xl overflow-hidden shadow-sm group border border-slate-100">
              <img 
                :src="img" 
                :alt="'Store photo ' + (idx + 1)"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Testimonials -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-blue-400 font-bold tracking-wider uppercase text-sm mb-4">Reviews</h2>
            <h3 class="text-3xl sm:text-4xl font-extrabold mb-6">What the Community Says</h3>
            <div class="flex items-center justify-center gap-4">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="[i <= Math.floor(b?.review_rating || 0) ? 'text-amber-400 fill-amber-400' : 'text-slate-600']" class="size-6" />
              </div>
              <span class="text-2xl font-bold">{{ b?.review_rating || '4.5' }} / 5.0</span>
            </div>
            <p class="mt-4 text-slate-400">Based on {{ b?.review_count || 87 }} verified customer experiences</p>
          </div>
          
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in reviews" :key="rev.review_id" class="bg-slate-800 p-8 rounded-3xl border border-slate-700 h-full flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name" class="size-12 rounded-full border-2 border-slate-700" referrerpolicy="no-referrer" />
                <div v-else class="size-12 rounded-full bg-slate-700 flex items-center justify-center font-bold text-slate-300">
                  {{ rev.Name?.charAt(0) || 'C' }}
                </div>
                <div>
                  <h4 class="font-bold text-white">{{ rev.Name || 'Verified Customer' }}</h4>
                  <div class="flex items-center gap-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="[i <= (rev.Rating || 5) ? 'text-amber-400 fill-amber-400' : 'text-slate-600']" class="size-3" />
                  </div>
                </div>
              </div>
              <p class="text-slate-300 leading-relaxed mb-6 italic italic line-clamp-6">
                "{{ rev.Description || rev.text_original || rev.text_translated }}"
              </p>
              <div class="mt-auto pt-6 border-t border-slate-700/50 flex items-center justify-between text-xs text-slate-500">
                <span>{{ rev.When || 'Recent Review' }}</span>
                <span class="flex items-center gap-1"><UIcon name="i-lucide-check" class="size-3" /> Verified Visit</span>
              </div>
            </div>
          </div>
          
          <div v-if="b?.link" class="mt-16 text-center">
            <a :href="b.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-blue-400 hover:text-blue-300 font-semibold transition-colors">
              Read all reviews on Google Maps
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-3xl p-8 md:p-12 shadow-xl border border-blue-100 flex flex-col md:flex-row items-center justify-between gap-8">
            <div class="max-w-xl">
              <h3 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-4">Starting a new project?</h3>
              <p class="text-slate-600 text-lg">Visit us today or call to check our current inventory of lumber and hardware. We're here to help you get the right materials for the job.</p>
            </div>
            <div class="flex flex-wrap gap-4 shrink-0">
              <a :href="`tel:${b?.phone}`" class="px-8 py-4 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) transition-all shadow-lg flex items-center gap-2">
                <UIcon name="i-lucide-phone-call" class="size-5" />
                Call Now
              </a>
              <a href="#contact" class="px-8 py-4 bg-white text-(--brand-ink) font-bold rounded-xl hover:bg-slate-50 transition-all border border-blue-200 flex items-center gap-2">
                Send an Enquiry
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="hours" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <!-- Opening Hours -->
            <div>
              <h2 class="text-blue-600 font-bold tracking-wider uppercase text-sm mb-4">Visit Us</h2>
              <h3 class="text-3xl font-extrabold text-slate-900 mb-8 tracking-tight">Business Hours</h3>
              
              <div class="space-y-3">
                <div 
                  v-for="(ranges, day) in b?.open_hours" 
                  :key="day"
                  class="flex items-center justify-between p-4 rounded-xl border transition-colors"
                  :class="[todayDay === day ? 'bg-blue-50 border-blue-200 font-bold' : 'bg-white border-slate-100']"
                >
                  <div class="flex items-center gap-3">
                    <span class="w-24">{{ day }}</span>
                    <UBadge v-if="todayDay === day" size="sm" color="blue" variant="soft">Today</UBadge>
                  </div>
                  <span :class="[ranges[0] === 'Closed' ? 'text-rose-500' : 'text-slate-700']">
                    {{ Array.isArray(ranges) ? ranges[0] : 'Closed' }}
                  </span>
                </div>
              </div>
              
              <div v-if="b?.complete_address" class="mt-12 bg-slate-50 p-8 rounded-3xl border border-slate-100">
                <h4 class="font-bold text-slate-900 mb-4 flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-blue-600" />
                  Find Us At
                </h4>
                <p class="text-lg text-slate-700 mb-6">
                  {{ b.address }}
                </p>
                <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) font-bold flex items-center gap-2 hover:underline">
                  Get Driving Directions
                  <UIcon name="i-lucide-chevron-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Map -->
            <div class="h-full min-h-[400px] lg:min-h-full rounded-3xl overflow-hidden border border-slate-200 shadow-sm">
              <iframe
                v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                width="100%"
                height="100%"
                frameborder="0"
                scrolling="no"
                marginheight="0"
                marginwidth="0"
                loading="lazy"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&z=15&output=embed`"
                class="grayscale hover:grayscale-0 transition-all duration-700"
                title="Google Maps Location"
              ></iframe>
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center p-8 text-center">
                <div class="max-w-xs">
                  <UIcon name="i-lucide-map" class="size-12 text-slate-300 mx-auto mb-4" />
                  <p class="text-slate-500 font-medium">Map view unavailable. Please use the address provided.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-blue-600 font-bold tracking-wider uppercase text-sm mb-4">FAQ</h2>
            <h3 class="text-3xl font-extrabold text-slate-900">Common Questions</h3>
          </div>
          
          <div class="space-y-4">
            <UAccordion
              :items="[
                { label: 'What kind of hardware do you carry?', content: 'We stock a full range of building materials including lumber, fasteners, DIY house fixings, and hard-to-find hardware components that big-box retailers often miss.', defaultOpen: true },
                { label: 'Do you offer lumber delivery?', content: 'Please contact us directly at (559) 266-0271 to discuss material delivery options and current availability for your specific project.' },
                { label: 'Are you open on weekends?', content: 'Yes, we are open on Saturdays from 8:00 AM to 2:00 PM to help with your weekend home projects. We are closed on Sundays.' },
                { label: 'Do you help with screen repairs?', content: 'Yes, we provide window screen services. You can bring your screens in for repair or replacement by our knowledgeable staff.' },
                { label: 'Where is the store located?', content: 'We are located in the Edison neighborhood at 19 Fresno St, Fresno, CA 93706, a community-respected location serving the local area for years.' }
              ]"
              :ui="{ wrapper: 'bg-white rounded-2xl border border-slate-200 overflow-hidden', item: { padding: 'px-6 py-4' }, button: { padding: 'px-6 py-5', label: 'font-bold text-slate-900' } }"
            />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16">
            <div>
              <h2 class="text-blue-600 font-bold tracking-wider uppercase text-sm mb-4">Contact</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-8 tracking-tight">Get in Touch</h3>
              <p class="text-lg text-slate-600 mb-10">
                Whether you're a professional builder or a first-time DIYer, we're here to help. Reach out with your questions about inventory, pricing, or specific project needs.
              </p>
              
              <div class="space-y-8">
                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="size-12 bg-blue-50 text-blue-600 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Phone</h4>
                    <p class="text-slate-600 mb-2">Speak directly with our knowledgeable staff.</p>
                    <a :href="`tel:${b.phone}`" class="text-lg font-bold text-(--brand-ink) hover:underline">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b?.complete_address" class="flex items-start gap-4">
                  <div class="size-12 bg-blue-50 text-blue-600 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Store Location</h4>
                    <p class="text-slate-600 mb-2">Visit our well-stocked inventory in Fresno.</p>
                    <p class="text-lg font-bold text-slate-900">{{ b.address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 bg-blue-50 text-blue-600 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Family Owned & Respected</h4>
                    <p class="text-slate-600">A community institution for decades.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="mt-16 lg:mt-0">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-slate-200 shadow-xl">
                <h4 class="text-2xl font-bold text-slate-900 mb-2">Send a Message</h4>
                <p class="text-slate-500 mb-8">This form opens your email app with your message ready to send.</p>
                
                <form @submit.prevent="handleFormSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        type="text" 
                        required 
                        maxlength="100"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-hidden transition-all"
                        :class="{'border-rose-500 ring-rose-200': formErrors.name}"
                      />
                      <p v-if="formErrors.name" class="text-xs text-rose-500 font-medium">{{ formErrors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-hidden transition-all"
                        :class="{'border-rose-500 ring-rose-200': formErrors.email}"
                      />
                      <p v-if="formErrors.email" class="text-xs text-rose-500 font-medium">{{ formErrors.email }}</p>
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-hidden transition-all"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      rows="4" 
                      required 
                      maxlength="2000"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-hidden transition-all resize-none"
                      :class="{'border-rose-500 ring-rose-200': formErrors.message}"
                    ></textarea>
                    <p v-if="formErrors.message" class="text-xs text-rose-500 font-medium">{{ formErrors.message }}</p>
                  </div>

                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 px-8 bg-(--brand) text-white font-bold rounded-xl hover:bg-(--brand-dark) transition-all shadow-lg flex items-center justify-center gap-2 disabled:opacity-70 disabled:cursor-not-allowed"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    <span v-else>Prepare Email Enquiry</span>
                  </button>

                  <div aria-live="polite" class="mt-4">
                    <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 border border-emerald-200 rounded-xl text-emerald-800 text-sm">
                      <p class="font-bold flex items-center gap-2 mb-1">
                        <UIcon name="i-lucide-check-circle" class="size-4" />
                        Email Application Opened
                      </p>
                      <p>Your email app should have opened with your message ready. If it did not, please email us directly at <span class="font-bold">{{ b?.emails?.[0] || 'countrywidebuilds@example.com' }}</span>.</p>
                    </div>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-16 border-t border-slate-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="lg:col-span-1">
            <span class="text-2xl font-bold text-white mb-6 block">{{ businessName }}</span>
            <p class="text-sm leading-relaxed mb-6">
              Fresno's community-respected hardware and lumber store. Family-owned and dedicated to providing expert advice and hard-to-find materials.
            </p>
            <div class="flex gap-4">
              <a :href="b?.link" target="_blank" rel="noopener noreferrer" class="p-2 bg-white/5 rounded-lg hover:bg-white/10 text-white transition-colors">
                <UIcon name="i-lucide-map" class="size-5" />
                <span class="sr-only">Maps</span>
              </a>
            </div>
          </div>
          
          <div>
            <h5 class="text-white font-bold mb-6">Quick Links</h5>
            <ul class="space-y-4 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>
          
          <div>
            <h5 class="text-white font-bold mb-6">Our Store</h5>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-slate-600 shrink-0 mt-0.5" />
                <span>{{ b?.address }}</span>
              </li>
              <li v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-slate-600 shrink-0" />
                <span>{{ b.phone }}</span>
              </li>
              <li class="flex items-start gap-2 text-rose-400 font-medium">
                <UIcon name="i-lucide-calendar" class="size-4 shrink-0 mt-0.5" />
                <span>Open Mon-Fri: 8am-5pm<br>Sat: 8am-2pm<br>Sun: Closed</span>
              </li>
            </ul>
          </div>

          <div>
            <h5 class="text-white font-bold mb-6">Top Categories</h5>
            <div class="flex flex-wrap gap-2">
              <UBadge v-for="cat in (b?.categories || ['Hardware', 'Lumber'])" :key="cat" color="slate" variant="soft">{{ cat }}</UBadge>
              <UBadge color="slate" variant="soft">Building Supplies</UBadge>
              <UBadge color="slate" variant="soft">DIY Home Repair</UBadge>
              <UBadge color="slate" variant="soft">Hard-to-find Hardware</UBadge>
            </div>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span class="hover:text-white cursor-help" title="Wheelchair Accessible Storefront">Accessibility Compliant</span>
            <span>Family-Owned & Operated</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] shadow-[0_-8px_20px_rgba(0,0,0,0.1)]">
      <div class="flex gap-3">
        <a :href="`tel:${b?.phone}`" class="flex-1 bg-(--brand) text-white py-3 px-4 rounded-xl font-bold text-center flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </a>
        <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" target="_blank" rel="noopener noreferrer" class="flex-1 bg-slate-900 text-white py-3 px-4 rounded-xl font-bold text-center flex items-center justify-center gap-2">
          <UIcon name="i-lucide-map-pin" class="size-5" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  scroll-behavior: smooth;
}

/* Base typography refinements */
body {
  font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
}

h1, h2, h3, h4 {
  text-wrap: balance;
}

/* Custom scrollbar for brand color */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #f8fafc;
}

::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #1e40af;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
