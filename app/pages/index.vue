<script setup lang="ts">
const business = {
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
  phone: "+92 51 2654443",
  review_count: 1314,
  review_rating: 4.3,
  reviews_per_rating: {
    "1": 162,
    "2": 17,
    "3": 48,
    "4": 134,
    "5": 953
  },
  latitude: 33.718672999999995,
  longitude: 73.054323,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLekHRWQFpx8wBSseutSkEqB5sjk4iNS4nkAhCR_IGLTf4YvOz1zg_2HfkFUKFd7uErjToM7wmiZau4SEUbw40KaSQKs8yUuIZ_JqZZ36IakQZX3hwq-7UDLmqbWupRnuEfJOH2X=w1200-k-no",
  open_hours: {
    "Friday": ["10:30 AM–8 PM"],
    "Monday": ["10:30 AM–8 PM"],
    "Saturday": ["10:30 AM–8 PM"],
    "Sunday": ["8:30 AM–8 PM"],
    "Thursday": ["10:30 AM–8 PM"],
    "Tuesday": ["10:30 AM–8 PM"],
    "Wednesday": ["10:30 AM–8 PM"]
  },
  about_options: [
    { name: "Wheelchair accessible parking lot", enabled: true },
    { name: "Wheelchair accessible restroom", enabled: true }
  ],
  user_reviews: [
    {
      Name: "Sehrish Magsi",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVZYQJIvzryIKg3GfdB5rEep1AMUa2czY58h6tTkb1oTCagGvRb=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had such a lovely experience at Jugnu’s salon F7 ! I got a layered haircut with curtain bangs, and I absolutely loved how it turned out. The hairstylist(Shahnaz jee)did an amazing job understanding what I wanted and gave my hair such a beautiful shape and finish.",
      published_at: "2026-09-20T02:45:56Z"
    },
    {
      Name: "hadiya nadeem",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUnXvZJjNpAnTonMPEbgerOsVcugLEI7aAag5Ijuri138nnK_oy=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had my gel nails done at Jugnu F7 by Shakila and I absolutely loved the experience! 🤍 She was so professional, gentle and attentive to every little detail. The application was neat, the shape was exactly how I wanted it.",
      published_at: "2026-08-31T09:50:31Z"
    },
    {
      Name: "Malaika Khokhar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKo17JmL7VqUH8C9gQxUdxmtJ-30meURv1UBu7guOzGDrwxVg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Got my party makeup done by MUA Sahil for three events and i truly loved my experience! He did an amazing job I’d surely recommend everybody to get their’s done by him too bec it was perfect.",
      published_at: "2026-11-09T17:12:21Z"
    },
    {
      Name: "Ru Gee",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKCIw8QutJcizdLT5F9cOKKhR7Tq1T6Ma1eyfCWLvN0Yz6nFSlc=s120-c-rp-mo-ba12-br100",
      Rating: 1,
      Description: "I genuinely like the pedicure service itself, which is the only reason I continue to travel such a long distance to visit this salon. But repeated issues, poor coordination... make the experience frustrating.",
      published_at: "2026-03-30T11:24:59Z",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLf7Mak3mWK32UnXpnWji2OpR2KW3B6BWcmNhJMmfBKzZIq8r7XTCLNHyJkXj1tEwVLpOoZcnL78XRG0z6HqyosswD1bVo9svVmSsbrsC6ZTyoEmLN71AE3QYXhL8RU4ZiM3_5D4pjfk8Ho=w800-k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLclPzmiCfDWBdXO3Xu8CPyR2VHXCWPJnvvPwF6xZhk8KnIF9hw_iop69U-FtAJabuvM8CcKtMjJlygBIA9tX4w2ZjNG599xmqoJ2TpskdtxbR3CxJib-bmRMEbEjGbJ-I1Zy-O5cj0sr-Ib=w800-k-no"
      ]
    },
    {
      Name: "Maham Rana",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUK_SGaIAZL5cm1rgNUM2eNd_VUZqX89OEDgZM6dV_ESWFMirc=s120-c-rp-mo-ba12-br100",
      Rating: 1,
      Description: "Very disappointing experience with Jugnu Salon, Islamabad. I had high expectations, but unfortunately, the makeup and overall service were nowhere near satisfactory.",
      published_at: "2026-10-11T13:07:23Z"
    }
  ],
  place_id: "ChIJH59nX6a_3zgRssYxf9lTbHo"
};

definePageMeta({ colorMode: 'light' });

const isMobileMenuOpen = ref(false);
const todayWeekday = ref<string | null>(null);

