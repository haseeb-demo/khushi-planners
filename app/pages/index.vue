<script setup lang="ts">
import { ref, computed } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: 'Khushi planners',
  category: 'Event planner',
  categories: ['Event planner', 'Service establishment'],
  phone: '+92 312 5390041',
  review_count: 7,
  review_rating: 5,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 0, '5': 7 },
  latitude: 30.3629572,
  longitude: 68.9966984,
  timezone: 'Asia/Karachi',
  link: 'https://www.google.com/maps/place/Khushi+planners/data=!4m7!3m6!1s0xaa3b7ee86894ebb9:0xbc83f5a6df4623b5!8m2!3d30.3629572!4d68.9966984!16s%2Fg%2F11yrn5rvpb!19sChIJueuUaOh-O6oRtSNG36b1g7w?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  user_reviews: [
    {
      Name: 'Amber Raza',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjXvwlikT99L2mmkWzUjJk8dIEFg7qPKj0tTqX2zmccUgmjK42Lu=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'We really love your art 🖼️ The ring tray and gajras were absolutely beautiful. The detailing and finish were amazing. Thank you for such lovely work!',
      When: '11 months ago',
      published_at: '2025-12-17T18:28:03.256274Z',
      author_url: 'https://www.google.com/maps/contrib/110387925530310477421/reviews?hl=en-US'
    },
    {
      Name: 'Sumeet Hameed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVQtTrVwB9z5yX0IlojTuZ6jNCJDscpNFvpozM9KMeczVrxW2DK=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Highly Recommended!\nGreat coordination, excellent communication and flawless arrangements. Worth every penny!',
      When: '11 months ago',
      published_at: '2025-12-17T15:29:41.119477Z',
      author_url: 'https://www.google.com/maps/contrib/112875955914784619796/reviews?hl=en-US'
    },
    {
      Name: 'Farwa Hassan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocI3d87MEoeImyE6LbGxaatxLOPdimrYZ5zeBxS4UvOzD3UqSA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Adorable art so beautiful',
      When: '11 months ago',
      published_at: '2025-12-19T18:06:50.197283Z',
      author_url: 'https://www.google.com/maps/contrib/114807267732907498086/reviews?hl=en-US'
    },
    {
      Name: 'Ayesha Saleem',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKxSLLT8_gNqrSVSU3pCykE499nymzs_i9fwdeMgLZ2UdK0_Q=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Good',
      When: '11 months ago',
      published_at: '2025-12-17T14:01:48.170785Z',
      author_url: 'https://www.google.com/maps/contrib/108695020448068602658/reviews?hl=en-US'
    },
    {
      Name: 'Sayida Irha',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLo_m02UOqDtuky515bKIpPhzppsoteH_BakZBObLN7PmL32A=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      When: '11 months ago',
      published_at: '2025-12-19T15:26:21.748511Z',
      author_url: 'https://www.google.com/maps/contrib/106887894618586067204/reviews?hl=en-US'
    }
  ]
}

const themeVars = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const mobileMenuOpen = ref(false)

const validReviews = computed(() => business.user_reviews.filter(r => r.Description && r.Description.trim().length > 0))

