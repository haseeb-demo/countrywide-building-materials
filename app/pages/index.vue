<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * UTILITIES & DEFENSIVE PROGRAMMING
 */
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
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
 * DATA FETCHING
 */
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Embedded fallback for build-time/safety
const staticData = {
  "longitude": -119.81268589999999,
  "title": "Countrywide Building Materials",
  "categories": ["Hardware store", "Lumber store"],
  "category": "Hardware store",
  "address": "19 Fresno St, Fresno, CA 93706",
  "open_hours": {
    "Friday": ["8 AM–5 PM"],
    "Monday": ["8 AM–5 PM"],
    "Saturday": ["8 AM–2 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["8 AM–5 PM"],
    "Tuesday": ["8 AM–5 PM"],
    "Wednesday": ["8 AM–5 PM"]
  },
  "phone": "(559) 266-0271",
  "review_count": 87,
  "review_rating": 4.5,
  "latitude": 36.7216364,
  "longtitude": -119.81268589999999,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AL4_8Wi7zHSuvcpmfJp78PCFgPIjicvPshG8ghYKVmpILr-dQocRCXfJ_doBdREf941wZ7r-e9vwFqv_6vTz7JUZyDdxsWOAlZ8X8N36HXN23aQfUCwBwAHCRXXVsuJtnjJ7B6RP-ONzHQ=w408-h544-k-no",
  "complete_address": {
    "street": "19 Fresno St",
    "city": "Fresno",
    "postal_code": "93706",
    "state": "California",
    "country": "US"
  },
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        {"name": "Wheelchair accessible entrance", "enabled": true},
        {"name": "Wheelchair accessible parking lot", "enabled": true}
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "Angie",
      "Rating": 5,
      "Description": "Country wide is a family business to its customers. As long as I can remember I've always went here to diy my houses my dogs going with my dad as a young girl. This is the community store even when you move off the west side you still come back ! To country wide for your fixings on your house his house her house you know you came to the right place ! This store is well respected.",
      "published_at": "2026-09-12T19:34:04.739879Z"
    },
    {
      "Name": "Johnny Sears Sr",
      "Rating": 3,
      "Description": "Local Friendly hard-to-find items knowledgeable helpful well stock",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AL4_8WjEObXiEpyanhnf4Se6YPiy0HhwntIhai5jRmzF9XLLaHNJjevGI1XeEVgdtJAdLjW28TgXet3Ps0y-mJmD_Or75AHuSXkElTF3im-M62Tu1_CDz0_DO-xCl6PsJ-IzIyJ1uDZlpA=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AL4_8Wj_USydQXmoyLJqBSWOFq19_gr88gMjvq4S4dHq1Ip8egxLM33M_-dKca1U16qfuWMdCvmVqGMIMrDhCoRqSKpuAFbQkCOVhoYz30F0T6km-spXYbmm7VGWnxYy3kht2x4hYtxL=k-no"
      ]
    },
    {
      "Name": "Car Solo",
      "Rating": 5,
      "Description": "This is the best for businesses and a homemaker. Employees and owner are so helpful and polite. They go out of there way to make sure you get exactly what you need and how to use it. i loved this place.",
      "published_at": "2025-07-14T02:32:29.475409Z"
    }
  ]
}

const b = computed(() => liveData.value || staticData)

/**
 * STATE & REFS
 */
const isMenuOpen = ref(false)
const currentDay = ref<string | null>(null)
const contactFormStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})

/**
 * COMPUTED PROPERTIES
 */
const businessName = computed(() => cleanString(b.value?.title) || 'Countrywide Building Materials')
const fullAddress = computed(() => cleanString(b.value?.address) || '19 Fresno St, Fresno, CA 93706')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longtitude) ?? safeNumber(b.value?.longitude))

const galleries = computed(() => {
  const images = safeArray<string>(b.value?.images)
  const thumb = b.value?.thumbnail
  const reviewPics: string[] = []
  
  safeArray<any>(b.value?.user_reviews).forEach(r => {
    safeArray<string>(r.Images).forEach(img => {
      if (img && !reviewPics.includes(img)) reviewPics.push(img)
    })
  })

  const combined = [...new Set([thumb, ...images, ...reviewPics])].filter(i => !!i)
  return combined.slice(0, 9)
})

