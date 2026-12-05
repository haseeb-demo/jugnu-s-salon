<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage, 
  defineWebSite, 
  defineOgImage 
} from '#imports'

/**
 * ARCHETYPE: Beauty & Hair Salon
 * BRAND IDENTITY: Premium, sophisticated, glow-focused (Jugnu = Firefly/Glow)
 * PRIMARY ACTION: Phone Call / Appointment
 */

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => ({
    title: "Jugnu's Salon",
    category: "Beauty salon",
    categories: ["Beauty salon", "Hair salon", "Nail salon"],
    description: "Premium beauty, hair, and nail artistry located in the heart of Jinnah Super Market, Islamabad.",
    address: "P393+FPG Jugnu's Salon, Jinnah super, Market Bhittai Rd, F-7 Markaz, Islamabad, Pakistan",
    phone: "+92 51 2654443",
    review_count: 1314,
    review_rating: 4.3,
    thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLekHRWQFpx8wBSseutSkEqB5sjk4iNS4nkAhCR_IGLTf4YvOz1zg_2HfkFUKFd7uErjToM7wmiZau4SEUbw40KaSQKs8yUuIZ_JqZZ36IakQZX3hwq-7UDLmqbWupRnuEfJOH2X=w408-h725-k-no",
    latitude: 33.718672999999995,
    longitude: 73.054323,
    timezone: "Asia/Karachi",
    open_hours: {
      "Monday": ["10:30 AM–8 PM"],
      "Tuesday": ["10:30 AM–8 PM"],
      "Wednesday": ["10:30 AM–8 PM"],
      "Thursday": ["10:30 AM–8 PM"],
      "Friday": ["10:30 AM–8 PM"],
      "Saturday": ["10:30 AM–8 PM"],
      "Sunday": ["8:30 AM–8 PM"]
    },
    user_reviews: [
      {
        Name: "Sehrish Magsi",
        Rating: 5,
        text_original: "I had such a lovely experience at Jugnu’s salon F7 ! I got a layered haircut with curtain bangs, and I absolutely loved how it turned out. The hairstylist did an amazing job.",
        published_at: "2026-09-20T02:45:56Z"
      },
      {
        Name: "hadiya nadeem",
        Rating: 5,
        text_original: "I had my gel nails done at Jugnu F7 by Shakila and I absolutely loved the experience! 🤍 She was so professional, gentle and attentive to every little detail.",
        published_at: "2026-08-31T09:50:31Z"
      },
      {
        Name: "Malaika Khokhar",
        Rating: 5,
        text_original: "Got my party makeup done by MUA Sahil for three events and i truly loved my experience! He did an amazing job.",
        published_at: "2026-11-09T17:12:21Z"
      }
    ]
  })
})

const b = computed(() => live.value)

// --- Helper Functions ---
function cleanString(val: any): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

function formatPhone(phone: string) {
  return phone.replace(/\s+/g, '')
}

// --- Logic: Time and Status ---
const isMounted = ref(false)
const todayDay = ref('')
onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const hoursToday = computed(() => {
  if (!todayDay.value || !b.value?.open_hours) return null
  const h = b.value.open_hours[todayDay.value as keyof typeof b.value.open_hours]
  return Array.isArray(h) ? h[0] : null
})

// --- SEO & Meta ---
const pageTitle = `${b.value?.title || 'Jugnu\'s Salon'} | ${b.value?.category || 'Beauty Salon'} in Islamabad`
const pageDesc = b.value?.description || `Visit ${b.value?.title} in Jinnah Super, F-7 Markaz for premium hair, nails, and makeup artistry. Rated ${b.value?.review_rating} stars by our community.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  bodyAttrs: { class: 'antialiased text-slate-900 bg-white' }
})

useSchemaOrg([
  defineWebSite({ name: "Jugnu's Salon" }),
  defineWebPage(),
  defineLocalBusiness({
    "@type": "HealthAndBeautyBusiness",
    name: b.value?.title,
    image: b.value?.thumbnail,
    address: {
      "@type": "PostalAddress",
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      postalCode: b.value?.complete_address?.postal_code || '46000',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      "@type": "GeoCoordinates",
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    priceRange: '$$',
    aggregateRating: b.value?.review_rating ? {
      "@type": "AggregateRating",
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// --- State: UI ---
const isMobileMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// --- State: Form ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formErrors = ref<Record<string, string>>({})

function validateForm() {
  const errors: Record<string, string> = {}
  if (!formData.value.name.trim()) errors.name = 'Name is required'
  if (!formData.value.email.trim() || !/^\S+@\S+\.\S+$/.test(formData.value.email)) errors.email = 'Valid email is required'
  if (!formData.value.message.trim()) errors.message = 'Message is required'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

async function handleFormSubmit() {
  if (!validateForm()) return
  if (formData.value.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@jugnusalon.example'
  const subject = encodeURIComponent(`Enquiry from ${formData.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  formStatus.value = 'success'
}

