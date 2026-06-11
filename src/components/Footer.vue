<template>
  <footer class="bg-white py-16 border-t border-gray-100">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
        <!-- Brand -->
        <div>
          <div class="flex items-center space-x-2 mb-6">
            <div class="w-10 h-10 bg-gradient-to-br from-primary to-accent rounded-xl flex items-center justify-center">
              <BarChart3 class="w-6 h-6 text-white" />
            </div>
            <span class="text-2xl font-bold text-dark">analyse²</span>
          </div>
          <p class="text-muted leading-relaxed mb-6">
            We create actionable ways for FMCG companies to stand out.
          </p>
          <div class="flex space-x-4">
            <a href="#" class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center hover:bg-primary hover:text-white transition-all duration-300">
              <Facebook class="w-5 h-5" />
            </a>
            <a href="#" class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center hover:bg-primary hover:text-white transition-all duration-300">
              <Twitter class="w-5 h-5" />
            </a>
            <a href="#" class="w-10 h-10 bg-gray-100 rounded-full flex items-center justify-center hover:bg-primary hover:text-white transition-all duration-300">
              <Linkedin class="w-5 h-5" />
            </a>
          </div>
        </div>

        <!-- Solutions -->
        <div>
          <h4 class="font-bold text-dark mb-6">Solutions</h4>
          <ul class="space-y-3">
            <li v-for="(link, index) in solutionsLinks" :key="index">
              <a href="#" class="text-muted hover:text-primary transition-colors">{{ link }}</a>
            </li>
          </ul>
        </div>

        <!-- Company -->
        <div>
          <h4 class="font-bold text-dark mb-6">Company</h4>
          <ul class="space-y-3">
            <li v-for="(link, index) in companyLinks" :key="index">
              <a href="#" class="text-muted hover:text-primary transition-colors">{{ link }}</a>
            </li>
          </ul>
        </div>

        <!-- Legal -->
        <div>
          <h4 class="font-bold text-dark mb-6">Legal</h4>
          <ul class="space-y-3">
            <li v-for="(link, index) in legalLinks" :key="index">
              <a href="#" class="text-muted hover:text-primary transition-colors">{{ link }}</a>
            </li>
          </ul>
        </div>
      </div>

      <div class="pt-8 border-t border-gray-100 flex flex-col md:flex-row items-center justify-between">
        <p class="text-sm text-muted mb-4 md:mb-0">
          © 2026 Analyse² Oy. All rights reserved.
        </p>
        <div class="flex items-center space-x-6">
          <a href="#" class="text-sm text-muted hover:text-primary transition-colors">Privacy Policy</a>
          <a href="#" class="text-sm text-muted hover:text-primary transition-colors">Terms of Service</a>
          <a href="#" class="text-sm text-muted hover:text-primary transition-colors">Cookie Settings</a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { BarChart3, Facebook, Twitter, Linkedin } from 'lucide-vue-next'

const solutionsLinks = [
  'Analyse² BI for FMCG Brands',
  'Analyse² BI for Retailers',
  'Analyse² Trade Promotion',
  'Analyse² Category Planning',
  'Analyse² AI'
]

const companyLinks = [
  'About us',
  'Resources',
  'Contact',
  'Jobs',
  'Whistleblower'
]

const legalLinks = [
  'Privacy Policy for software',
  'Privacy Policy for website',
  'Terms of Use',
  'Cookie Policy'
]
</script>