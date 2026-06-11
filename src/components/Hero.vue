<template>
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden bg-gradient-to-br from-dark via-secondary to-dark">
    <!-- Background Pattern -->
    <div class="absolute inset-0 opacity-20">
      <div class="absolute inset-0" style="background-image: url('https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=abstract%20blue%20geometric%20pattern%20with%20cubes%20and%20data%20visualization%20elements&size=1920x1080'); background-size: cover; background-position: center;"></div>
    </div>
    
    <!-- Gradient Overlay -->
    <div class="absolute inset-0 bg-gradient-to-b from-dark/50 via-dark/30 to-dark"></div>
    
    <!-- Animated Particles -->
    <div class="absolute inset-0 overflow-hidden">
      <div v-for="(p, i) in particles" :key="i"
        class="absolute w-2 h-2 bg-primary/30 rounded-full animate-float"
        :style="{
          left: p.left,
          top: p.top,
          animationDelay: p.delay,
          animationDuration: p.duration
        }"
      ></div>
    </div>

    <!-- Content -->
    <div class="relative z-10 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center pt-20">
      <h1 class="text-5xl sm:text-6xl md:text-7xl lg:text-8xl font-black text-white mb-8 leading-tight animate-fade-in">
        Drive growth
        <br />
        <span class="gradient-text">with insights</span>
      </h1>
      
      <p class="text-lg sm:text-xl text-white/70 max-w-2xl mx-auto mb-12 leading-relaxed animate-slide-up" style="animation-delay: 0.2s;">
        AI-powered analytics solutions for FMCG companies to understand market & competition, 
        drive sales, identify opportunities and grow categories & brands
      </p>
      
      <div class="animate-slide-up" style="animation-delay: 0.4s;">
        <button class="group px-8 py-4 bg-white text-dark font-bold rounded-full hover:bg-gray-100 transition-all duration-300 hover:shadow-2xl hover:scale-105 flex items-center space-x-2 mx-auto">
          <span>Request a demo</span>
          <ArrowRight class="w-5 h-5 group-hover:translate-x-1 transition-transform" />
        </button>
      </div>
    </div>

    <!-- Scroll Indicator -->
    <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 animate-bounce">
      <ChevronDown class="w-8 h-8 text-white/50" />
    </div>
  </section>
</template>

<script setup>
import { ArrowRight, ChevronDown } from 'lucide-vue-next'

const particles = Array.from({ length: 20 }, () => ({
  left: `${Math.random() * 100}%`,
  top: `${Math.random() * 100}%`,
  delay: `${(Math.random() * 5).toFixed(2)}s`,
  duration: `${(5 + Math.random() * 5).toFixed(2)}s`
}))
</script>