onMounted(() => {
  try {
    todayWeekday.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date());
  } catch (e) {
    todayWeekday.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date());
  }
});

const toggleMobileMenu = () => { isMobileMenuOpen.value = !isMobileMenuOpen.value; };
const closeMobileMenu = () => { isMobileMenuOpen.value = false; };

const brandStyles = {
  '--brand': '#be185d',
  '--brand-dark': '#9d174d',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#881337',
};

const telLink = computed(() => `tel:${business.phone.replace(/[^\d+]/g, '')}`);
const mapUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`);
const embedMapUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`);

const navLinks = [
  { label: 'Home', to: '#home' },
  { label: 'Services', to: '#services' },
  { label: 'About', to: '#about' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Visit', to: '#visit' }
];

const hoursList = computed(() => {
  const days = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"];
  return days.map(day => ({
    day,
    hours: business.open_hours[day as keyof typeof business.open_hours]?.[0] || 'Closed'
  }));
});

const ratingStats = computed(() => {
  const total = business.review_count;
  return Object.entries(business.reviews_per_rating)
    .sort(([a], [b]) => Number(b) - Number(a))
    .map(([star, count]) => ({
      star: Number(star),
      count: Number(count),
      percentage: (Number(count) / total) * 100
    }));
});

const formatDate = (iso: string) => {
  const d = new Date(iso);
  return d.toLocaleDateString('en-US', { month: 'long', year: 'numeric' });
};

const handleImageError = (e: Event) => {
  const target = e.target as HTMLImageElement;
  if (target.parentElement) target.parentElement.style.display = 'none';
};

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Experience professional ${business.categories.join(', ')} at ${business.title} in F-7 Markaz, Islamabad. Over 1,300 reviews with a 4.3-star rating.`,
  ogTitle: `${business.title} | ${business.category} in Islamabad`,
  ogDescription: `Professional beauty services in Jinnah Super Market. Hair, nails, and makeup by experienced specialists.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
});

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
});

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
]);

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 });
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 });
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-gray-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-sm">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 h-16 sm:h-20 flex items-center justify-between">
        <a href="#home" class="text-xl sm:text-2xl font-serif font-bold text-gray-900 tracking-tight">{{ business.title }}</a>
        
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink) transition-colors">{{ link.label }}</a>
          <a :href="telLink" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-full text-sm font-semibold transition-all shadow-sm flex items-center gap-2">
            <UIcon name="i-lucide-phone" class="size-4" />
            Call Now
          </a>
        </nav>

        <button @click="toggleMobileMenu" class="md:hidden p-2 text-gray-600 hover:bg-gray-50 rounded-lg transition-colors" :aria-expanded="isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-2" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMobileMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-gray-100 shadow-xl py-6 px-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="closeMobileMenu" class="text-lg font-medium text-gray-900 px-4 py-2 hover:bg-(--brand-soft) hover:text-(--brand-ink) rounded-lg transition-colors">{{ link.label }}</a>
          <a :href="telLink" class="mt-2 bg-(--brand) text-white py-4 rounded-xl text-center font-bold text-lg shadow-lg flex items-center justify-center gap-3">
            <UIcon name="i-lucide-phone" class="size-5" />
            {{ business.phone }}
          </a>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section id="home" class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="max-w-2xl">
            <UBadge color="neutral" variant="subtle" class="mb-6 px-3 py-1 text-xs uppercase tracking-widest font-bold">
              {{ business.category }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-serif font-bold text-gray-900 leading-[1.1] mb-6">
              Beauty Redefined in <span class="text-(--brand-ink)">Islamabad</span>
            </h1>
            <p class="text-xl text-gray-600 mb-10 leading-relaxed max-w-xl">
              From signature haircuts and elegant makeup to meticulous nail care, experience premier grooming services at Jinnah Super Market's most trusted salon.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4 mb-12">
              <a :href="telLink" class="inline-flex items-center justify-center gap-3 bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-full font-bold text-lg transition-all shadow-md active:scale-95">
                <UIcon name="i-lucide-phone" class="size-5" />
                Book Your Session
              </a>
              <a :href="mapUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-3 bg-white border-2 border-gray-100 hover:border-(--brand) hover:text-(--brand-ink) px-8 py-4 rounded-full font-bold text-lg transition-all">
                <UIcon name="i-lucide-map-pin" class="size-5" />
                Find Us in F-7
              </a>
            </div>

            <div class="flex items-center gap-4">
              <div class="flex gap-0.5">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.floor(business.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-gray-200'" class="size-5" />
              </div>
              <span class="text-lg font-bold text-gray-900">{{ business.review_rating }}</span>
              <span class="text-gray-400">·</span>
              <span class="text-gray-600">{{ business.review_count.toLocaleString() }} Google Reviews</span>
            </div>
          </div>

          <div class="relative lg:h-[600px] rounded-3xl overflow-hidden shadow-2xl group">
            <img 
              :src="business.thumbnail" 
              :alt="`${business.title} – ${business.category}`"
              class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
              width="1200"
              height="800"
              fetchpriority="high"
              loading="eager"
              referrerpolicy="no-referrer"
              @error="handleImageError"
            >
            <div class="absolute inset-0 bg-linear-to-t from-black/40 to-transparent pointer-events-none"></div>
            <div class="absolute bottom-8 left-8 right-8">
              <div v-if="todayWeekday" class="bg-white/90 backdrop-blur-md px-6 py-4 rounded-2xl inline-flex items-center gap-3 shadow-lg">
                <div class="size-3 rounded-full bg-emerald-500 animate-pulse"></div>
                <span class="text-sm font-bold text-gray-900">Today: {{ business.open_hours[todayWeekday as keyof typeof business.open_hours]?.[0] }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-gray-50 py-12 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center md:items-start">
              <span class="text-sm text-gray-500 font-medium mb-1">Top Rated</span>
              <span class="text-2xl font-serif font-bold text-gray-900">{{ business.review_rating }} Stars</span>
            </div>
            <div class="flex flex-col items-center md:items-start">
              <span class="text-sm text-gray-500 font-medium mb-1">Location</span>
              <span class="text-2xl font-serif font-bold text-gray-900">F-7 Markaz</span>
            </div>
            <div class="flex flex-col items-center md:items-start">
              <span class="text-sm text-gray-500 font-medium mb-1">Expertise</span>
              <span class="text-2xl font-serif font-bold text-gray-900">{{ business.categories.length }} Specialties</span>
            </div>
            <div class="flex flex-col items-center md:items-start">
              <span class="text-sm text-gray-500 font-medium mb-1">Reviews</span>
              <span class="text-2xl font-serif font-bold text-gray-900">{{ business.review_count.toLocaleString() }}+</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="max-w-xl">
              <h2 class="text-4xl md:text-5xl font-serif font-bold text-gray-900 mb-6">Signature Services</h2>
              <p class="text-lg text-gray-600">Specialized beauty treatments curated for elegance. Our team of professionals uses premium products to ensure lasting results.</p>
            </div>
            <a :href="telLink" class="text-(--brand-ink) font-bold flex items-center gap-2 group">
              View full price list via phone
              <UIcon name="i-lucide-arrow-right" class="size-5 transition-transform group-hover:translate-x-1" />
            </a>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 bg-(--brand-soft) rounded-3xl border border-gray-100 flex flex-col items-start h-full">
              <div class="size-14 bg-white rounded-2xl flex items-center justify-center text-(--brand-ink) mb-8 shadow-sm">
                <UIcon name="i-lucide-scissors" class="size-8" />
              </div>
              <h3 class="text-2xl font-serif font-bold text-gray-900 mb-4">Hair Artistry</h3>
              <p class="text-gray-600 mb-6 flex-grow">From layered haircuts and curtain bangs to professional blow-drys and styling. Our stylists (including Shahnaz jee and Rimsha) specialize in creating the perfect shape for your face.</p>
              <UBadge variant="soft" color="neutral" class="mt-auto">Reviewer Favorite</UBadge>
            </div>

            <div class="p-8 bg-white rounded-3xl border border-gray-100 flex flex-col items-start h-full shadow-xs">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-8 shadow-sm">
                <UIcon name="i-lucide-sparkles" class="size-8" />
              </div>
              <h3 class="text-2xl font-serif font-bold text-gray-900 mb-4">Professional Makeup</h3>
              <p class="text-gray-600 mb-6 flex-grow">Expertly applied party and event makeup that complements your natural features. Our MUA team (including Sahil) ensures a finish that lasts beautifully throughout your event.</p>
              <UBadge variant="soft" color="neutral" class="mt-auto">Event Ready</UBadge>
            </div>

            <div class="p-8 bg-(--brand-soft) rounded-3xl border border-gray-100 flex flex-col items-start h-full">
              <div class="size-14 bg-white rounded-2xl flex items-center justify-center text-(--brand-ink) mb-8 shadow-sm">
                <UIcon name="i-lucide-hand" class="size-8" />
              </div>
              <h3 class="text-2xl font-serif font-bold text-gray-900 mb-4">Nail Lounge</h3>
              <p class="text-gray-600 mb-6 flex-grow">Gel nail applications, elegant manicures, and relaxing pedicures. Clients highly recommend Shakila for her gentle and attentive detail to nail shape and finish.</p>
              <UBadge variant="soft" color="neutral" class="mt-auto">Top Rated</UBadge>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16 items-center">
          <div class="order-2 md:order-1">
            <h2 class="text-4xl md:text-5xl font-serif font-bold text-gray-900 mb-8">Elegance and Comfort in the Heart of F-7</h2>
            <div class="space-y-6 text-lg text-gray-600 leading-relaxed">
              <p>Located in Islamabad's Jinnah Super Market, {{ business.title }} has become a staple for premium beauty care. Our spacious facility is designed to provide a serene escape from the city hustle.</p>
              <p>We take pride in our diverse team of specialists who excel in their respective fields, from hair styling to therapeutic nail treatments. We are committed to maintaining a professional and welcoming environment for every guest.</p>
            </div>
            
            <div class="mt-12 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div v-for="opt in business.about_options" :key="opt.name" class="flex items-center gap-3">
                <div class="size-6 rounded-full bg-emerald-100 flex items-center justify-center text-emerald-600">
                  <UIcon name="i-lucide-check" class="size-4" />
                </div>
                <span class="text-sm font-medium text-gray-700">{{ opt.name }}</span>
              </div>
            </div>
          </div>
          <div class="order-1 md:order-2 grid grid-cols-2 gap-4">
            <div class="space-y-4 pt-12">
              <div class="aspect-square bg-gray-200 rounded-3xl overflow-hidden">
                <img :src="business.thumbnail" alt="" class="w-full h-full object-cover grayscale opacity-50" @error="handleImageError" />
              </div>
              <div class="aspect-[3/4] bg-(--brand-soft) rounded-3xl flex items-center justify-center p-8">
                <UIcon name="i-lucide-heart" class="size-16 text-(--brand-ink) opacity-20" />
              </div>
            </div>
            <div class="space-y-4">
              <div class="aspect-[3/4] bg-white rounded-3xl border border-gray-200 overflow-hidden shadow-lg">
                <img :src="business.thumbnail" alt="" class="w-full h-full object-cover" @error="handleImageError" />
              </div>
              <div class="aspect-square bg-gray-900 rounded-3xl flex items-end p-6">
                <p class="text-white font-serif font-bold text-xl leading-tight">Serving Islamabad with Excellence</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-serif font-bold text-gray-900 mb-4">Guest Experience</h2>
            <p class="text-gray-500">Real moments shared by our community on Google</p>
          </div>
          
          <div class="columns-1 sm:columns-2 lg:columns-3 gap-6 space-y-6">
            <div v-for="review in business.user_reviews.filter(r => r.Images)" :key="review.Name" class="break-inside-avoid">
              <div v-for="(img, idx) in review.Images" :key="idx" class="rounded-2xl overflow-hidden mb-6 shadow-sm border border-gray-100 group">
                <img 
                  :src="img" 
                  :alt="`Photo shared by ${review.Name} in a Google review`"
                  class="w-full h-auto transition-transform duration-500 group-hover:scale-105"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                >
                <div class="p-3 bg-white text-[10px] text-gray-400 font-medium">Shared by {{ review.Name }}</div>
              </div>
            </div>
            <!-- Thumbnail as fall-back -->
            <div class="break-inside-avoid rounded-2xl overflow-hidden shadow-sm border border-gray-100">
              <img :src="business.thumbnail" alt="Jugnu's Salon Interior" class="w-full h-auto" loading="lazy" referrerpolicy="no-referrer" @error="handleImageError">
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-3 gap-16">
            <div>
              <div class="sticky top-32">
                <h2 class="text-4xl font-serif font-bold text-gray-900 mb-6">Loved by Thousands</h2>
                <div class="flex items-center gap-6 mb-8">
                  <span class="text-6xl font-serif font-bold text-gray-900">{{ business.review_rating }}</span>
                  <div>
                    <div class="flex gap-1 mb-1">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.floor(business.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-gray-200'" class="size-6" />
                    </div>
                    <p class="text-gray-600 font-medium">Based on {{ business.review_count.toLocaleString() }} reviews</p>
                  </div>
                </div>

                <div class="space-y-3 mb-10">
                  <div v-for="stat in ratingStats" :key="stat.star" class="flex items-center gap-4 text-sm font-medium">
                    <span class="w-3 text-gray-500">{{ stat.star }}</span>
                    <div class="flex-grow h-2 bg-gray-200 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${stat.percentage}%` }"></div>
                    </div>
                    <span class="w-12 text-right text-gray-400">{{ Math.round(stat.percentage) }}%</span>
                  </div>
                </div>

                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-gray-900 font-bold hover:text-(--brand-ink) transition-colors">
                  Read all reviews on Google
                  <UIcon name="i-lucide-globe" class="size-5" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-2 space-y-8">
              <div v-for="review in business.user_reviews" :key="review.Name" class="bg-white p-8 rounded-3xl border border-gray-100 shadow-xs hover:shadow-md transition-shadow duration-300">
                <div class="flex items-center justify-between mb-6">
                  <div class="flex items-center gap-4">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="border border-gray-100" />
                    <div>
                      <h4 class="font-bold text-gray-900">{{ review.Name }}</h4>
                      <p class="text-xs text-gray-400">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex gap-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'text-amber-400 fill-amber-400' : 'text-gray-200'" class="size-4" />
                  </div>
                </div>
                <p class="text-gray-700 leading-relaxed whitespace-pre-line">{{ review.Description }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours -->
      <section class="py-24 border-b border-gray-100">
        <div class="max-w-4xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-serif font-bold text-gray-900 mb-4">Opening Hours</h2>
            <p class="text-gray-500">Plan your visit for a pampering session</p>
          </div>
          <div class="bg-white border border-gray-100 rounded-3xl overflow-hidden shadow-sm">
            <div v-for="row in hoursList" :key="row.day" class="flex items-center justify-between p-6 border-b border-gray-50 last:border-0" :class="{ 'bg-(--brand-soft) text-(--brand-ink)': todayWeekday === row.day }">
              <span class="font-bold">{{ row.day }}</span>
              <span class="font-medium" :class="row.hours === 'Closed' ? 'text-red-500' : ''">{{ row.hours }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us -->
      <section id="visit" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-4xl md:text-5xl font-serif font-bold text-gray-900 mb-8">Visit Our F-7 Studio</h2>
              <div class="space-y-8 mb-12">
                <div class="flex items-start gap-4">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) shrink-0 shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900 mb-1">Our Address</h3>
                    <p class="text-gray-600 leading-relaxed">{{ business.address }}</p>
                    <a :href="mapUrl" target="_blank" rel="noopener noreferrer" class="mt-2 inline-flex items-center gap-1 text-(--brand-ink) text-sm font-bold hover:underline">Get Directions</a>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-12 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) shrink-0 shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900 mb-1">Call for Appointment</h3>
                    <p class="text-gray-600 text-lg font-medium">{{ business.phone }}</p>
                  </div>
                </div>
              </div>
              
              <a :href="telLink" class="inline-flex items-center justify-center gap-3 bg-gray-900 text-white px-10 py-5 rounded-2xl font-bold text-xl hover:bg-black transition-all shadow-lg w-full sm:w-auto">
                <UIcon name="i-lucide-phone" class="size-6" />
                Contact Front Desk
              </a>
            </div>
            <div class="rounded-3xl overflow-hidden border-8 border-white shadow-2xl h-[450px] bg-gray-100">
              <iframe 
                :src="embedMapUrl" 
                class="w-full h-full border-0 grayscale opacity-80 hover:grayscale-0 hover:opacity-100 transition-all duration-500" 
                :title="`Map showing ${business.title}`"
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-20">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-1">
            <a href="#home" class="text-2xl font-serif font-bold text-white tracking-tight mb-6 block">{{ business.title }}</a>
            <p class="text-sm leading-relaxed mb-6">Expert beauty, hair, and nail services in the heart of Islamabad since our founding. Committed to excellence in every detail.</p>
            <div class="flex items-center gap-4">
              <UIcon name="i-lucide-star" class="text-amber-400 size-5" />
              <span class="text-white font-bold">{{ business.review_rating }} / 5.0 Rating</span>
            </div>
          </div>
          
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Services</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="cat in business.categories" :key="cat" class="text-gray-400">{{ cat }}</li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Contact</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-(--brand)" />
                {{ business.complete_address.street }}, {{ business.complete_address.city }}
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-(--brand)" />
                {{ business.phone }}
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white">View on Google Maps</a>
            <span>Photos & Ratings provided by Google Business</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@font-face {
  font-family: 'DM Serif Display';
  font-style: normal;
  font-weight: 400;
  font-display: swap;
  src: url(https://fonts.gstatic.com/s/dmserifdisplay/v15/-nFvOG829Oofr2wohFbTp9i9WyEJIsU.woff2) format('woff2');
}

.font-serif {
  font-family: 'DM Serif Display', serif;
}
</style>
