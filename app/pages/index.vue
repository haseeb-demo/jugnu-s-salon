<script setup lang="ts">
import { ref, computed } from 'vue'

const business = {
  title: "Jugnu's Salon",
  category: "Beauty Salon, Hair & Nail Studio",
  categories: ["Beauty salon", "Hair salon", "Nail salon"],
  address: "P393+FPG Jinnah Super Market, Bhittai Rd, F-7 Markaz, Islamabad, 46000, Pakistan",
  phone: "+92 51 2654443",
  review_count: 1314,
  review_rating: 4.3,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLekHRWQFpx8wBSseutSkEqB5sjk4iNS4nkAhCR_IGLTf4YvOz1zg_2HfkFUKFd7uErjToM7wmiZau4SEUbw40KaSQKs8yUuIZ_JqZZ36IakQZX3hwq-7UDLmqbWupRnuEfJOH2X=w408-h725-k-no",
  open_hours: {
    "Monday": ["10:30 AM–8 PM"],
    "Tuesday": ["10:30 AM–8 PM"],
    "Wednesday": ["10:30 AM–8 PM"],
    "Thursday": ["10:30 AM–8 PM"],
    "Friday": ["10:30 AM–8 PM"],
    "Saturday": ["10:30 AM–8 PM"],
    "Sunday": ["8:30 AM–8 PM"]
  },
  services: [
    { name: "Hair Styling & Cuts", description: "Expert cuts, layered styling, curtain bangs, and professional blow-drys by master stylists.", icon: "i-lucide-scissors" },
    { name: "Manicure & Pedicure", description: "Relaxing mani-pedi treatments with meticulous attention to detail and care.", icon: "i-lucide-sparkles" },
    { name: "Gel Nails & Art", description: "Elegant, clean, and durable gel nail applications tailored to your exact style.", icon: "i-lucide-hand" },
    { name: "Professional Makeup", description: "Flawless party, bridal, and event makeup designed to complement your natural features.", icon: "i-lucide-brush" }
  ],
  reviews: [
    {
      Name: "Sehrish Magsi",
      Rating: 5,
      Description: "I had such a lovely experience at Jugnu’s salon F7! I got a layered haircut with curtain bangs, and I absolutely loved how it turned out. The hairstylist (Shahnaz jee) did an amazing job... Really happy with the overall experience and the results. Would definitely recommend them! 🤍",
      When: "2 months ago"
    },
    {
      Name: "hadiya nadeem",
      Rating: 5,
      Description: "I had my gel nails done at Jugnu F7 by Shakila and I absolutely loved the experience! She was so professional, gentle and attentive to every little detail. Definitely recommend her if you’re looking for perfectly done gel nails. ✨💅🏻",
      When: "3 months ago"
    },
    {
      Name: "Malaika Khokhar",
      Rating: 5,
      Description: "Got my party makeup done by MUA Sahil for three events and i truly loved my experience! The makeup complemented my features without looking too heavy and lasted beautifully too. Truly loved the experience and would definitely recommend.",
      When: "3 weeks ago"
    }
  ],
  accessibility: [
    { name: "Wheelchair accessible parking lot", enabled: true },
    { name: "Wheelchair accessible restroom", enabled: true }
  ]
}

const mobileMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | Premier Beauty & Hair Salon in Islamabad`,
  description: `Visit ${business.title} in F-7 Markaz, Islamabad. Professional hair styling, expert makeup, luxurious manicures, pedicures, and nail art. Rated 4.3 stars with over 1,300 reviews.`,
  ogTitle: `${business.title} | Beauty Salon in Islamabad`,
  ogDescription: `Experience premium hair, nail, and makeup services at ${business.title} in F-7 Markaz, Islamabad.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 font-sans selection:ferenz-pink selection:bg-pink-100">
      
      <!-- Top Announcement / Contact Bar -->
      <div class="bg-gray-900 text-gray-200 text-xs py-2 px-4">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2">
          <div class="flex items-center gap-4">
            <span class="flex items-center gap-1.5">
              <UIcon name="i-lucide-map-pin" class="w-3.5 h-3.5 text-pink-400" />
              F-7 Markaz, Jinnah Super Market, Islamabad
            </span>
            <span class="hidden md:flex items-center gap-1.5">
              <UIcon name="i-lucide-clock" class="w-3.5 h-3.5 text-pink-400" />
              Open Daily: 10:30 AM – 8:00 PM (Sun: 8:30 AM start)
            </span>
          </div>
          <div class="flex items-center gap-4">
            <a :href="`tel:${business.phone}`" class="flex items-center gap-1.5 hover:text-white transition-colors">
              <UIcon name="i-lucide-phone" class="w-3.5 h-3.5 text-pink-400" />
              {{ business.phone }}
            </a>
          </div>
        </div>
      </div>

      <!-- Navigation Bar -->
      <header class="sticky top-0 z-50 bg-white/95 backdrop-blur border-b border-gray-100 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full bg-pink-50 flex items-center justify-center text-pink-600 font-bold text-lg shadow-xs">
              J
            </div>
            <div>
              <span class="text-xl font-bold tracking-tight text-gray-900 block">{{ business.title }}</span>
              <span class="text-xs text-gray-500 font-medium tracking-wide uppercase">Islamabad</span>
            </div>
          </div>

          <!-- Desktop Nav Links -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-pink-600 transition-colors">About</a>
            <a href="#services" class="hover:text-pink-600 transition-colors">Services</a>
            <a href="#reviews" class="hover:text-pink-600 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-pink-600 transition-colors">Hours</a>
            <a href="#contact" class="hover:text-pink-600 transition-colors">Contact</a>
          </nav>

          <div class="hidden md:flex items-center gap-3">
            <UButton 
              to="https://www.google.com/maps/place/Jugnu%27s+Salon/@33.718673,73.054323,17z" 
              target="_blank" 
              variant="solid" 
              color="black"
              size="md"
              icon="i-lucide-map"
            >
              Get Directions
            </UButton>
          </div>

          <!-- Mobile Menu Button -->
          <div class="md:hidden flex items-center">
            <UButton
              variant="ghost"
              color="gray"
              icon="i-lucide-menu"
              aria-label="Open Menu"
              @click="mobileMenuOpen = !mobileMenuOpen"
            />
          </div>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 px-4 py-6 space-y-4">
          <nav class="flex flex-col space-y-3 text-base font-medium text-gray-700">
            <a href="#about" @click="mobileMenuOpen = false" class="hover:text-pink-600">About</a>
            <a href="#services" @click="mobileMenuOpen = false" class="hover:text-pink-600">Services</a>
            <a href="#reviews" @click="mobileMenuOpen = false" class="hover:text-pink-600">Reviews</a>
            <a href="#hours" @click="mobileMenuOpen = false" class="hover:text-pink-600">Hours</a>
            <a href="#contact" @click="mobileMenuOpen = false" class="hover:text-pink-600">Contact</a>
          </nav>
          <div class="pt-4 border-t border-gray-100 flex flex-col gap-2">
            <UButton 
              to="https://www.google.com/maps/place/Jugnu%27s+Salon/@33.718673,73.054323,17z" 
              target="_blank" 
              block
              color="black"
            >
              Get Directions
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-pink-50/50 via-white to-white py-16 lg:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 bg-pink-100 text-pink-800 px-3.5 py-1.5 rounded-full text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="w-3.5 h-3.5" />
                <span>Premier Salon in F-7 Markaz</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-tight">
                Elevate Your Style at <span class="text-pink-600">Jugnu's Salon</span>
              </h1>

              <p class="text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
                Your destination for expert hair styling, precision cuts, gorgeous gel nails, and professional event makeup in Islamabad. Trusted by over 1,300 happy clients.
              </p>

              <!-- Ratings card snippet -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center gap-1 bg-white border border-gray-200 px-4 py-2 rounded-xl shadow-xs">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="font-bold text-gray-900 text-sm ml-1">{{ business.review_rating }}</span>
                  <span class="text-gray-500 text-xs">({{ business.review_count }}+ reviews)</span>
                </div>
                <div class="flex items-center gap-2 text-sm text-gray-600 bg-gray-50 px-4 py-2 rounded-xl border border-gray-200">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-pink-600" />
                  <span>Jinnah Super, Islamabad</span>
                </div>
              </div>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton 
                  :to="`tel:${business.phone}`" 
                  size="xl" 
                  color="black"
                  icon="i-lucide-phone-call"
                  class="w-full sm:w-auto justify-center"
                >
                  Book Appointment Now
                </UButton>
                <UButton 
                  to="#services" 
                  size="xl" 
                  variant="outline" 
                  color="gray"
                  class="w-full sm:w-auto justify-center"
                >
                  Explore Services
                </UButton>
              </div>
            </div>

            <!-- Hero Image Preview -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-r from-pink-200 to-rose-100 rounded-3xl blur-lg opacity-70"></div>
                <div class="relative rounded-2xl overflow-hidden border border-gray-200 shadow-2xl bg-white aspect-[4/5]">
                  <img 
                    :src="business.thumbnail" 
                    :alt="business.title"
                    class="w-full h-full object-cover object-center transform hover:scale-105 transition-transform duration-700"
                    loading="eager"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent flex items-end p-6">
                    <div class="text-white">
                      <p class="text-xs uppercase tracking-widest text-pink-300 font-semibold">Featured Salon</p>
                      <p class="text-lg font-bold">F-7 Markaz, Islamabad</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights / Trust Badges -->
      <section class="border-y border-gray-100 bg-gray-50/50 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="bg-white p-6 rounded-2xl border border-gray-200 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-pink-50 text-pink-600 flex items-center justify-center">
                <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <h3 class="text-2xl font-extrabold text-gray-900">{{ business.review_rating }}/5.0</h3>
              <p class="text-xs text-gray-500 mt-1">Google Rating</p>
            </div>
            <div class="bg-white p-6 rounded-2xl border border-gray-200 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-pink-50 text-pink-600 flex items-center justify-center">
                <UIcon name="i-lucide-users" class="w-5 h-5" />
              </div>
              <h3 class="text-2xl font-extrabold text-gray-900">1,300+</h3>
              <p class="text-xs text-gray-500 mt-1">Satisfied Reviews</p>
            </div>
            <div class="bg-white p-6 rounded-2xl border border-gray-200 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-pink-50 text-pink-600 flex items-center justify-center">
                <UIcon name="i-lucide-scissors" class="w-5 h-5" />
              </div>
              <h3 class="text-2xl font-extrabold text-gray-900">Expert Staff</h3>
              <p class="text-xs text-gray-500 mt-1">Master Stylists & MUAs</p>
            </div>
            <div class="bg-white p-6 rounded-2xl border border-gray-200 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-3 rounded-full bg-pink-50 text-pink-600 flex items-center justify-center">
                <UIcon name="i-lucide-accessibility" class="w-5 h-5" />
              </div>
              <h3 class="text-2xl font-extrabold text-gray-900">Accessible</h3>
              <p class="text-xs text-gray-500 mt-1">Parking & Restrooms</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 relative">
              <div class="rounded-3xl overflow-hidden shadow-xl border border-gray-200 aspect-[4/3]">
                <img 
                  :src="business.thumbnail" 
                  alt="Jugnu's Salon Interior & Styling" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-gray-900 text-white p-6 rounded-2xl shadow-xl hidden sm:block max-w-xs">
                <p class="text-xs font-semibold text-pink-400 uppercase tracking-widest">Convenient Location</p>
                <p class="text-sm font-medium mt-1">Jinnah Super Market, F-7 Markaz, Islamabad</p>
              </div>
            </div>

            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 bg-pink-50 text-pink-700 px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
                About Our Salon
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
                Dedicated to Beauty, Elegance, and Personal Care
              </h2>
              <p class="text-gray-600 leading-relaxed">
                Located in the heart of Islamabad at F-7 Markaz, <span class="font-semibold text-gray-900">{{ business.title }}</span> is your premier sanctuary for hair, skin, and nail treatments. Whether you are seeking a fresh layered haircut with curtain bangs, intricate gel nail art, a soothing manicure and pedicure, or stunning event makeup, our experienced professionals deliver exceptional results tailored to you.
              </p>
              
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-gray-900 text-sm">Professional Stylists & Artists</h4>
                    <p class="text-gray-500 text-xs">Skilled professionals specializing in modern cuts, styling, and makeup artistry.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-gray-900 text-sm">Premium Quality Products</h4>
                    <p class="text-gray-500 text-xs">Top-tier hair care and nail products ensuring smooth, long-lasting finishes.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 text-pink-600 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-gray-900 text-sm">Accessible & Welcoming Facility</h4>
                    <p class="text-gray-500 text-xs">Wheelchair accessible parking and amenities for your complete comfort.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton 
                  :to="`tel:${business.phone}`"
                  color="black"
                  size="lg"
                  icon="i-lucide-phone"
                >
                  Call {{ business.phone }}
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-gray-50/50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="bg-pink-100 text-pink-800 px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
              Our Offerings
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Expert Beauty & Salon Services
            </h2>
            <p class="text-gray-600 text-base">
              Discover our core specialties designed to make you look and feel your absolute best.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="(service, index) in business.services" 
              :key="index"
              class="bg-white p-8 rounded-2xl border border-gray-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div>
                <div class="w-12 h-12 rounded-xl bg-pink-50 text-pink-600 flex items-center justify-center mb-6">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold text-gray-900 mb-2">{{ service.name }}</h3>
                <p class="text-gray-600 text-sm leading-relaxed mb-6">{{ service.description }}</p>
              </div>
              <div class="pt-4 border-t border-gray-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-pink-600 uppercase">Book Service</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4 text-pink-600" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <span class="bg-pink-100 text-pink-800 px-3 py-1 rounded-full text-xs font-semibold uppercase tracking-wide">
                Testimonials
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
                Loved by Our Clients
              </h2>
              <p class="text-gray-600 max-w-xl text-base">
                Read real experiences from people who visit us at F-7 Markaz, Islamabad.
              </p>
            </div>
            <div class="flex items-center gap-3 bg-gray-50 border border-gray-200 p-4 rounded-2xl">
              <div class="text-amber-400 flex">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <div>
                <p class="font-bold text-gray-900 text-sm">4.3 out of 5 stars</p>
                <p class="text-xs text-gray-500">Based on 1,314+ Google reviews</p>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="(review, index) in business.reviews" 
              :key="index"
              class="bg-gray-50/70 p-8 rounded-2xl border border-gray-200 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <p class="text-gray-700 text-sm italic leading-relaxed">"{{ review.Description }}"</p>
              </div>
              <div class="pt-6 mt-6 border-t border-gray-200 flex items-center justify-between">
                <div>
                  <h4 class="font-bold text-gray-900 text-sm">{{ review.Name }}</h4>
                  <p class="text-xs text-gray-500">{{ review.When }}</p>
                </div>
                <div class="w-8 h-8 rounded-full bg-pink-100 text-pink-700 flex items-center justify-center font-bold text-xs">
                  {{ review.Name.charAt(0) }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-gray-50/50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Opening Hours -->
            <div class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-3xl border border-gray-200 shadow-xs">
              <div class="flex items-center gap-3 mb-6">
                <div class="w-10 h-10 rounded-xl bg-pink-50 text-pink-600 flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="w-5 h-5" />
                </div>
                <div>
                  <h3 class="text-2xl font-bold text-gray-900">Opening Hours</h3>
                  <p class="text-xs text-gray-500">Visit us during our weekly schedule</p>
                </div>
              </div>

              <div class="space-y-3">
                <div 
                  v-for="(hours, day) in business.open_hours" 
                  :key="day"
                  class="flex justify-between items-center py-2.5 border-b border-gray-100 text-sm"
                >
                  <span class="font-medium text-gray-800">{{ day }}</span>
                  <span class="text-gray-600 font-semibold">{{ hours[0] }}</span>
                </div>
              </div>

              <div class="mt-8 p-4 rounded-xl bg-pink-50 border border-pink-100 flex items-center gap-3 text-pink-900 text-xs font-medium">
                <UIcon name="i-lucide-info" class="w-5 h-5 text-pink-600 shrink-0" />
                <span>Appointments are recommended for weekend visits and special styling services.</span>
              </div>
            </div>

            <!-- Location & Contact -->
            <div id="contact" class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-3xl border border-gray-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-3 mb-6">
                  <div class="w-10 h-10 rounded-xl bg-pink-50 text-pink-600 flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="text-2xl font-bold text-gray-900">Visit & Contact</h3>
                    <p class="text-xs text-gray-500">Find us in F-7 Markaz, Islamabad</p>
                  </div>
                </div>

                <div class="space-y-6 text-sm text-gray-700">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-pink-600 shrink-0 mt-0.5" />
                    <div>
                      <p class="font-semibold text-gray-900">Address</p>
                      <p class="text-gray-600 mt-0.5">{{ business.address }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-pink-600 shrink-0 mt-0.5" />
                    <div>
                      <p class="font-semibold text-gray-900">Phone Number</p>
                      <a :href="`tel:${business.phone}`" class="text-pink-600 hover:underline font-semibold mt-0.5 block">
                        {{ business.phone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-globe" class="w-5 h-5 text-pink-600 shrink-0 mt-0.5" />
                    <div>
                      <p class="font-semibold text-gray-900">Google Maps Profile</p>
                      <a 
                        href="https://www.google.com/maps/place/Jugnu%27s+Salon/@33.718673,73.054323,17z" 
                        target="_blank" 
                        class="text-pink-600 hover:underline mt-0.5 block"
                      >
                        View location and reviews on Google Maps
                      </a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-8 mt-8 border-t border-gray-100 flex flex-col sm:flex-row gap-3">
                <UButton 
                  :to="`tel:${business.phone}`" 
                  color="black"
                  size="lg"
                  icon="i-lucide-phone-call"
                  block
                >
                  Call Now
                </UButton>
                <UButton 
                  to="https://www.google.com/maps/place/Jugnu%27s+Salon/@33.718673,73.054323,17z" 
                  target="_blank" 
                  variant="outline"
                  color="gray"
                  size="lg"
                  icon="i-lucide-navigation"
                  block
                >
                  Get Directions
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-gray-900 text-gray-300 py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-gray-800">
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-full bg-pink-600 text-white flex items-center justify-center font-bold text-lg">
                  J
                </div>
                <span class="text-xl font-bold tracking-tight text-white">{{ business.title }}</span>
              </div>
              <p class="text-sm text-gray-400 leading-relaxed">
                Your premier beauty and hair salon in F-7 Markaz, Islamabad. Dedicated to styling, elegance, and exceptional care.
              </p>
            </div>

            <div>
              <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Quick Links</h4>
              <ul class="space-y-2 text-sm">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
                <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
                <li><a href="#contact" class="hover:text-white transition-colors">Contact & Location</a></li>
              </ul>
            </div>

            <div>
              <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Contact Info</h4>
              <ul class="space-y-3 text-sm">
                <li class="flex items-start gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-pink-500 shrink-0 mt-1" />
                  <span>F-7 Markaz, Jinnah Super Market, Islamabad</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-pink-500 shrink-0" />
                  <a :href="`tel:${business.phone}`" class="hover:text-white transition-colors">{{ business.phone }}</a>
                </li>
              </ul>
            </div>
          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
            <p>Powered by Nuxt & Tailwind CSS</p>
          </div>
        </div>
      </footer>

    </div>
  </UApp>
</template>
