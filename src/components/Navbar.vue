<template>
  <nav class="fixed top-0 left-0 right-0 z-50 bg-white border-b border-gray-100">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center h-32">
        <!-- Logo -->
        <a href="#" class="text-2xl font-black text-dark tracking-tight mr-auto">analyse<sup class="text-base">2</sup></a>

        <!-- Desktop Navigation -->
        <div class="hidden md:flex items-center space-x-1">
          <!-- Solutions Dropdown -->
          <div class="relative group">
            <button class="flex items-center space-x-1.5 px-4 py-2 rounded-full text-dark font-medium hover:bg-gray-100 transition-colors">
              <span>Solutions</span>
              <ChevronDown class="w-4 h-4 transition-transform duration-200 group-hover:rotate-180" />
            </button>

            <!-- Dropdown Panel -->
            <div class="absolute top-full left-1/2 -translate-x-1/2 pt-2 opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-200">
              <div class="bg-gray-50 rounded-2xl shadow-xl border border-gray-200 p-8 w-[640px]">
                <div class="grid grid-cols-2 gap-8">
                  <!-- Left column -->
                  <div>
                    <a href="#" class="flex items-center space-x-2 mb-4 group/h">
                      <span class="text-base font-bold text-dark">Analyse² for FMCG Brands</span>
                      <ArrowRight class="w-4 h-4 text-primary transition-transform group-hover/h:translate-x-1" />
                    </a>
                    <div class="border-t border-gray-200 pt-4 space-y-3">
                      <a href="#" class="flex items-center space-x-3 py-1 hover:opacity-70 transition-opacity">
                        <div class="w-9 h-9 bg-white border border-gray-200 rounded-lg flex items-center justify-center flex-shrink-0">
                          <BarChart2 class="w-5 h-5 text-primary" />
                        </div>
                        <span class="text-sm font-semibold text-dark">Analyse² BI and AI</span>
                      </a>
                      <a href="#" class="flex items-center space-x-3 py-1 hover:opacity-70 transition-opacity">
                        <div class="w-9 h-9 bg-white border border-gray-200 rounded-lg flex items-center justify-center flex-shrink-0">
                          <Bot class="w-5 h-5 text-primary" />
                        </div>
                        <span class="text-sm font-semibold text-dark">Analyse² Trade Promotion</span>
                      </a>
                    </div>
                  </div>
                  <!-- Right column -->
                  <div>
                    <a href="#" class="flex items-center space-x-2 mb-4 group/h">
                      <span class="text-base font-bold text-dark">Analyse² for Retailers</span>
                      <ArrowRight class="w-4 h-4 text-primary transition-transform group-hover/h:translate-x-1" />
                    </a>
                    <div class="border-t border-gray-200 pt-4 space-y-3">
                      <a href="#" class="flex items-center space-x-3 py-1 hover:opacity-70 transition-opacity">
                        <div class="w-9 h-9 bg-white border border-gray-200 rounded-lg flex items-center justify-center flex-shrink-0">
                          <Share2 class="w-5 h-5 text-primary" />
                        </div>
                        <span class="text-sm font-semibold text-dark">Analyse² Category Analytics</span>
                      </a>
                      <a href="#" class="flex items-center space-x-3 py-1 hover:opacity-70 transition-opacity">
                        <div class="w-9 h-9 bg-white border border-gray-200 rounded-lg flex items-center justify-center flex-shrink-0">
                          <LayoutList class="w-5 h-5 text-primary" />
                        </div>
                        <span class="text-sm font-semibold text-dark">Analyse² Assortment Planning</span>
                      </a>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <a href="#" class="px-4 py-2 rounded-full text-dark font-medium hover:bg-gray-100 transition-colors">Resources</a>
          <a href="#" class="px-4 py-2 rounded-full text-dark font-medium hover:bg-gray-100 transition-colors">Company</a>
          <a href="#" class="px-4 py-2 rounded-full text-dark font-medium hover:bg-gray-100 transition-colors">Jobs</a>
        </div>

        <!-- CTA Button -->
        <div class="hidden md:flex items-center ml-4">
          <button class="px-6 py-2.5 bg-white text-dark font-semibold rounded-xl border-2 border-dark hover:bg-gray-50 transition-colors">
            Contact us
          </button>
        </div>

        <!-- Mobile Menu Button -->
        <button
          class="md:hidden text-dark p-2"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <Menu v-if="!mobileMenuOpen" class="w-6 h-6" />
          <X v-else class="w-6 h-6" />
        </button>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div v-if="mobileMenuOpen" class="md:hidden bg-white border-t border-gray-100">
      <div class="px-4 py-6 space-y-1">
        <div>
          <button
            class="w-full flex items-center justify-between text-dark font-medium py-3 transition-colors"
            @click="mobileSolutionsOpen = !mobileSolutionsOpen"
          >
            <span>Solutions</span>
            <ChevronDown class="w-4 h-4 transition-transform duration-200" :class="mobileSolutionsOpen ? 'rotate-180' : ''" />
          </button>
          <div v-if="mobileSolutionsOpen" class="pl-4 pb-2 space-y-1">
            <p class="text-xs font-semibold text-muted uppercase tracking-wider pt-2 pb-1">FMCG Brands</p>
            <a href="#" class="block text-dark/70 hover:text-dark py-1.5 text-sm">Analyse² BI and AI</a>
            <a href="#" class="block text-dark/70 hover:text-dark py-1.5 text-sm">Analyse² Trade Promotion</a>
            <p class="text-xs font-semibold text-muted uppercase tracking-wider pt-3 pb-1">Retailers</p>
            <a href="#" class="block text-dark/70 hover:text-dark py-1.5 text-sm">Analyse² Category Analytics</a>
            <a href="#" class="block text-dark/70 hover:text-dark py-1.5 text-sm">Analyse² Assortment Planning</a>
          </div>
        </div>
        <a href="#" class="block text-dark font-medium py-3 transition-colors">Resources</a>
        <a href="#" class="block text-dark font-medium py-3 transition-colors">Company</a>
        <a href="#" class="block text-dark font-medium py-3 transition-colors">Jobs</a>
        <button class="w-full px-6 py-3 bg-white text-dark font-semibold rounded-xl border-2 border-dark mt-4">
          Contact us
        </button>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue'
import { ChevronDown, Menu, X, ArrowRight, BarChart2, Bot, Share2, LayoutList } from 'lucide-vue-next'

const mobileMenuOpen = ref(false)
const mobileSolutionsOpen = ref(false)
</script>
