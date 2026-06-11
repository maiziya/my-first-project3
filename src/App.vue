<template>
  <div class="min-h-screen bg-white">
    <Navbar />
    <main>
      <Hero />
      <TrustedBy />
      <Solutions />
      <AISection />
      <Capabilities />
      <WhyChoose />
      <Testimonials />
      <Articles />
      <ContactForm />
    </main>
    <Footer />
  </div>
</template>

<script setup>
import Navbar from '@/components/Navbar.vue'
import Hero from '@/components/Hero.vue'
import TrustedBy from '@/components/TrustedBy.vue'
import Solutions from '@/components/Solutions.vue'
import AISection from '@/components/AISection.vue'
import Capabilities from '@/components/Capabilities.vue'
import WhyChoose from '@/components/WhyChoose.vue'
import Testimonials from '@/components/Testimonials.vue'
import Articles from '@/components/Articles.vue'
import ContactForm from '@/components/ContactForm.vue'
import Footer from '@/components/Footer.vue'
</script>