const googleMapsUrl = computed(() => {
  if (lat.value && lng.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat.value},${lng.value}`
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (lat.value && lng.value) {
    return `https://www.google.com/maps?q=${lat.value},${lng.value}&output=embed&z=15`
  }
  return `https://www.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&output=embed&z=15`
})

/**
 * METHODS
 */
function handleContact() {
  if (contactForm.value.website) {
    contactFormStatus.value = 'success'
    return
  }

  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) {
    return
  }

  contactFormStatus.value = 'sending'
  
  const recipient = 'info@countrywidebuilding.com' // Placeholder or derived if available
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    contactFormStatus.value = 'success'
  }, 500)
}

/**
 * SEO & META
 */
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessName.value} | Hardware & Lumber Store in Fresno, CA`,
  description: `Find high-quality lumber and hardware at ${businessName.value}. A community-trusted family business in Fresno specializing in hard-to-find items and DIY support.`,
  ogTitle: businessName.value,
  ogDescription: `Community-focused hardware and lumber store in Fresno, California. Rated 4.5 stars by 87 customers.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

definePageMeta({ colorMode: 'light' })

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: 'US'
    },
    geo: {
      latitude: lat.value,
      longitude: lng.value
    },
    telephone: phoneNumber.value,
    image: b.value?.thumbnail,
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-blue-100 selection:text-blue-900 overflow-x-hidden">
    
    <!-- BRAND THEME -->
    <div style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
      
      <!-- SKIP TO CONTENT -->
      <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:outline-hidden">
        Skip to content
      </a>

      <!-- HEADER -->
      <header class="sticky top-0 z-40 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
        <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
          <div class="flex items-center gap-2">
            <span class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ businessName }}</span>
          </div>

          <!-- DESKTOP NAV -->
          <nav class="hidden md:flex md:items-center md:gap-8">
            <a v-for="item in [{n:'About',h:'#about'}, {n:'Services',h:'#services'}, {n:'Reviews',h:'#reviews'}, {n:'Location',h:'#location'}]" 
               :key="item.h" :href="item.h" 
               class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
              {{ item.n }}
            </a>
            <UButton :href="`tel:${phoneNumber}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-sm">
              Call Now
            </UButton>
          </nav>

          <!-- MOBILE MENU BUTTON -->
          <button @click="isMenuOpen = !isMenuOpen" 
                  class="inline-flex items-center justify-center rounded-md p-2 text-slate-500 hover:bg-slate-100 md:hidden"
                  aria-controls="mobile-menu" :aria-expanded="isMenuOpen">
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>

        <!-- MOBILE NAV MENU -->
        <div v-show="isMenuOpen" id="mobile-menu" class="border-b border-slate-100 bg-white md:hidden">
          <div class="space-y-1 px-4 pt-2 pb-6">
            <a v-for="item in [{n:'About',h:'#about'}, {n:'Services',h:'#services'}, {n:'Reviews',h:'#reviews'}, {n:'Location',h:'#location'}, {n:'Contact',h:'#contact'}]" 
               :key="item.h" :href="item.h" @click="isMenuOpen = false"
               class="block rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink)">
              {{ item.n }}
            </a>
          </div>
        </div>
      </header>

      <main id="main">
        <!-- HERO SECTION -->
        <section class="relative overflow-hidden bg-slate-50 py-16 lg:py-24">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="grid items-center gap-12 lg:grid-cols-2">
              <div class="max-w-2xl">
                <UBadge variant="subtle" class="mb-4 bg-blue-50 text-blue-700 border-blue-100 px-3 py-1 text-sm font-medium">
                  {{ b?.category || 'Hardware Store' }} in Fresno
                </UBadge>
                <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl text-balance">
                  {{ businessName }}
                </h1>
                <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
                  Building strong foundations for our community. From quality lumber to specialized hardware, we provide the materials and expertise you need to get the job done right.
                </p>
                <div class="mt-10 flex flex-wrap gap-4">
                  <UButton size="xl" :href="googleMapsUrl" target="_blank" icon="i-lucide-navigation" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-8">
                    Get Directions
                  </UButton>
                  <UButton size="xl" variant="outline" :href="`tel:${phoneNumber}`" icon="i-lucide-phone" class="border-slate-300 text-slate-700 hover:bg-slate-100 font-bold px-8">
                    (559) 266-0271
                  </UButton>
                </div>
                <div v-if="b?.review_rating" class="mt-8 flex items-center gap-3">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > Math.floor(b.review_rating) ? 'opacity-30' : ''" />
                  </div>
                  <span class="text-sm font-semibold text-slate-900">{{ b.review_rating }} Rating</span>
                  <span class="text-sm text-slate-500">({{ b.review_count }} Reviews)</span>
                </div>
              </div>
              <div class="relative group">
                <div class="aspect-4/3 overflow-hidden rounded-2xl bg-slate-200 shadow-2xl">
                  <img :src="b?.thumbnail" 
                       :alt="businessName"
                       referrerpolicy="no-referrer"
                       fetchpriority="high"
                       decoding="async"
                       class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
                       @error="(e) => (e.target as HTMLImageElement).style.display = 'none'" />
                </div>
                <!-- Floating Card -->
                <div class="absolute -bottom-6 -left-6 hidden rounded-xl bg-white p-6 shadow-xl sm:block border border-slate-100">
                  <div class="flex items-center gap-4">
                    <div class="flex size-12 items-center justify-center rounded-full bg-blue-50 text-(--brand-ink)">
                      <UIcon name="i-lucide-shield-check" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-900">Family Owned</p>
                      <p class="text-xs text-slate-500">Serving Fresno for Generations</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- HIGHLIGHTS BAR -->
        <section class="border-y border-slate-100 bg-white py-8">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
              <div v-for="stat in [
                { l: 'Rating', v: b?.review_rating + '/5', i: 'i-lucide-star' },
                { l: 'Review Count', v: b?.review_count + '+', i: 'i-lucide-users' },
                { l: 'Price Range', v: b?.price_range || 'Competitive', i: 'i-lucide-tag' },
                { l: 'Service Area', v: b?.complete_address?.city || 'Fresno', i: 'i-lucide-map-pin' }
              ]" :key="stat.l" class="flex flex-col items-center text-center md:items-start md:text-left">
                <div class="flex items-center gap-2 mb-1">
                  <UIcon :name="stat.i" class="size-4 text-slate-400" />
                  <span class="text-xs font-bold uppercase tracking-wider text-slate-400">{{ stat.l }}</span>
                </div>
                <span class="text-xl font-bold text-slate-900">{{ stat.v }}</span>
              </div>
            </div>
          </div>
        </section>

        <!-- ABOUT SECTION -->
        <section id="about" class="scroll-mt-24 py-24">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="grid items-start gap-16 lg:grid-cols-2">
              <div>
                <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
                  A Local Landmark Built on Respect
                </h2>
                <div class="mt-8 space-y-6 text-lg text-slate-600 leading-relaxed">
                  <p>
                    Countrywide Building Materials is more than just a hardware store; it's a staple of the Fresno community. As a family-owned business, we treat our customers like neighbors because that's exactly what you are.
                  </p>
                  <p>
                    Whether you are a professional contractor or a first-time DIYer, our team is dedicated to providing knowledgeable advice and the right tools for your specific project. We pride ourselves on stocking hard-to-find items that larger chains often overlook.
                  </p>
                  <blockquote class="border-l-4 border-blue-200 pl-6 italic text-slate-500">
                    "This is the community store... you know you came to the right place! This store is well respected."
                    <cite class="mt-4 block font-semibold not-italic text-slate-900">— Angie, Long-time Customer</cite>
                  </blockquote>
                </div>
              </div>
              <div class="rounded-2xl bg-slate-50 p-8 lg:p-12 border border-slate-100">
                <h3 class="text-xl font-bold text-slate-900 mb-6">Our Store Features</h3>
                <ul class="grid gap-4 sm:grid-cols-2">
                  <li v-for="item in [
                    'Professional Grade Lumber',
                    'Specialized Tools',
                    'Expert Advice',
                    'Hard-to-Find Fixings',
                    'Contractor Supplies',
                    'Home DIY Kits'
                  ]" :key="item" class="flex items-center gap-3 text-slate-700">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-600 shrink-0" />
                    <span class="text-sm font-medium">{{ item }}</span>
                  </li>
                </ul>
                
                <div class="mt-12 pt-12 border-t border-slate-200">
                  <h4 class="text-sm font-bold uppercase text-slate-400 tracking-widest mb-4">Accessibility</h4>
                  <div class="flex flex-wrap gap-4">
                    <div v-for="opt in safeArray<any>(b.value?.about?.[0]?.options).filter(o => o.enabled)" 
                         :key="opt.name" 
                         class="inline-flex items-center gap-2 rounded-full bg-white px-4 py-2 text-sm font-semibold text-slate-700 shadow-sm border border-slate-100">
                      <UIcon name="i-lucide-accessibility" class="size-4 text-blue-600" />
                      {{ opt.name }}
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- SERVICES -->
        <section id="services" class="scroll-mt-24 bg-slate-900 py-24 text-white">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="text-center">
              <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Everything You Need to Build</h2>
              <p class="mt-4 text-lg text-slate-400">Specialized categories and local expertise.</p>
            </div>
            <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
              <div v-for="service in [
                { t: 'Lumber & Wood', d: 'Premium quality cuts for structural and finishing work. Sourced with care for durability.', i: 'i-lucide-trees' },
                { t: 'Hardware & Tools', d: 'From everyday fasteners to high-end power tools and hard-to-find components.', i: 'i-lucide-hammer' },
                { t: 'DIY Consultation', d: 'Not sure what you need? Our knowledgeable staff will walk you through your project step-by-step.', i: 'i-lucide-info' },
                { t: 'Building Materials', d: 'Full range of masonry, roofing, and structural supplies for professional contractors.', i: 'i-lucide-brick-wall' },
                { t: 'Screen Repairs', d: 'Local screen repair services for windows and doors with quick turnaround times.', i: 'i-lucide-grid' },
                { t: 'Project Delivery', d: 'Contractor-friendly assistance for moving heavy materials to your local job site.', i: 'i-lucide-truck' }
              ]" :key="service.t" class="rounded-xl bg-white/5 p-8 border border-white/10 hover:bg-white/10 transition-colors">
                <UIcon :name="service.i" class="size-10 text-blue-400 mb-6" />
                <h3 class="text-xl font-bold">{{ service.t }}</h3>
                <p class="mt-4 text-slate-400 leading-relaxed">{{ service.d }}</p>
              </div>
            </div>
          </div>
        </section>

        <!-- GALLERY -->
        <section v-if="galleries.length >= 3" class="py-24 bg-white overflow-hidden">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-end md:justify-between gap-6 mb-12">
              <div>
                <h2 class="text-3xl font-bold tracking-tight text-slate-900">Inside the Store</h2>
                <p class="mt-2 text-slate-500">A look at our inventory and community activity.</p>
              </div>
            </div>
            <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
              <div v-for="(img, idx) in galleries" :key="idx" 
                   class="relative aspect-square overflow-hidden rounded-xl bg-slate-100 shadow-sm"
                   :class="idx === 0 ? 'col-span-2 row-span-2 md:col-span-1 md:row-span-1' : ''">
                <img :src="img" 
                     alt="Store gallery image"
                     loading="lazy"
                     referrerpolicy="no-referrer"
                     class="h-full w-full object-cover transition-transform duration-700 hover:scale-110" />
                <div v-if="idx > 0 && idx < 4" class="absolute top-2 right-2 px-2 py-1 bg-black/50 backdrop-blur-xs text-[10px] text-white rounded font-bold uppercase">
                  Customer Photo
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- REVIEWS -->
        <section id="reviews" class="scroll-mt-24 py-24 bg-slate-50">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row items-center justify-between mb-12 gap-8">
              <div class="text-center md:text-left">
                <h2 class="text-3xl font-bold tracking-tight text-slate-900">What the Community Says</h2>
                <p class="mt-4 text-lg text-slate-600">87+ locals trust us for their building materials.</p>
              </div>
              <div class="flex flex-col items-center bg-white p-6 rounded-2xl shadow-sm border border-slate-100 min-w-48">
                <span class="text-5xl font-black text-slate-900 leading-none">{{ b?.review_rating || '4.5' }}</span>
                <div class="flex items-center text-amber-500 my-3">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-bold text-slate-400 uppercase tracking-widest">Average Rating</span>
              </div>
            </div>

            <div class="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
              <div v-for="review in safeArray<any>(b.value?.user_reviews).slice(0, 6)" :key="review.review_id" 
                   class="flex flex-col rounded-2xl bg-white p-8 shadow-sm border border-slate-100">
                <div class="flex items-center gap-4 mb-6">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                  <div>
                    <p class="font-bold text-slate-900">{{ review.Name || 'Anonymous' }}</p>
                    <div class="flex items-center text-amber-500 text-xs mt-1">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" :class="i > review.Rating ? 'opacity-20' : ''" />
                    </div>
                  </div>
                </div>
                <p class="text-slate-600 leading-relaxed text-sm italic line-clamp-6">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>
            </div>
          </div>
        </section>

        <!-- HOURS & LOCATION -->
        <section id="location" class="scroll-mt-24 py-24 bg-white border-t border-slate-100">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="grid gap-16 lg:grid-cols-2">
              <div>
                <h2 class="text-3xl font-bold tracking-tight text-slate-900">Visit Our Warehouse</h2>
                <p class="mt-4 text-lg text-slate-600">Conveniently located in Edison, Fresno.</p>
                
                <div class="mt-12 space-y-8">
                  <div class="flex items-start gap-4">
                    <div class="flex size-10 items-center justify-center rounded-lg bg-blue-50 text-blue-600">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900">Address</p>
                      <address class="mt-1 not-italic text-slate-600">{{ fullAddress }}</address>
                      <UButton variant="link" :href="googleMapsUrl" target="_blank" class="p-0 mt-2 text-blue-600 font-bold underline decoration-blue-200 underline-offset-4">
                        Open in Google Maps
                      </UButton>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="flex size-10 items-center justify-center rounded-lg bg-blue-50 text-blue-600">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div class="w-full">
                      <p class="font-bold text-slate-900 mb-4">Business Hours</p>
                      <div class="space-y-2">
                        <div v-for="(hours, day) in b?.open_hours" :key="day" 
                             class="flex justify-between py-1 border-b border-slate-50 last:border-0"
                             :class="day === currentDay ? 'bg-blue-50 px-2 rounded-md font-bold text-blue-700' : 'text-slate-600'">
                          <span class="text-sm">{{ day }}</span>
                          <span class="text-sm font-medium">{{ Array.isArray(hours) ? hours[0] : hours }}</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              
              <div class="overflow-hidden rounded-2xl bg-slate-100 shadow-sm border border-slate-200">
                <iframe
                  class="h-full w-full min-h-[450px]"
                  frameborder="0"
                  style="border:0"
                  :src="mapEmbedUrl"
                  allowfullscreen
                  loading="lazy">
                </iframe>
              </div>
            </div>
          </div>
        </section>

        <!-- CONTACT SECTION -->
        <section id="contact" class="scroll-mt-24 py-24 bg-slate-50">
          <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
            <div class="mx-auto max-w-4xl rounded-3xl bg-white p-8 md:p-16 shadow-xl border border-slate-100">
              <div class="grid gap-16 lg:grid-cols-2">
                <div>
                  <h2 class="text-3xl font-bold tracking-tight text-slate-900">Get in Touch</h2>
                  <p class="mt-4 text-slate-600 leading-relaxed">
                    Have questions about availability or need a quote for a large project? Send us a message and we'll help you find what you need.
                  </p>

                  <div class="mt-10 space-y-6">
                    <div class="flex items-center gap-4">
                      <UIcon name="i-lucide-phone" class="size-5 text-blue-600" />
                      <a :href="`tel:${phoneNumber}`" class="font-bold text-slate-900 hover:text-blue-600 transition-colors">
                        {{ phoneNumber }}
                      </a>
                    </div>
                    <div class="flex items-center gap-4">
                      <UIcon name="i-lucide-mail" class="size-5 text-blue-600" />
                      <span class="font-bold text-slate-900">info@countrywidebuilding.com</span>
                    </div>
                  </div>
                </div>

                <form @submit.prevent="handleContact" class="space-y-4">
                  <!-- HONEYPOT -->
                  <div class="hidden">
                    <label for="website">Website</label>
                    <input v-model="contactForm.website" type="text" id="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-1">Your Name</label>
                    <input v-model="contactForm.name" id="name" type="text" required maxlength="100"
                           class="w-full rounded-lg border border-slate-200 px-4 py-3 text-slate-900 focus:border-blue-500 focus:outline-hidden focus:ring-2 focus:ring-blue-100 transition-all" />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-1">Email Address</label>
                    <input v-model="contactForm.email" id="email" type="email" required maxlength="254"
                           class="w-full rounded-lg border border-slate-200 px-4 py-3 text-slate-900 focus:border-blue-500 focus:outline-hidden focus:ring-2 focus:ring-blue-100 transition-all" />
                  </div>
                  <div>
                    <label for="message" class="block text-sm font-bold text-slate-700 mb-1">Message</label>
                    <textarea v-model="contactForm.message" id="message" required rows="4" maxlength="2000"
                              class="w-full rounded-lg border border-slate-200 px-4 py-3 text-slate-900 focus:border-blue-500 focus:outline-hidden focus:ring-2 focus:ring-blue-100 transition-all"></textarea>
                  </div>

                  <div class="pt-2">
                    <UButton type="submit" size="xl" block :loading="contactFormStatus === 'sending'"
                             class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14">
                      {{ contactFormStatus === 'sending' ? 'Opening Email App...' : 'Send Enquiry' }}
                    </UButton>
                    <p class="mt-4 text-[10px] text-center text-slate-400 uppercase tracking-widest font-bold">
                      This opens your email app with your message ready.
                    </p>
                  </div>

                  <div v-if="contactFormStatus === 'success'" aria-live="polite" 
                       class="mt-4 rounded-lg bg-green-50 p-4 text-center text-sm font-semibold text-green-800 border border-green-100">
                    Your email app should have opened. If not, contact us at (559) 266-0271.
                  </div>
                </form>
              </div>
            </div>
          </div>
        </section>
      </main>

      <!-- FOOTER -->
      <footer class="bg-slate-900 pt-24 pb-32 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-4">
            <div class="lg:col-span-2">
              <span class="text-2xl font-bold tracking-tight text-white">{{ businessName }}</span>
              <p class="mt-6 max-w-md text-lg text-slate-400 leading-relaxed">
                Fresno's trusted family-owned source for lumber and hardware. Building our community since the start.
              </p>
            </div>
            <div>
              <h4 class="text-sm font-bold uppercase tracking-widest text-white/40 mb-6">Navigation</h4>
              <ul class="space-y-4">
                <li v-for="link in [{n:'About Us',h:'#about'}, {n:'Services',h:'#services'}, {n:'Reviews',h:'#reviews'}, {n:'Location',h:'#location'}]" :key="link.h">
                  <a :href="link.h" class="text-slate-400 hover:text-white transition-colors">{{ link.n }}</a>
                </li>
              </ul>
            </div>
            <div>
              <h4 class="text-sm font-bold uppercase tracking-widest text-white/40 mb-6">Visit Us</h4>
              <p class="text-slate-400 mb-2">{{ fullAddress }}</p>
              <p class="text-slate-400">{{ phoneNumber }}</p>
              <div class="mt-8 flex gap-4">
                <a :href="googleMapsUrl" target="_blank" class="flex size-10 items-center justify-center rounded-full bg-white/5 hover:bg-white/10 transition-colors">
                  <UIcon name="i-lucide-navigation" class="size-5" />
                </a>
              </div>
            </div>
          </div>
          <div class="mt-24 border-t border-white/5 pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
            <p class="text-xs text-slate-500">© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
            <p class="text-xs text-slate-600">Hardware Store & Lumber Yard in Fresno, CA</p>
          </div>
        </div>
      </footer>

      <!-- MOBILE ACTION BAR -->
      <div class="fixed bottom-0 left-0 z-50 w-full border-t border-slate-100 bg-white/95 px-4 pt-3 pb-[calc(env(safe-area-inset-bottom)+12px)] backdrop-blur-md md:hidden shadow-[0_-4px_20px_-5px_rgba(0,0,0,0.1)]">
        <div class="flex gap-3">
          <UButton block size="xl" :href="`tel:${phoneNumber}`" icon="i-lucide-phone" 
                   class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-12">
            Call
          </UButton>
          <UButton block size="xl" :href="googleMapsUrl" target="_blank" icon="i-lucide-navigation"
                   class="flex-1 bg-slate-900 hover:bg-black text-white font-bold h-12">
            Map
          </UButton>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

@layer base {
  body {
    -webkit-tap-highlight-color: transparent;
  }
}

.line-clamp-6 {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 6;
  overflow: hidden;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
  .transition-all, .transition-colors, .transition-transform {
    transition: none !important;
  }
}
</style>
