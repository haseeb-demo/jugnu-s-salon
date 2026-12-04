<script setup lang="ts">
const business = {
  title: "Jugnu's Salon",
  category: "Beauty & Hair Salon",
  categories: ["Beauty salon", "Hair salon", "Nail salon"],
  address: "P393+FPG Jinnah super, Market Bhittai Rd, F-7 Markaz, Islamabad, 46000, Pakistan",
  phone: "+92 51 2654443",
  review_count: 1314,
  review_rating: 4.3,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLekHRWQFpx8wBSseutSkEqB5sjk4iNS4nkAhCR_IGLTf4YvOz1zg_2HfkFUKFd7uErjToM7wmiZau4SEUbw40KaSQKs8yUuIZ_JqZZ36IakQZX3hwq-7UDLmqbWupRnuEfJOH2X=w408-h725-k-no",
  open_hours: {
    Monday: ["10:30 AM–8 PM"],
    Tuesday: ["10:30 AM–8 PM"],
    Wednesday: ["10:30 AM–8 PM"],
    Thursday: ["10:30 AM–8 PM"],
    Friday: ["10:30 AM–8 PM"],
    Saturday: ["10:30 AM–8 PM"],
    Sunday: ["8:30 AM–8 PM"]
  },
  services: [
    { name: "Hair Styling & Cuts", desc: "Expert layered haircuts, curtain bangs, blow-drys, and custom styling.", icon: "i-lucide-scissors" },
    { name: "Nail Care & Art", desc: "Flawless gel nails, manicures, and pedicures with meticulous detailing.", icon: "i-lucide-sparkles" },
    { name: "Professional Makeup", desc: "Bridal, party, and event makeup tailored to enhance your natural features.", icon: "i-lucide-palette" },
    { name: "Spa & Treatments", desc: "Relaxing wellness care, hair treatments, and personalized beauty therapy.", icon: "i-lucide-heart" }
  ],
  user_reviews: [
    {
      Name: "Sehrish Magsi",
      Rating: 5,
      Description: "I had such a lovely experience at Jugnu’s salon F7 ! I got a layered haircut with curtain bangs, and I absolutely loved how it turned out. The hairstylist did an amazing job understanding what I wanted.",
      When: "2 months ago"
    },
    {
      Name: "hadiya nadeem",
      Rating: 5,
      Description: "I had my gel nails done at Jugnu F7 by Shakila and I absolutely loved the experience! She was so professional, gentle and attentive to every little detail.",
      When: "3 months ago"
    },
    {
      Name: "Malaika Khokhar",
      Rating: 5,
      Description: "Got my party makeup done by MUA Sahil for three events and i truly loved my experience! The makeup complemented my features without looking too heavy.",
      When: "3 weeks weeks ago"
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Experience professional hair styling, nail care, and beauty treatments at ${business.title} located in F-7 Markaz, Islamabad. Book your appointment today.`,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: `Professional beauty and hair salon in Islamabad. Explore our services, reviews, and opening hours.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

const mobileMenuOpen = ref(false)
const currentYear = new Date().getFullYear()
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 selection:bg-rose-100 selection:text-rose-900 font-sans antialiased">
      <!-- Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <NuxtLink to="#" class="flex items-center gap-3 group">
            <div class="w-10 h-10 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 font-serif font-bold text-xl group-hover:bg-rose-100 transition-colors">
              J
            </div>
            <div>
              <span class="font-serif text-xl font-bold tracking-tight text-gray-900 block">{{ business.title }}</span>
              <span class="text-xs text-rose-600 font-medium tracking-widest uppercase">F-7 Markaz, Islamabad</span>
            </div>
          </NuxtLink>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-rose-600 transition-colors">About</a>
            <a href="#services" class="hover:text-rose-600 transition-colors">Services</a>
            <a href="#hours" class="hover:text-rose-600 transition-colors">Hours</a>
            <a href="#reviews" class="hover:text-rose-600 transition-colors">Reviews</a>
            <a href="#contact" class="hover:text-rose-600 transition-colors">Contact</a>
          </nav>

          <!-- Action CTA -->
          <div class="hidden sm:flex items-center gap-4">
            <a :href="`tel:${business.phone}`" class="inline-flex items-center justify-center px-5 py-2.5 rounded-full bg-rose-600 text-white text-sm font-medium hover:bg-rose-700 transition-colors shadow-sm hover:shadow">
              <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
              Book Appointment
            </a>
          </div>

          <!-- Mobile menu button -->
          <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden p-2 rounded-lg text-gray-600 hover:text-gray-900 hover:bg-gray-100">
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile menu -->
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 px-4 pt-2 pb-6 space-y-3">
          <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-600 hover:text-rose-600">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-600 hover:text-rose-600">Services</a>
          <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-600 hover:text-rose-600">Hours</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-600 hover:text-rose-600">Reviews</a>
          <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-600 hover:text-rose-600">Contact</a>
          <div class="pt-2">
            <a :href="`tel:${business.phone}`" class="w-full flex items-center justify-center px-5 py-3 rounded-xl bg-rose-600 text-white text-sm font-medium hover:bg-rose-700 transition-colors">
              <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </header>

      <main>
        <!-- Hero Section -->
        <section class="relative overflow-hidden bg-gradient-to-b from-rose-50/50 via-white to-white py-20 lg:py-32">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
              <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
                <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-rose-100/80 text-rose-800 text-xs font-semibold tracking-wide uppercase">
                  <UIcon name="i-lucide-sparkles" class="w-3.5 h-3.5 text-rose-600" />
                  Premier Beauty Sanctuary in Islamabad
                </div>
                
                <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold tracking-tight text-gray-900 leading-[1.15]">
                  Enhance Your Natural Elegance at <span class="text-rose-600 italic">Jugnu's Salon</span>
                </h1>
                
                <p class="text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                  Step into an oasis of beauty and pampering located in the heart of F-7 Markaz. From precision haircuts and luxury manicures to professional event makeup, our expert stylists deliver exceptional care tailored just for you.
                </p>

                <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                  <a :href="`tel:${business.phone}`" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-full bg-rose-600 text-white font-medium hover:bg-rose-700 transition-all shadow-lg shadow-rose-600/20">
                    <UIcon name="i-lucide-calendar" class="w-5 h-5 mr-2" />
                    Book Your Visit
                  </a>
                  <a href="#services" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-full bg-white text-gray-800 font-medium border border-gray-200 hover:bg-gray-50 transition-all">
                    Explore Services
                  </a>
                </div>

                <!-- Rating badge -->
                <div class="pt-4 flex items-center justify-center lg:justify-start gap-3">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-sm font-bold text-gray-900">{{ business.review_rating }} / 5.0</span>
                  <span class="text-sm text-gray-500">({{ business.review_count }}+ verified Google reviews)</span>
                </div>
              </div>

              <!-- Hero Image / Thumbnail -->
              <div class="lg:col-span-5 relative">
                <div class="relative mx-auto max-w-md lg:max-w-none">
                  <div class="absolute -inset-4 bg-rose-200/50 rounded-3xl blur-2xl -z-10 transform rotate-3"></div>
                  <div class="rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-white aspect-[4/5]">
                    <img 
                      :src="business.thumbnail" 
                      alt="Jugnu's Salon Interior & Services" 
                      class="w-full h-full object-cover transform hover:scale-105 transition-transform duration-700"
                    />
                  </div>
                  <!-- Floating badge -->
                  <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-gray-100 hidden sm:flex items-center gap-3">
                    <div class="w-12 h-12 rounded-xl bg-rose-50 flex items-center justify-center text-rose-600">
                      <UIcon name="i-lucide-award" class="w-6 h-6" />
                    </div>
                    <div>
                      <p class="text-xs text-gray-500 font-medium">Trusted Professionals</p>
                      <p class="text-sm font-bold text-gray-900">Expert Stylists & MUA</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Trust Highlights -->
        <section class="border-y border-gray-100 bg-gray-50/50 py-12">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
              <div class="flex items-center gap-4 p-6 rounded-2xl bg-white border border-gray-100 shadow-sm">
                <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-gray-900">Prime Location</h3>
                  <p class="text-sm text-gray-600">Jinnah Super, F-7 Markaz, Islamabad</p>
                </div>
              </div>

              <div class="flex items-center gap-4 p-6 rounded-2xl bg-white border border-gray-100 shadow-sm">
                <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-clock" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-gray-900">Open 7 Days a Week</h3>
                  <p class="text-sm text-gray-600">Convenient daily hours from 10:30 AM</p>
                </div>
              </div>

              <div class="flex items-center gap-4 p-6 rounded-2xl bg-white border border-gray-100 shadow-sm">
                <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-accessibility" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-gray-900">Accessible Facility</h3>
                  <p class="text-sm text-gray-600">Wheelchair accessible parking & restroom</p>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-24 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              <div class="lg:col-span-6 space-y-6">
                <span class="text-xs font-semibold tracking-widest text-rose-600 uppercase">About Our Salon</span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 leading-tight">
                  Dedicated to Your Beauty & Complete Relaxation
                </h2>
                <p class="text-gray-600 leading-relaxed">
                  Located in Islamabad’s vibrant F-7 Markaz, Jugnu's Salon is your premier destination for comprehensive beauty and grooming care. Whether you are prepping for a special celebration or taking time out for routine maintenance, our dedicated team of hair stylists, makeup artists, and nail technicians ensure a wonderful experience.
                </p>
                <div class="grid grid-cols-2 gap-6 pt-4">
                  <div class="border-l-2 border-rose-600 pl-4">
                    <p class="font-bold text-2xl text-gray-900">1,300+</p>
                    <p class="text-sm text-gray-500">Happy Clients Reviewed</p>
                  </div>
                  <div class="border-l-2 border-rose-600 pl-4">
                    <p class="font-bold text-2xl text-gray-900">3 Core</p>
                    <p class="text-sm text-gray-500">Specialized Studios</p>
                  </div>
                </div>
              </div>
              <div class="lg:col-span-6">
                <div class="grid grid-cols-2 gap-4">
                  <div class="space-y-4">
                    <div class="rounded-2xl overflow-hidden shadow-md aspect-[4/3] bg-gray-100">
                      <img :src="business.thumbnail" alt="Salon ambiance" class="w-full h-full object-cover" />
                    </div>
                    <div class="rounded-2xl bg-rose-50 p-6 flex flex-col justify-center">
                      <p class="font-serif font-bold text-rose-900 text-lg">Hair, Nails & Makeup</p>
                      <p class="text-xs text-rose-700 mt-1">All under one roof in Jinnah Super.</p>
                    </div>
                  </div>
                  <div class="space-y-4 pt-8">
                    <div class="rounded-2xl bg-gray-900 text-white p-6 flex flex-col justify-center">
                      <p class="font-serif font-bold text-white text-lg">Professional Care</p>
                      <p class="text-xs text-gray-300 mt-1">Experienced and attentive specialists.</p>
                    </div>
                    <div class="rounded-2xl overflow-hidden shadow-md aspect-[4/3] bg-gray-100">
                      <img :src="business.thumbnail" alt="Styling session" class="w-full h-full object-cover" />
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Services Section -->
        <section id="services" class="py-24 bg-gray-50/50">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
              <span class="text-xs font-semibold tracking-widest text-rose-600 uppercase">Our Offerings</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">Specialized Salon Services</h2>
              <p class="text-gray-600">Discover our range of professional beauty treatments designed to refresh your look and uplift your confidence.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
              <div v-for="(service, idx) in business.services" :key="idx" class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm hover:shadow-md transition-shadow group flex flex-col justify-between">
                <div>
                  <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                    <UIcon :name="service.icon" class="w-6 h-6" />
                  </div>
                  <h3 class="text-xl font-bold text-gray-900 mb-2">{{ service.name }}</h3>
                  <p class="text-gray-600 text-sm leading-relaxed mb-6">{{ service.desc }}</p>
                </div>
                <a :href="`tel:${business.phone}`" class="inline-flex items-center text-sm font-semibold text-rose-600 hover:text-rose-700">
                  Book Service <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>
          </div>
        </section>

        <!-- Customer Reviews -->
        <section id="reviews" class="py-24 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
              <div class="space-y-4">
                <span class="text-xs font-semibold tracking-widest text-rose-600 uppercase">Testimonials</span>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">What Our Clients Say</h2>
                <p class="text-gray-600">Read verified feedback from our valued customers.</p>
              </div>
              <div class="mt-6 md:mt-0 flex items-center gap-3 bg-gray-50 px-6 py-3 rounded-2xl border border-gray-100">
                <div class="flex text-amber-400">
                  <UIcon name="i-lucide-star" class="w-5 h-5 fill-amber-400" />
                </div>
                <div>
                  <p class="text-sm font-bold text-gray-900">{{ business.review_rating }} out of 5</p>
                  <p class="text-xs text-gray-500">Based on {{ business.review_count }} reviews</p>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
              <div v-for="(review, idx) in business.user_reviews" :key="idx" class="bg-gray-50/50 rounded-2xl p-8 border border-gray-100 flex flex-col justify-between">
                <div class="space-y-4">
                  <div class="flex items-center justify-between">
                    <div class="flex text-amber-400">
                      <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-400 text-amber-400" />
                    </div>
                    <span class="text-xs text-gray-400">{{ review.When }}</span>
                  </div>
                  <p class="text-gray-700 text-sm leading-relaxed italic">"{{ review.Description }}"</p>
                </div>
                <div class="pt-6 mt-6 border-t border-gray-200/60 flex items-center justify-between">
                  <span class="font-bold text-gray-900 text-sm">{{ review.Name }}</span>
                  <span class="text-xs text-rose-600 bg-rose-50 px-2.5 py-1 rounded-full font-medium">Verified Google Review</span>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Hours and Location Section -->
        <section id="hours" class="py-24 bg-gray-50/50 border-t border-gray-100">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
              <!-- Opening Hours -->
              <div class="lg:col-span-6 bg-white rounded-3xl p-8 sm:p-10 border border-gray-100 shadow-sm">
                <div class="flex items-center gap-3 mb-6">
                  <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <h3 class="text-2xl font-serif font-bold text-gray-900">Opening Hours</h3>
                </div>
                <p class="text-sm text-gray-600 mb-6">We are open 7 days a week to serve you. Visit us or call ahead to book your spot.</p>

                <div class="space-y-3">
                  <div v-for="(hours, day) in business.open_hours" :key="day" class="flex justify-between items-center py-2.5 border-b border-gray-100 text-sm">
                    <span class="font-medium text-gray-900">{{ day }}</span>
                    <span class="text-gray-600 font-medium">{{ hours[0] }}</span>
                  </div>
                </div>
              </div>

              <!-- Location & Visit -->
              <div id="contact" class="lg:col-span-6 bg-white rounded-3xl p-8 sm:p-10 border border-gray-100 shadow-sm flex flex-col justify-between">
                <div>
                  <div class="flex items-center gap-3 mb-6">
                    <div class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <h3 class="text-2xl font-serif font-bold text-gray-900">Visit Our Salon</h3>
                  </div>
                  
                  <div class="space-y-6 text-sm text-gray-600">
                    <div>
                      <p class="font-semibold text-gray-900 mb-1">Address</p>
                      <p class="leading-relaxed">{{ business.address }}</p>
                    </div>

                    <div>
                      <p class="font-semibold text-gray-900 mb-1">Phone Number</p>
                      <a :href="`tel:${business.phone}`" class="text-rose-600 font-semibold hover:underline flex items-center gap-2">
                        <UIcon name="i-lucide-phone" class="w-4 h-4" />
                        {{ business.phone }}
                      </a>
                    </div>

                    <div>
                      <p class="font-semibold text-gray-900 mb-1">Accessibility</p>
                      <p class="text-gray-600">Wheelchair accessible parking lot and restroom available.</p>
                    </div>
                  </div>
                </div>

                <div class="pt-8 mt-8 border-t border-gray-100 flex flex-col sm:flex-row gap-4">
                  <a :href="`tel:${business.phone}`" class="flex-1 inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-rose-600 text-white font-medium hover:bg-rose-700 transition-colors shadow-sm">
                    <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                    Call Now
                  </a>
                  <a :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(business.title + ' ' + business.address)}`" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-gray-100 text-gray-900 font-medium hover:bg-gray-200 transition-colors">
                    <UIcon name="i-lucide-navigation" class="w-4 h-4 mr-2" />
                    Get Directions
                  </a>
                </div>
              </div>
            </div>
          </div>
        </section>
      </main>

      <!-- Footer -->
      <footer class="bg-gray-900 text-white pt-16 pb-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-gray-800">
            <div class="space-y-4">
              <h3 class="font-serif text-xl font-bold">{{ business.title }}</h3>
              <p class="text-sm text-gray-400 leading-relaxed">
                Your premier destination for expert hair styling, manicures, pedicures, and makeup in F-7 Markaz, Islamabad.
              </p>
            </div>

            <div>
              <h4 class="font-semibold text-sm tracking-wider uppercase text-gray-300 mb-4">Quick Links</h4>
              <ul class="space-y-2 text-sm text-gray-400">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
                <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
                <li><a href="#contact" class="hover:text-white transition-colors">Contact & Visit</a></li>
              </ul>
            </div>

            <div>
              <h4 class="font-semibold text-sm tracking-wider uppercase text-gray-300 mb-4">Categories</h4>
              <ul class="space-y-2 text-sm text-gray-400">
                <li v-for="(cat, idx) in business.categories" :key="idx">{{ cat }}</li>
              </ul>
            </div>

            <div>
              <h4 class="font-semibold text-sm tracking-wider uppercase text-gray-300 mb-4">Get in Touch</h4>
              <p class="text-sm text-gray-400 mb-2">{{ business.address }}</p>
              <a :href="`tel:${business.phone}`" class="text-rose-400 font-semibold text-sm hover:underline block mb-4">{{ business.phone }}</a>
              <a :href="`tel:${business.phone}`" class="inline-flex items-center justify-center px-4 py-2 rounded-lg bg-rose-600 text-white text-xs font-semibold hover:bg-rose-700 transition-colors">
                Book Appointment
              </a>
            </div>
          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500">
            <p>&copy; {{ currentYear }} {{ business.title }}. All rights reserved.</p>
            <p class="mt-4 sm:mt-0">Designed for elegance and quality care in Islamabad.</p>
          </div>
        </div>
      </footer>
    </div>
  </UApp>
</template>