const telHref = computed(() => `tel:${business.phone.replace(/[^\+\d]/g, '')}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: 'Khushi planners | Event planner',
  description: 'Khushi planners is a top-rated event planning service with exceptional client reviews for artistic detailing, coordination, and memorable arrangements.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Khushi planners | Event planner',
  twitterDescription: 'Khushi planners is a top-rated event planning service with exceptional client reviews for artistic detailing, coordination, and memorable arrangements.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

function formatDate(dateStr: string) {
  try {
    const d = new Date(dateStr)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return 'Recent'
  }
}
</script>

<template>
  <div :style="themeVars" class="min-h-dvh bg-white text-gray-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-gray-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#" class="text-lg font-serif font-bold text-gray-900 tracking-tight">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-gray-900 transition-colors">About</a>
          <a href="#services" class="hover:text-gray-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-gray-900 transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-gray-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a :href="telHref" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-full bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call Now
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 text-gray-600 hover:text-gray-900 focus-visible:ring-2 focus-visible:ring-(--brand) rounded-lg"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Reviews</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Contact</a>
        <div class="pt-2">
          <a :href="telHref" class="w-full inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-full bg-(--brand) text-white shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-(--brand-soft)/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-gray-200 text-xs font-semibold text-gray-700 shadow-xs">
              <UIcon name="i-lucide-star" class="w-3.5 h-3.5 text-amber-500 fill-amber-500" aria-hidden="true" />
              <span>{{ business.review_rating }} out of 5 · {{ business.review_count }} client reviews</span>
            </div>

            <h1 class="text-4xl sm:text-6xl font-serif font-bold text-gray-900 tracking-tight text-balance">
              {{ business.title }}
            </h1>

            <p class="text-lg sm:text-xl text-gray-600 font-normal text-pretty max-w-2xl mx-auto">
              Professional event planning and artistic detailing for your most special moments, backed by flawless coordination and glowing client feedback.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
              <a :href="telHref" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-full bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-sm">
                <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" aria-hidden="true" />
                Contact for Booking
              </a>
              <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-full bg-white text-gray-700 border border-gray-300 hover:bg-gray-50 transition-colors shadow-xs">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-gray-500" aria-hidden="true" />
                Get Directions
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-gray-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-xs font-medium text-gray-500 uppercase tracking-wider">Primary Service</p>
              <p class="text-base font-semibold text-gray-900">{{ business.category }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-medium text-gray-500 uppercase tracking-wider">Rating</p>
              <p class="text-base font-semibold text-gray-900 flex items-center justify-center gap-1">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" aria-hidden="true" />
                {{ business.review_rating }}.0 / 5.0
              </p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-medium text-gray-500 uppercase tracking-wider">Client Reviews</p>
              <p class="text-base font-semibold text-gray-900">{{ business.review_count }} verified reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-medium text-gray-500 uppercase tracking-wider">Direct Line</p>
              <p class="text-base font-semibold text-gray-900">
                <a :href="telHref" class="text-(--brand) hover:underline">{{ business.phone }}</a>
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-6">
            <h2 class="text-3xl font-serif font-bold text-gray-900 tracking-tight">About Our Planning Services</h2>
            <p class="text-lg text-gray-600 leading-relaxed">
              Khushi planners specializes in comprehensive event planning and artistic arrangements. Clients consistently highlight meticulous attention to detail, gorgeous custom work such as ring trays and gajras, and flawless communication from start to finish.
            </p>
            <div class="flex flex-wrap justify-center gap-3 pt-2">
              <UBadge v-for="cat in business.categories" :key="cat" color="neutral" variant="subtle" class="px-3 py-1 text-sm">
                {{ cat }}
              </UBadge>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-12">
            <h2 class="text-3xl font-serif font-bold text-gray-900 tracking-tight">Expertise & Offerings</h2>
            <p class="text-base text-gray-600">Tailored arrangements crafted with precision and artistic flair.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-2xl border border-gray-200 shadow-xs space-y-4">
              <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-star" class="w-5 h-5" />
              </div>
              <h3 class="text-xl font-semibold text-gray-900">Custom Event Planning</h3>
              <p class="text-gray-600 text-sm leading-relaxed">
                Flawless coordination, exceptional communication, and well-managed arrangements ensuring every detail of your special occasion is fully accounted for.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-gray-200 shadow-xs space-y-4">
              <div class="w-10 h-10 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-star" class="w-5 h-5" />
              </div>
              <h3 class="text-xl font-semibold text-gray-900">Artistic Decor & Details</h3>
              <p class="text-gray-600 text-sm leading-relaxed">
                Beautiful custom art pieces including ring trays, traditional gajras, and bespoke decorative elements finished to absolute perfection.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl font-serif font-bold text-gray-900 tracking-tight">Why Clients Recommend Us</h2>
            <p class="text-base text-gray-600">Directly from our verified 5-star Google reviews.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-xl bg-gray-50 border border-gray-100 space-y-4">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-sm text-gray-700 italic">"The detailing and finish were amazing. Thank you for such lovely work!"</p>
              <p class="text-xs font-semibold text-gray-900">— Amber Raza</p>
            </div>

            <div class="p-6 rounded-xl bg-gray-50 border border-gray-100 space-y-4">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-sm text-gray-700 italic">"Great coordination, excellent communication and flawless arrangements. Worth every penny!"</p>
              <p class="text-xs font-semibold text-gray-900">— Sumeet Hameed</p>
            </div>

            <div class="p-6 rounded-xl bg-gray-50 border border-gray-100 space-y-4">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
              </div>
              <p class="text-sm text-gray-700 italic">"Adorable art so beautiful"</p>
              <p class="text-xs font-semibold text-gray-900">— Farwa Hassan</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl font-serif font-bold text-gray-900 tracking-tight">Client Feedback</h2>
            <p class="text-base text-gray-600">All 7 reviews on Google are rated 5 out of 5 stars.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(review, index) in validReviews" :key="index" class="bg-white p-6 rounded-2xl border border-gray-200 shadow-xs flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <p class="text-sm font-semibold text-gray-900">{{ review.Name }}</p>
                      <p class="text-xs text-gray-500">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-500" />
                  </div>
                </div>
                <p class="text-sm text-gray-700 whitespace-pre-line leading-relaxed">{{ review.Description }}</p>
              </div>
            </div>
          </div>

          <div class="mt-12 text-center">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center text-sm font-medium text-(--brand) hover:underline">
              Read all reviews on Google
              <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" aria-hidden="true" />
            </a>
          </div>
        </div>
      </section>

      <!-- Visit Us / Contact Section -->
      <section id="contact" class="py-20 bg-white border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl font-serif font-bold text-gray-900 tracking-tight">Get in Touch</h2>
            <p class="text-base text-gray-600">Reach out directly to discuss your upcoming event planning needs.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center max-w-4xl mx-auto">
            <div class="space-y-6">
              <div class="flex items-start gap-4">
                <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand)">
                  <UIcon name="i-lucide-phone" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-gray-900">Phone</h3>
                  <p class="text-sm text-gray-600 mt-1">
                    <a :href="telHref" class="text-(--brand) hover:underline font-medium">{{ business.phone }}</a>
                  </p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="p-3 rounded-lg bg-(--brand-soft) text-(--brand)">
                  <UIcon name="i-lucide-globe" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-gray-900">Google Maps Listing</h3>
                  <p class="text-sm text-gray-600 mt-1">
                    <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-(--brand) hover:underline font-medium">View official profile & location</a>
                  </p>
                </div>
              </div>

              <div class="pt-4">
                <a :href="telHref" class="inline-flex items-center justify-center w-full px-6 py-3 text-base font-medium rounded-full bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-sm">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" aria-hidden="true" />
                  Call {{ business.phone }}
                </a>
              </div>
            </div>

            <div class="rounded-2xl overflow-hidden border border-gray-200 shadow-sm h-80">
              <iframe
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                class="w-full h-full border-0"
                loading="lazy"
                title="Map showing Khushi planners"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row items-center justify-between gap-6 border-b border-gray-800 pb-8">
          <div>
            <p class="text-xl font-serif font-bold text-white tracking-tight">{{ business.title }}</p>
            <p class="text-sm text-gray-400 mt-1">Professional Event Planner</p>
          </div>
          <div class="flex items-center gap-6 text-sm text-gray-400">
            <a href="#about" class="hover:text-white transition-colors">About</a>
            <a href="#services" class="hover:text-white transition-colors">Services</a>
            <a href="#reviews" class="hover:text-white transition-colors">Reviews</a>
            <a href="#contact" class="hover:text-white transition-colors">Contact</a>
          </div>
        </div>
        <div class="flex flex-col sm:flex-row items-center justify-between gap-4 pt-8 text-xs text-gray-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:underline text-gray-400">View on Google Maps</a>
          </p>
        </div>
      </div>
    </footer>
  </div>
</template>
