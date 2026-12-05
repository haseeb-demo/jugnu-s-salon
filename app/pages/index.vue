<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "Jugnu's Salon",
  category: "Beauty salon",
  categories: ["Beauty salon", "Hair salon", "Nail salon"],
  address: "P393+FPG Jugnu's Salon, Jinnah super, Market Bhittai Rd, F-7 Markaz F 7 Markaz F-7, Islamabad, 46000, Pakistan",
  complete_address: {
    borough: "F-7 Markaz F 7 Markaz F-7",
    street: "P393+FPG Jinnah super, Market Bhittai Rd",
    city: "Islamabad",
    postal_code: "46000",
    state: "",
    country: "PK"
  },
  latitude: 33.718672999999995,
  longitude: 73.054323,
  phone: "+92 51 2654443",
  review_count: 1314,
  review_rating: 4.3,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLekHRWQFpx8wBSseutSkEqB5sjk4iNS4nkAhCR_IGLTf4YvOz1zg_2HfkFUKFd7uErjToM7wmiZau4SEUbw40KaSQKs8yUuIZ_JqZZ36IakQZX3hwq-7UDLmqbWupRnuEfJOH2X=w408-h725-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    Friday: ["10:30 AM–8 PM"],
    Monday: ["10:30 AM–8 PM"],
    Saturday: ["10:30 AM–8 PM"],
    Sunday: ["8:30 AM–8 PM"],
    Thursday: ["10:30 AM–8 PM"],
    Tuesday: ["10:30 AM–8 PM"],
    Wednesday: ["10:30 AM–8 PM"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true }
      ]
    }
  ],
  user_reviews: []
})

useSeoMeta({
  title: "Jugnu's Salon | Beauty salon in Islamabad",
  description: "Experience professional beauty, hair, and nail salon services at Jugnu's Salon in F-7 Markaz, Islamabad. Book your appointment today.",
  ogTitle: "Jugnu's Salon | Beauty salon in Islamabad",
  ogDescription: "Experience professional beauty, hair, and nail salon services at Jugnu's Salon in F-7 Markaz, Islamabad.",
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: "Jugnu's Salon | Beauty salon in Islamabad",
  twitterDescription: "Experience professional beauty, hair, and nail salon services at Jugnu's Salon in F-7 Markaz, Islamabad."
})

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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineWebPage({
    name: "Jugnu's Salon Homepage"
  }),
  defineWebSite({
    name: "Jugnu's Salon"
  }),
  defineLocalBusiness({
    name: "Jugnu's Salon",
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address || '',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      postalCode: b.value?.complete_address?.postal_code || '46000',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude || 33.718673,
      longitude: b.value?.longitude || 73.054323
    },
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] ? hours[0].split('–')[0] : '10:30',
      closes: Array.isArray(hours) && hours[0] ? hours[0].split('–')[1] : '20:00'
    })),
    priceRange: '$$'
  })
])