// --- Computed: Images ---
const galleryImages = computed(() => {
  const imgs = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) imgs.push(...b.value.images)
  
  // Add unique customer photos
  const customerImgs = (b.value?.user_reviews || [])
    .flatMap(r => Array.isArray(r.Images) ? r.Images : [])
    .filter(url => !!url)
    
  imgs.push(...customerImgs)
  return [...new Set(imgs)].slice(0, 8)
})

// --- Computed: Reviews ---
const displayReviews = computed(() => {
  return (b.value?.user_reviews || [])
    .filter(r => (r.Description || r.text_original) && r.Rating >= 4)
    .slice(0, 6)
})
</script>

<template>
  <div class="selection:bg-(--brand-soft) selection:text-(--brand-ink)" 
       style="--brand: #d4a373; --brand-dark: #bc8a5f; --brand-soft: #fefae0; --brand-ink: #604439;">
    
    <!-- Header -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100 h-20">
      <div class="max-w-7xl mx-auto px-4 h-full flex items-center justify-between">
        <a href="#" class="text-2xl font-serif font-bold text-slate-900 flex items-center gap-2">
          <span class="w-8 h-8 rounded-full bg-(--brand) flex items-center justify-center text-white text-xs">J</span>
          {{ b?.title || "Jugnu's Salon" }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton v-if="b?.phone" :to="`tel:${formatPhone(b.phone)}`" 
                   color="black" variant="solid" size="lg" 
                   class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6">
            Call to Book
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button class="md:hidden p-2 text-slate-600" @click="isMobileMenuOpen = true" aria-label="Open menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>
    </header>

    <!-- Mobile Nav Overlay -->
    <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0" enter-to-class="opacity-100"
                leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100" leave-to-class="opacity-0">
      <div v-if="isMobileMenuOpen" class="fixed inset-0 z-100 bg-white flex flex-col">
        <div class="h-20 px-4 flex items-center justify-between border-b">
          <span class="text-xl font-serif font-bold">{{ b?.title }}</span>
          <button @click="isMobileMenuOpen = false" class="p-2"><UIcon name="i-lucide-x" class="size-6" /></button>
        </div>
        <div class="p-6 flex flex-col gap-6">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" 
             @click="isMobileMenuOpen = false"
             class="text-2xl font-medium text-slate-900">
            {{ link.name }}
          </a>
          <UButton v-if="b?.phone" :to="`tel:${formatPhone(b.phone)}`" block size="xl"
                   class="bg-(--brand) text-white mt-4">
            Call for Appointment
          </UButton>
        </div>
      </div>
    </Transition>

    <main id="content">
      <!-- Hero -->
      <section class="relative pt-40 pb-20 md:pt-52 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10">
            <UBadge v-if="b?.category" variant="soft" class="bg-(--brand-soft) text-(--brand-ink) rounded-full px-4 py-1 mb-6">
              {{ b.category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-serif font-bold text-slate-900 leading-tight mb-6">
              Reveal Your Natural <span class="text-(--brand-ink)">Radiance</span>
            </h1>
            <p class="text-xl text-slate-600 mb-8 max-w-lg leading-relaxed">
              Experience Islamabad's premier beauty destination in Jinnah Super. 
              From expert hair artistry to meticulous nail care, we define modern elegance.
            </p>
            <div class="flex flex-wrap gap-4">
              <UButton v-if="b?.phone" :to="`tel:${formatPhone(b.phone)}`" size="xl"
                       class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-10 h-14">
                Book an Appointment
              </UButton>
              <UButton href="#location" variant="outline" size="xl"
                       class="rounded-full px-10 h-14 text-slate-900 border-slate-200">
                Get Directions
              </UButton>
            </div>
            
            <div v-if="b?.review_rating" class="mt-10 flex items-center gap-4 py-4 border-t border-slate-100">
              <div class="flex gap-0.5">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       class="size-5" :class="i <= Math.floor(b.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
              </div>
              <span class="text-sm font-medium text-slate-700">
                {{ b.review_rating }} / 5 from {{ b.review_count }} local clients
              </span>
            </div>
          </div>

          <div class="relative lg:h-[600px]">
            <div class="absolute -top-12 -right-12 w-64 h-64 bg-(--brand-soft) rounded-full blur-3xl opacity-50"></div>
            <div class="relative h-full rounded-3xl overflow-hidden shadow-2xl bg-slate-100">
              <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="b.title" 
                   fetchpriority="high" loading="eager" decoding="async"
                   class="w-full h-full object-cover"
                   referrerpolicy="no-referrer">
              <div v-else class="w-full h-full flex items-center justify-center bg-slate-200">
                <UIcon name="i-lucide-sparkles" class="size-20 text-slate-300" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 py-8">
          <div class="flex flex-wrap justify-between gap-8 md:gap-12">
            <div v-if="isMounted && hoursToday" class="flex items-center gap-3">
              <div class="p-2 bg-white rounded-lg shadow-sm"><UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" /></div>
              <div>
                <p class="text-xs text-slate-400 uppercase tracking-wider font-bold">Today's Hours</p>
                <p class="text-sm font-semibold text-slate-700">{{ hoursToday }}</p>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <div class="p-2 bg-white rounded-lg shadow-sm"><UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" /></div>
              <div>
                <p class="text-xs text-slate-400 uppercase tracking-wider font-bold">Location</p>
                <p class="text-sm font-semibold text-slate-700">F-7 Markaz, Islamabad</p>
              </div>
            </div>
            <div class="flex items-center gap-3">
              <div class="p-2 bg-white rounded-lg shadow-sm"><UIcon name="i-lucide-shield-check" class="size-5 text-(--brand-ink)" /></div>
              <div>
                <p class="text-xs text-slate-400 uppercase tracking-wider font-bold">Trust</p>
                <p class="text-sm font-semibold text-slate-700">Quality Certified Services</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-3xl md:text-4xl font-serif font-bold text-slate-900">Your Trusted Grooming Partners in F-7 Islamabad</h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                Jugnu's Salon has long been a staple of the Jinnah Super Market community. We specialize in bespoke hair artistry, high-finish nail services, and expert makeup applications. 
                Our team is dedicated to providing a welcoming atmosphere and professional care tailored to your unique features.
              </p>
              <ul class="space-y-4">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand-ink) shrink-0" />
                  <span class="text-slate-700 font-medium">Expert Hairstylists & MUA Sahil</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand-ink) shrink-0" />
                  <span class="text-slate-700 font-medium">Professional Gel Nails by Shakila</span>
                </li>
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand-ink) shrink-0" />
                  <span class="text-slate-700 font-medium">Premium Manicure & Pedicure Spa</span>
                </li>
              </ul>
            </div>
            <div class="bg-(--brand-soft) rounded-3xl p-8 md:p-12 relative">
              <div class="absolute inset-0 bg-white/40 backdrop-blur-sm rounded-3xl border border-white/50"></div>
              <div class="relative grid grid-cols-2 gap-4">
                <div class="p-6 bg-white rounded-2xl shadow-sm">
                  <p class="text-3xl font-serif font-bold text-(--brand-ink)">4.3</p>
                  <p class="text-sm text-slate-500 font-medium">Avg. Rating</p>
                </div>
                <div class="p-6 bg-white rounded-2xl shadow-sm">
                  <p class="text-3xl font-serif font-bold text-(--brand-ink)">1.3k+</p>
                  <p class="text-sm text-slate-500 font-medium">Happy Clients</p>
                </div>
                <div v-for="attr in b?.about?.[0]?.options?.filter(o => o.enabled).slice(0,2)" :key="attr.name"
                     class="p-4 bg-white/80 rounded-2xl border border-slate-100 flex items-center gap-3">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" />
                  <span class="text-xs font-semibold text-slate-600 leading-tight">{{ attr.name }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="mb-16">
            <h2 class="text-4xl md:text-5xl font-serif font-bold mb-4">Artistry & Services</h2>
            <p class="text-slate-400 max-w-xl">From essential grooming to transformative aesthetics.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div class="group p-8 rounded-3xl bg-white/5 border border-white/10 hover:bg-white/10 transition-all">
              <div class="mb-8 size-14 rounded-2xl bg-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-scissors" class="size-7 text-white" />
              </div>
              <h3 class="text-2xl font-serif font-bold mb-4">Hair Artistry</h3>
              <p class="text-slate-400 leading-relaxed mb-6">
                Specializing in layered haircuts, curtain bangs, and professional blow-dries. Let our stylists like Shahnaz and Rimsha craft your look.
              </p>
              <ul class="text-sm space-y-2 text-slate-300">
                <li class="flex items-center gap-2">∙ Precision Cutting</li>
                <li class="flex items-center gap-2">∙ Expert Styling</li>
                <li class="flex items-center gap-2">∙ Professional Finish</li>
              </ul>
            </div>

            <div class="group p-8 rounded-3xl bg-white/5 border border-white/10 hover:bg-white/10 transition-all">
              <div class="mb-8 size-14 rounded-2xl bg-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-sparkles" class="size-7 text-white" />
              </div>
              <h3 class="text-2xl font-serif font-bold mb-4">Aesthetic Makeup</h3>
              <p class="text-slate-400 leading-relaxed mb-6">
                Redefining elegance for your events. Our MUA Sahil provides flawless party makeup that complements your unique features.
              </p>
              <ul class="text-sm space-y-2 text-slate-300">
                <li class="flex items-center gap-2">∙ Bridal & Party Makeup</li>
                <li class="flex items-center gap-2">∙ HD Finish Base</li>
                <li class="flex items-center gap-2">∙ Long-wear Formulas</li>
              </ul>
            </div>

            <div class="group p-8 rounded-3xl bg-white/5 border border-white/10 hover:bg-white/10 transition-all">
              <div class="mb-8 size-14 rounded-2xl bg-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-brush" class="size-7 text-white" />
              </div>
              <h3 class="text-2xl font-serif font-bold mb-4">Nail & Spa Care</h3>
              <p class="text-slate-400 leading-relaxed mb-6">
                Experience meticulous gel nail application by Shakila or a relaxing manicure and pedicure session. Pure indulgence.
              </p>
              <ul class="text-sm space-y-2 text-slate-300">
                <li class="flex items-center gap-2">∙ Professional Gel Nails</li>
                <li class="flex items-center gap-2">∙ Spa Mani-Pedi</li>
                <li class="flex items-center gap-2">∙ Detailed Artistry</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-serif font-bold text-center mb-16 italic">Visual Storytelling</h2>
          <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="aspect-[3/4] rounded-2xl overflow-hidden bg-slate-100 group shadow-sm">
              <img :src="img" :alt="`Gallery image ${idx + 1}`" 
                   loading="lazy" decoding="async" 
                   class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                   referrerpolicy="no-referrer">
            </div>
          </div>
          <div class="mt-8 text-center">
            <p class="text-sm text-slate-400">Captured in our Islamabad F-7 location.</p>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-xl">
              <h2 class="text-4xl font-serif font-bold text-slate-900 mb-4">Voice of the Glow-worm</h2>
              <p class="text-lg text-slate-600">Join over 1,300 clients who trust our hands in Islamabad.</p>
            </div>
            <div class="flex items-center gap-4 p-4 bg-white rounded-2xl shadow-sm border border-slate-100">
              <div class="text-4xl font-serif font-bold text-(--brand-ink)">4.3</div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div>
                <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
                </div>
                <p class="text-xs font-bold text-slate-400 uppercase mt-1">Google Rating</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in displayReviews" :key="rev.Name" 
                 class="bg-white p-8 rounded-3xl border border-slate-100 shadow-xs flex flex-col">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <p class="font-bold text-slate-900">{{ rev.Name }}</p>
                  <p class="text-xs text-slate-400">Verified Client</p>
                </div>
              </div>
              <div class="flex mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       class="size-4" :class="i <= rev.Rating ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
              </div>
              <p class="text-slate-600 leading-relaxed italic grow line-clamp-6">
                "{{ rev.text_original || rev.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-5 gap-16">
          <div class="lg:col-span-2 space-y-12">
            <div>
              <h2 class="text-3xl font-serif font-bold mb-8">Opening Hours</h2>
              <div class="space-y-3">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                     class="flex justify-between items-center py-2 border-b border-slate-100"
                     :class="{'text-(--brand-ink) font-bold': day === todayDay}">
                  <span class="text-slate-600">{{ day }}</span>
                  <span class="text-slate-900">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                </div>
              </div>
            </div>

            <div class="p-8 bg-(--brand-soft) rounded-3xl">
              <h3 class="text-xl font-bold text-(--brand-ink) mb-4">Find Us</h3>
              <p class="text-slate-700 font-medium mb-6">
                {{ b?.complete_address?.street || b?.address }}<br>
                {{ b?.complete_address?.city || 'Islamabad' }}, Pakistan
              </p>
              <div class="space-y-4">
                <UButton v-if="b?.phone" :to="`tel:${formatPhone(b.phone)}`" block
                         class="bg-(--brand) text-white h-12 rounded-xl">
                  <UIcon name="i-lucide-phone" class="mr-2" /> {{ b.phone }}
                </UButton>
                <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude || b?.longtitude}`" 
                         variant="outline" block class="border-slate-300 text-slate-700 h-12 rounded-xl">
                  <UIcon name="i-lucide-navigation" class="mr-2" /> Get Directions
                </UButton>
              </div>
            </div>
          </div>

          <div class="lg:col-span-3 rounded-3xl overflow-hidden shadow-sm border border-slate-100 bg-slate-50 min-h-[400px]">
            <iframe v-if="b?.latitude"
                    width="100%" height="100%" style="border:0; min-height: 500px;" 
                    loading="lazy" allowfullscreen 
                    referrerpolicy="no-referrer-when-downgrade"
                    :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_BY_USER_IF_POSSIBLE&q=${b.latitude},${b.longitude || b.longtitude}`.replace('REPLACE_ME_BY_USER_IF_POSSIBLE', '')">
            </iframe>
            <div v-else class="h-full flex items-center justify-center p-12 text-center">
              <p class="text-slate-400">Map is unavailable. Please use the "Get Directions" link.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-white rounded-[40px] shadow-xl overflow-hidden border border-slate-100">
            <div class="grid lg:grid-cols-2">
              <div class="p-10 md:p-16 bg-slate-900 text-white">
                <h2 class="text-4xl font-serif font-bold mb-6">Get in Touch</h2>
                <p class="text-slate-400 text-lg mb-12">
                  Have a question about our services or need to plan an appointment for a special event? 
                  Send us a message or call us directly.
                </p>
                <div class="space-y-8">
                  <div class="flex items-center gap-6">
                    <div class="size-12 rounded-full bg-white/10 flex items-center justify-center"><UIcon name="i-lucide-phone" /></div>
                    <div>
                      <p class="text-xs text-slate-500 uppercase tracking-widest font-bold">Call Us</p>
                      <p class="text-lg font-medium">{{ b?.phone }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-6">
                    <div class="size-12 rounded-full bg-white/10 flex items-center justify-center"><UIcon name="i-lucide-mail" /></div>
                    <div>
                      <p class="text-xs text-slate-500 uppercase tracking-widest font-bold">Email</p>
                      <p class="text-lg font-medium">{{ b?.emails?.[0] || 'info@jugnusalon.example' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-6">
                    <div class="size-12 rounded-full bg-white/10 flex items-center justify-center"><UIcon name="i-lucide-map-pin" /></div>
                    <div>
                      <p class="text-xs text-slate-500 uppercase tracking-widest font-bold">Address</p>
                      <p class="text-lg font-medium">Jinnah Super Market, Islamabad</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="p-10 md:p-16">
                <form @submit.prevent="handleFormSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden"><input v-model="formData.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true"></div>
                  
                  <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input v-model="formData.name" type="text" required maxlength="100"
                             class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                             :aria-invalid="!!formErrors.name" :aria-describedby="formErrors.name ? 'err-name' : undefined">
                      <p v-if="formErrors.name" id="err-name" class="text-xs text-red-500 font-medium">{{ formErrors.name }}</p>
                    </div>
                    <div class="space-y-2">
                      <label class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input v-model="formData.email" type="email" required maxlength="254"
                             class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                             :aria-invalid="!!formErrors.email" :aria-describedby="formErrors.email ? 'err-email' : undefined">
                      <p v-if="formErrors.email" id="err-email" class="text-xs text-red-500 font-medium">{{ formErrors.email }}</p>
                    </div>
                  </div>
                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                    <input v-model="formData.phone" type="tel" maxlength="30"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all">
                  </div>
                  <div class="space-y-2">
                    <label class="text-sm font-bold text-slate-700">How can we help? *</label>
                    <textarea v-model="formData.message" rows="4" required maxlength="2000"
                              class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"></textarea>
                  </div>

                  <div class="pt-4 flex flex-col gap-4">
                    <p class="text-xs text-slate-400 italic">
                      This form opens your email app with your message ready to send.
                    </p>
                    <UButton type="submit" size="xl" block
                             :loading="formStatus === 'sending'"
                             class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 rounded-xl shadow-lg shadow-(--brand)/20">
                      Prepare Email Message
                    </UButton>
                    
                    <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm font-medium border border-green-100">
                      Your email application should have opened. If not, please reach us at {{ b?.emails?.[0] || 'info@jugnusalon.example' }}.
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
    <footer class="bg-white pt-20 pb-10 border-t border-slate-100">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <h2 class="text-2xl font-serif font-bold text-slate-900 mb-6">{{ b?.title }}</h2>
            <p class="text-slate-500 max-w-sm mb-8 leading-relaxed">
              Excellence in beauty and grooming since our establishment in Islamabad. We look forward to glowing with you.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b?.phone" :to="`tel:${formatPhone(b.phone)}`" color="black" variant="ghost" icon="i-lucide-phone" />
              <UButton :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '')}`" color="black" variant="ghost" icon="i-lucide-map" />
            </div>
          </div>
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Navigation</h4>
            <nav class="flex flex-col gap-4">
              <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-slate-500 hover:text-(--brand-ink) transition-colors">{{ link.name }}</a>
            </nav>
          </div>
          <div>
            <h4 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Legal</h4>
            <div class="flex flex-col gap-4 text-slate-500">
              <span>&copy; {{ new Date().getFullYear() }} {{ b?.title }}</span>
              <span class="text-xs">All rights reserved. Professional service provided in Islamabad.</span>
            </div>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-50 flex justify-center">
          <div class="flex items-center gap-2 grayscale opacity-40 hover:grayscale-0 hover:opacity-100 transition-all">
            <span class="text-[10px] font-bold text-slate-400 uppercase tracking-tighter">Locally Loved</span>
            <div class="h-4 w-px bg-slate-200"></div>
            <span class="text-[10px] font-bold text-slate-400 uppercase tracking-tighter">Islamabad F-7</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-50 pointer-events-none">
      <div class="flex gap-2 pointer-events-auto bg-slate-900/90 backdrop-blur-md p-2 rounded-2xl shadow-2xl border border-white/10 pb-[calc(8px+env(safe-area-inset-bottom))]">
        <UButton v-if="b?.phone" :to="`tel:${formatPhone(b.phone)}`" 
                 block size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white flex-1 h-14 rounded-xl font-bold">
          <UIcon name="i-lucide-phone-call" class="mr-2" /> Call Now
        </UButton>
        <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude || b?.longtitude}`"
                 variant="outline" class="flex-1 h-14 rounded-xl border-white/20 text-white font-bold bg-white/5">
          <UIcon name="i-lucide-map" class="mr-2" /> Directions
        </UButton>
      </div>
    </div>

    <!-- Skip link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-100 focus:bg-white focus:px-4 focus:py-2 focus:rounded-md focus:shadow-md focus:ring-2 focus:ring-(--brand)">
      Skip to content
    </a>
  </div>
</template>

<style>
/* Custom typography smoothing and layout adjustments */
:root {
  --brand: #d4a373;
  --brand-dark: #bc8a5f;
  --brand-soft: #fefae0;
  --brand-ink: #604439;
}

body {
  font-family: 'Inter', system-ui, sans-serif;
}

h1, h2, h3, .font-serif {
  font-family: 'Playfair Display', serif;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

/* Ensure images don't stretch */
img {
  max-width: 100%;
  height: auto;
}

/* Sticky footer fix for iOS */
@supports (padding-bottom: env(safe-area-inset-bottom)) {
  .pb-safe {
    padding-bottom: env(safe-area-inset-bottom);
  }
}
</style>