const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()]
  } catch {
    todayDayName.value = ''
  }
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContactSubmit = () => {
  if (contactForm.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your message has been received.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  const recipient = 'info@jugnussalon.example' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${message}`)

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${recipient}.`

  try {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  } catch {
    // Fallback if navigation fails
  }
}

const safeCategories = computed(() => {
  if (Array.isArray(b.value?.categories) && b.value.categories.length > 0) {
    return b.value.categories
  }
  return [b.value?.category || 'Beauty Salon']
})

const safeReviews = computed(() => {
  if (Array.isArray(b.value?.user_reviews)) {
    return b.value.user_reviews.filter(r => r && (r.Description || r.text_original))
  }
  return []
})

const faqList = [
  {
    question: "Where is Jugnu's Salon located?",
    answer: "We are conveniently located at Jinnah Super Market, Bhittai Rd, F-7 Markaz, Islamabad, 46000, Pakistan."
  },
  {
    question: "What are your operating hours?",
    answer: "We are open Monday through Saturday from 10:30 AM to 8:00 PM, and Sunday from 8:30 AM to 8:00 PM."
  },
  {
    question: "What services do you offer?",
    answer: "We specialize in professional beauty salon treatments, including comprehensive hair styling, haircuts, coloring, manicures, pedicures, gel nails, and professional makeup services."
  },
  {
    question: "How can I book an appointment or contact the salon?",
    answer: "You can reach us directly by phone at +92 51 2654443 or use our contact form on this page to send an enquiry."
  },
  {
    question: "Is wheelchair accessibility available?",
    answer: "Yes, we feature a wheelchair-accessible parking lot and restroom facilities for our visitors."
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 antialiased selection:bg-rose-100 selection:text-rose-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:bg-white focus:p-4 focus:text-stone-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-stone-200 bg-white/95 backdrop-blur-md">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <a href="#" class="text-xl font-bold tracking-tight text-stone-900">
          {{ b?.title || "Jugnu's Salon" }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="transition hover:text-stone-900">About</a>
          <a href="#services" class="transition hover:text-stone-900">Services</a>
          <a href="#reviews" class="transition hover:text-stone-900">Reviews</a>
          <a href="#hours" class="transition hover:text-stone-900">Hours</a>
          <a href="#location" class="transition hover:text-stone-900">Location</a>
          <a href="#faq" class="transition hover:text-stone-900">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-4 py-2 text-sm font-semibold text-(--brand-ink) transition hover:bg-rose-100">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center rounded-full bg-(--brand) px-5 py-2 text-sm font-medium text-white shadow-xs transition hover:bg-(--brand-dark)">
            Contact Us
          </a>
        </div>

        <button 
          type="button" 
          class="inline-flex items-center justify-center rounded-md p-2 text-stone-700 hover:bg-stone-100 md:hidden"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <span class="sr-only">Open main menu</span>
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="border-b border-stone-200 bg-white px-4 pt-2 pb-6 md:hidden">
        <nav class="flex flex-col gap-3 text-base font-medium text-stone-700">
          <a href="#about" class="rounded-md px-3 py-2 hover:bg-stone-50" @click="mobileMenuOpen = false">About</a>
          <a href="#services" class="rounded-md px-3 py-2 hover:bg-stone-50" @click="mobileMenuOpen = false">Services</a>
          <a href="#reviews" class="rounded-md px-3 py-2 hover:bg-stone-50" @click="mobileMenuOpen = false">Reviews</a>
          <a href="#hours" class="rounded-md px-3 py-2 hover:bg-stone-50" @click="mobileMenuOpen = false">Hours</a>
          <a href="#location" class="rounded-md px-3 py-2 hover:bg-stone-50" @click="mobileMenuOpen = false">Location</a>
          <a href="#faq" class="rounded-md px-3 py-2 hover:bg-stone-50" @click="mobileMenuOpen = false">FAQ</a>
          <a href="#contact" class="rounded-md px-3 py-2 hover:bg-stone-50" @click="mobileMenuOpen = false">Contact</a>
        </nav>
        <div v-if="b?.phone" class="mt-4 pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 rounded-lg bg-(--brand-soft) py-3 text-sm font-semibold text-(--brand-ink)">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ b.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-900 text-white py-20 lg:py-32">
        <div class="absolute inset-0 z-0 opacity-40">
          <img 
            v-if="b?.thumbnail" 
            :src="b.thumbnail" 
            alt="Jugnu's Salon interior and styling" 
            class="size-full object-cover"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-gradient-to-t from-stone-950 via-stone-900/60 to-stone-900/30"></div>
        </div>

        <div class="relative z-10 mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="mb-6 flex flex-wrap items-center gap-2">
              <UBadge v-for="cat in safeCategories" :key="cat" variant="subtle" class="bg-white/10 text-white border border-white/20 px-3 py-1 text-xs font-medium uppercase tracking-wider backdrop-blur-sm">
                {{ cat }}
              </UBadge>
              <div v-if="b?.review_rating" class="flex items-center gap-1.5 rounded-full bg-amber-500/20 px-3 py-1 text-xs font-semibold text-amber-300 border border-amber-500/30 backdrop-blur-sm">
                <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
                <span>{{ b.review_rating }} / 5.0</span>
                <span v-if="b?.review_count" class="text-stone-300 font-normal">({{ b.review_count }} reviews)</span>
              </div>
            </div>

            <h1 class="text-4xl font-extrabold tracking-tight sm:text-5xl lg:text-6xl text-balance">
              {{ b?.title || "Jugnu's Salon" }}
            </h1>

            <p class="mt-6 text-lg sm:text-xl text-stone-200 text-pretty leading-relaxed">
              Premier beauty, hair, and nail salon located in the heart of F-7 Markaz, Islamabad. Dedicated to professional styling, exceptional care, and a welcoming client experience.
            </p>

            <div class="mt-8 flex flex-wrap items-center gap-4">
              <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 rounded-full bg-white px-6 py-3.5 text-sm font-semibold text-stone-900 shadow-sm transition hover:bg-stone-100">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                <span>Call Now</span>
              </a>
              <a href="#contact" class="inline-flex items-center gap-2 rounded-full bg-(--brand) px-6 py-3.5 text-sm font-semibold text-white shadow-sm transition hover:bg-(--brand-dark)">
                <span>Send Enquiry</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </a>
              <a href="#location" class="inline-flex items-center gap-2 rounded-full bg-white/10 px-6 py-3.5 text-sm font-semibold text-white border border-white/20 backdrop-blur-sm transition hover:bg-white/20">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>Get Directions</span>
              </a>
            </div>

            <div v-if="b?.complete_address?.city" class="mt-8 flex items-center gap-2 text-sm text-stone-300">
              <UIcon name="i-lucide-map-pin" class="size-4 text-rose-400 shrink-0" />
              <span>{{ b.complete_address.borough || b.complete_address.street }}, {{ b.complete_address.city }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="border-b border-stone-200 bg-stone-50 py-10">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-6 lg:grid-cols-4">
            <div class="flex items-start gap-4 rounded-xl bg-white p-6 shadow-xs border border-stone-200/80">
              <div class="rounded-lg bg-rose-50 p-3 text-(--brand)">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div>
                <p class="text-sm font-medium text-stone-500">Client Rating</p>
                <p class="mt-1 text-xl font-bold text-stone-900">{{ b?.review_rating || '4.3' }} <span class="text-xs font-normal text-stone-500">/ 5.0</span></p>
                <p class="text-xs text-stone-500 mt-0.5" v-if="b?.review_count">Based on {{ b.review_count }} reviews</p>
              </div>
            </div>

            <div class="flex items-start gap-4 rounded-xl bg-white p-6 shadow-xs border border-stone-200/80">
              <div class="rounded-lg bg-rose-50 p-3 text-(--brand)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <p class="text-sm font-medium text-stone-500">Opening Hours</p>
                <p class="mt-1 text-base font-bold text-stone-900">Open Daily</p>
                <p class="text-xs text-stone-500 mt-0.5">10:30 AM – 8:00 PM</p>
              </div>
            </div>

            <div class="flex items-start gap-4 rounded-xl bg-white p-6 shadow-xs border border-stone-200/80">
              <div class="rounded-lg bg-rose-50 p-3 text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-sm font-medium text-stone-500">Location</p>
                <p class="mt-1 text-base font-bold text-stone-900">F-7 Markaz</p>
                <p class="text-xs text-stone-500 mt-0.5">Islamabad, Pakistan</p>
              </div>
            </div>

            <div class="flex items-start gap-4 rounded-xl bg-white p-6 shadow-xs border border-stone-200/80">
              <div class="rounded-lg bg-rose-50 p-3 text-(--brand)">
                <UIcon name="i-lucide-accessibility" class="size-6" />
              </div>
              <div>
                <p class="text-sm font-medium text-stone-500">Accessibility</p>
                <p class="mt-1 text-base font-bold text-stone-900">Accessible</p>
                <p class="text-xs text-stone-500 mt-0.5">Parking & Restroom</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 rounded-full bg-rose-50 px-3 py-1 text-xs font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>About Our Salon</span>
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl text-balance">
                Professional Beauty & Styling in Islamabad
              </h2>
              <p class="text-base text-stone-600 leading-relaxed">
                Located in Jinnah Super Market, F-7 Markaz, <strong>{{ b?.title || "Jugnu's Salon" }}</strong> is a trusted destination for clients seeking dedicated hair styling, specialized treatments, manicures, pedicures, and professional makeup services.
              </p>
              <p class="text-base text-stone-600 leading-relaxed">
                Our team takes pride in delivering personalized care tailored to your aesthetic preferences. Whether you are preparing for a special event or enjoying regular self-care maintenance, we provide a comfortable and professional environment.
              </p>

              <div class="pt-4 grid grid-cols-2 gap-4">
                <div class="border-l-2 border-(--brand) pl-4">
                  <p class="font-bold text-stone-900">Expert Specialists</p>
                  <p class="text-sm text-stone-500 mt-1">Experienced professionals dedicated to quality work.</p>
                </div>
                <div class="border-l-2 border-(--brand) pl-4">
                  <p class="font-bold text-stone-900">Prime Location</p>
                  <p class="text-sm text-stone-500 mt-1">Easily accessible in F-7 Markaz, Islamabad.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="relative overflow-hidden rounded-2xl bg-stone-100 shadow-xl aspect-[4/3]">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Jugnu's Salon ambiance" 
                  class="size-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="flex size-full items-center justify-center bg-stone-200 text-stone-400">
                  <UIcon name="i-lucide-image" class="size-16" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-stone-50 border-y border-stone-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center space-y-4">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Our Specialities</span>
            <h2 class="text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">Beauty & Salon Services</h2>
            <p class="text-stone-600">Explore our core offerings delivered by experienced professionals in Islamabad.</p>
          </div>

          <div class="mt-16 grid grid-cols-1 gap-8 md:grid-cols-3">
            <div class="rounded-2xl bg-white p-8 shadow-xs border border-stone-200/80 transition hover:shadow-md">
              <div class="inline-flex rounded-xl bg-rose-50 p-3 text-(--brand) mb-6">
                <UIcon name="i-lucide-scissors" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Hair Styling & Cuts</h3>
              <p class="mt-3 text-stone-600 text-sm leading-relaxed">
                From layered haircuts and curtain bangs to professional blow-drys and custom styling tailored to your natural hair volume and shape.
              </p>
            </div>

            <div class="rounded-2xl bg-white p-8 shadow-xs border border-stone-200/80 transition hover:shadow-md">
              <div class="inline-flex rounded-xl bg-rose-50 p-3 text-(--brand) mb-6">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Nail Care & Gel Nails</h3>
              <p class="mt-3 text-stone-600 text-sm leading-relaxed">
                Meticulous manicures, pedicures, and professional gel nail applications delivering clean, elegant, and long-lasting finishes.
              </p>
            </div>

            <div class="rounded-2xl bg-white p-8 shadow-xs border border-stone-200/80 transition hover:shadow-md">
              <div class="inline-flex rounded-xl bg-rose-50 p-3 text-(--brand) mb-6">
                <UIcon name="i-lucide-palette" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Professional Makeup</h3>
              <p class="mt-3 text-stone-600 text-sm leading-relaxed">
                Event and party makeup designed to complement your features with balanced bases and exquisite attention to detail for any occasion.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center space-y-4">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Why Clients Visit Us</span>
            <h2 class="text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">Committed to Quality Care</h2>
            <p class="text-stone-600">Built on client feedback and a continuous dedication to professional salon standards.</p>
          </div>

          <div class="mt-16 grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="space-y-3">
              <div class="text-2xl font-bold text-(--brand)">01</div>
              <h3 class="text-lg font-bold text-stone-900">Detailed Attention</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Our specialists take pride in understanding what you need, ensuring precise styling, neat applications, and gorgeous finishes.
              </p>
            </div>

            <div class="space-y-3">
              <div class="text-2xl font-bold text-(--brand)">02</div>
              <h3 class="text-lg font-bold text-stone-900">Convenient F-7 Location</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Situated in Jinnah Super Market with wheelchair-accessible parking and restroom facilities for your convenience.
              </p>
            </div>

            <div class="space-y-3">
              <div class="text-2xl font-bold text-(--brand)">03</div>
              <h3 class="text-lg font-bold text-stone-900">Trusted Guidance</h3>
              <p class="text-sm text-stone-600 leading-relaxed">
                Friendly communication and professional recommendations to help you achieve your desired look.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="bg-(--brand) py-16 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Ready to Refresh Your Look?</h2>
          <p class="mx-auto max-w-xl text-rose-100 text-base">
            Contact us today to schedule your next hair styling, manicure, pedicure, or makeup session at {{ b?.title || "Jugnu's Salon" }}.
          </p>
          <div class="flex flex-wrap justify-center gap-4">
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 rounded-full bg-white px-8 py-3.5 text-sm font-semibold text-stone-900 shadow-sm transition hover:bg-stone-100">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>Call {{ b.phone }}</span>
            </a>
            <a href="#contact" class="inline-flex items-center gap-2 rounded-full bg-stone-900 px-8 py-3.5 text-sm font-semibold text-white shadow-sm transition hover:bg-stone-800">
              <span>Send Enquiry</span>
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-stone-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-2">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Client Feedback</span>
              <h2 class="text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">Selected Reviews</h2>
              <p class="text-stone-600">Read what our clients have shared about their experiences at our Islamabad salon.</p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-4 rounded-2xl bg-white p-4 shadow-xs border border-stone-200">
              <div class="text-3xl font-extrabold text-stone-900">{{ b.review_rating }}</div>
              <div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-xs text-stone-500 mt-1" v-if="b?.review_count">{{ b.review_count }} total Google reviews</p>
              </div>
            </div>
          </div>

          <div v-if="safeReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in safeReviews.slice(0, 6)" :key="review.review_id || index" class="flex flex-col justify-between rounded-2xl bg-white p-8 shadow-xs border border-stone-200/80">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="s in (review.Rating || 5)" :key="s" name="i-lucide-star" class="size-3.5 fill-current" />
                  </div>
                  <span class="text-xs text-stone-400">{{ review.published_at ? new Date(review.published_at).toLocaleDateString() : (review.When || '') }}</span>
                </div>

                <p class="text-sm text-stone-600 leading-relaxed line-clamp-6">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>

              <div class="mt-6 flex items-center gap-3 pt-4 border-t border-stone-100">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name || 'Client'" size="sm" />
                <div>
                  <p class="text-sm font-semibold text-stone-900">{{ review.Name || 'Verified Client' }}</p>
                  <p class="text-xs text-stone-400">Google Review</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="rounded-2xl bg-white p-12 text-center border border-stone-200">
            <p class="text-stone-500">Client reviews are currently loading or unavailable.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-4">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Schedule</span>
              <h2 class="text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">Opening Hours</h2>
              <p class="text-stone-600 leading-relaxed">
                We are open 7 days a week to accommodate your styling and beauty needs in Islamabad.
              </p>
              <div v-if="b?.phone" class="pt-4">
                <a :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:underline">
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call us to verify availability: {{ b.phone }}</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl bg-stone-50 p-6 sm:p-8 border border-stone-200/80">
                <div v-if="b?.open_hours" class="divide-y divide-stone-200">
                  <div 
                    v-for="(hours, day) in b.open_hours" 
                    :key="day" 
                    class="py-3 flex items-center justify-between text-sm"
                    :class="{ 'font-bold text-(--brand)': todayDayName === day }"
                  >
                    <span class="text-stone-900 flex items-center gap-2">
                      {{ day }}
                      <span v-if="todayDayName === day" class="rounded-full bg-(--brand-soft) px-2 py-0.5 text-[10px] text-(--brand-ink)">Today</span>
                    </span>
                    <span class="text-stone-600 font-medium">{{ Array.isArray(hours) ? hours.join(', ') : hours }}</span>
                  </div>
                </div>
                <div v-else class="text-stone-500 text-sm">
                  Opening hours information is currently unavailable.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-stone-50 border-t border-stone-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Find Us</span>
            <h2 class="text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">Salon Location</h2>
            <p class="text-stone-600" v-if="b?.address">{{ b.address }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <div class="lg:col-span-5 flex flex-col justify-between rounded-2xl bg-white p-8 border border-stone-200/80 shadow-xs space-y-6">
              <div class="space-y-4">
                <h3 class="text-xl font-bold text-stone-900">Visit Jugnu's Salon</h3>
                <p class="text-sm text-stone-600 leading-relaxed" v-if="b?.complete_address">
                  Located in {{ b.complete_address.borough || 'F-7 Markaz' }}, Islamabad, our salon is easily accessible with wheelchair-accessible parking and restroom facilities.
                </p>
                <div class="space-y-3 pt-2 text-sm text-stone-600">
                  <div v-if="b?.phone" class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-4 text-(--brand) shrink-0" />
                    <a :href="`tel:${b.phone}`" class="hover:underline font-medium">{{ b.phone }}</a>
                  </div>
                  <div v-if="b?.complete_address?.city" class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) shrink-0 mt-0.5" />
                    <span>{{ b.complete_address.street }}, {{ b.complete_address.city }} {{ b.complete_address.postal_code }}</span>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
                <a 
                  v-if="b?.latitude && b?.longitude" 
                  :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 rounded-full bg-(--brand) px-6 py-3 text-sm font-semibold text-white shadow-sm transition hover:bg-(--brand-dark)"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 overflow-hidden rounded-2xl border border-stone-200/80 bg-stone-200 aspect-[16/10] lg:aspect-auto">
              <iframe
                v-if="b?.latitude && b?.longitude"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Jugnu's Salon Location Map"
                class="size-full min-h-[350px]"
              ></iframe>
              <div v-else class="flex size-full items-center justify-center text-stone-400 min-h-[350px]">
                Map coordinates unavailable.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Questions & Answers</span>
            <h2 class="text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">Frequently Asked Questions</h2>
            <p class="text-stone-600">Find answers regarding our location, operating hours, and salon services.</p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqList" 
              :key="index"
              class="group rounded-2xl bg-stone-50 p-6 border border-stone-200/80 transition open:bg-white open:shadow-md"
            >
              <summary class="flex cursor-pointer items-center justify-between font-semibold text-stone-900 select-none">
                <span class="text-base">{{ faq.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 transition-transform duration-200 group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-sm text-stone-600 leading-relaxed">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-stone-50 border-t border-stone-200">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Get In Touch</span>
            <h2 class="text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">Contact Us</h2>
            <p class="text-stone-600">Have an inquiry or want to connect? Reach out using our contact form or phone.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8">
              <div class="rounded-2xl bg-white p-8 border border-stone-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Direct Contact Information</h3>
                
                <div class="space-y-4 text-sm text-stone-600">
                  <div v-if="b?.phone" class="flex items-center gap-3">
                    <div class="rounded-lg bg-rose-50 p-2.5 text-(--brand)">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-stone-400 font-medium">Phone</p>
                      <a :href="`tel:${b.phone}`" class="font-semibold text-stone-900 hover:underline">{{ b.phone }}</a>
                    </div>
                  </div>

                  <div v-if="b?.address" class="flex items-start gap-3">
                    <div class="rounded-lg bg-rose-50 p-2.5 text-(--brand)">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-stone-400 font-medium">Address</p>
                      <p class="font-semibold text-stone-900">{{ b.address }}</p>
                    </div>
                  </div>

                  <div class="flex items-center gap-3">
                    <div class="rounded-lg bg-rose-50 p-2.5 text-(--brand)">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-stone-400 font-medium">Hours</p>
                      <p class="font-semibold text-stone-900">Open Daily: 10:30 AM – 8:00 PM</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl bg-white p-8 sm:p-10 border border-stone-200/80 shadow-xs">
                <h3 class="text-xl font-bold text-stone-900 mb-2">Send Us a Message</h3>
                <p class="text-sm text-stone-600 mb-6">Fill out the form below to prepare an email enquiry directly to our team.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input type="text" id="website-field" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="contact-name" class="block text-sm font-medium text-stone-900">Your Name <span class="text-rose-500">*</span></label>
                      <input 
                        type="text" 
                        id="contact-name" 
                        v-model="contactForm.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Enter your name" 
                        class="w-full rounded-xl border border-stone-300 px-4 py-3 text-sm text-stone-900 placeholder:text-stone-400 focus:border-(--brand) focus:outline-hidden focus:ring-1 focus:ring-(--brand)"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="contact-email" class="block text-sm font-medium text-stone-900">Email Address <span class="text-rose-500">*</span></label>
                      <input 
                        type="email" 
                        id="contact-email" 
                        v-model="contactForm.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="name@example.com" 
                        class="w-full rounded-xl border border-stone-300 px-4 py-3 text-sm text-stone-900 placeholder:text-stone-400 focus:border-(--brand) focus:outline-hidden focus:ring-1 focus:ring-(--brand)"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-medium text-stone-900">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="contact-phone" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 ..." 
                      class="w-full rounded-xl border border-stone-300 px-4 py-3 text-sm text-stone-900 placeholder:text-stone-400 focus:border-(--brand) focus:outline-hidden focus:ring-1 focus:ring-(--brand)"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-message" class="block text-sm font-medium text-stone-900">Message <span class="text-rose-500">*</span></label>
                    <textarea 
                      id="contact-message" 
                      v-model="contactForm.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="How can we assist you?" 
                      class="w-full rounded-xl border border-stone-300 px-4 py-3 text-sm text-stone-900 placeholder:text-stone-400 focus:border-(--brand) focus:outline-hidden focus:ring-1 focus:ring-(--brand)"
                    ></textarea>
                  </div>

                  <div class="space-y-4">
                    <button 
                      type="submit" 
                      class="w-full rounded-full bg-(--brand) px-6 py-3.5 text-sm font-semibold text-white shadow-sm transition hover:bg-(--brand-dark) focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                    >
                      Send Message
                    </button>
                    <p class="text-xs text-stone-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formMessage" aria-live="polite" class="rounded-xl p-4 text-sm font-medium" :class="formStatus === 'error' ? 'bg-red-50 text-red-800' : 'bg-emerald-50 text-emerald-800'">
                    {{ formMessage }}
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-stone-200 bg-white py-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row items-center justify-between gap-6">
          <div class="text-center md:text-left">
            <p class="text-base font-bold text-stone-900">{{ b?.title || "Jugnu's Salon" }}</p>
            <p class="text-xs text-stone-500 mt-1">Professional Beauty Salon in F-7 Markaz, Islamabad.</p>
          </div>

          <div class="flex flex-wrap items-center justify-center gap-6 text-sm text-stone-600 font-medium">
            <a href="#about" class="hover:text-stone-900">About</a>
            <a href="#services" class="hover:text-stone-900">Services</a>
            <a href="#reviews" class="hover:text-stone-900">Reviews</a>
            <a href="#hours" class="hover:text-stone-900">Hours</a>
            <a href="#location" class="hover:text-stone-900">Location</a>
            <a href="#contact" class="hover:text-stone-900">Contact</a>
          </div>

          <div class="text-xs text-stone-400 text-center md:text-right">
            &copy; {{ new Date().getFullYear() }} {{ b?.title || "Jugnu's Salon" }}. All rights reserved.
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed inset-x-0 bottom-0 z-30 flex items-center justify-around border-t border-stone-200 bg-white/95 px-4 py-3 backdrop-blur-md md:hidden pb-[env(safe-area-inset-bottom)]">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex flex-1 items-center justify-center gap-2 rounded-full bg-(--brand-soft) py-2.5 text-sm font-semibold text-(--brand-ink)">
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex flex-1 items-center justify-center gap-2 rounded-full bg-(--brand) py-2.5 text-sm font-semibold text-white ml-2">
        <UIcon name="i-lucide-mail" class="size-4" />
        <span>Enquiry</span>
      </a>
    </div>
  </div>
</template>
