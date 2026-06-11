<template>
  <section class="py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16">
        <p class="text-sm font-semibold text-primary uppercase tracking-wider mb-4">
          INTRODUCING AUTOMATED ANALYSIS FOR FMCG BRANDS
        </p>
        <h2 class="text-4xl sm:text-5xl md:text-6xl font-black text-dark mb-6 leading-tight">
          Analyse² AI
          <br />
          <span class="gradient-text">— from data to a</span>
          <br />
          growth plan in hours
        </h2>
        <p class="text-lg text-muted max-w-2xl mx-auto leading-relaxed">
          Turn half a billion rows of data into a growth plan in hours, not weeks. 
          Analyse² AI automates even complex analysis workflows, with AI agents running 24/7 
          to deliver complete analyses, conclusions, and recommended actions.
        </p>
      </div>

      <div class="grid lg:grid-cols-2 gap-12 items-center mb-20">
        <!-- Features List -->
        <div class="bg-gray-50 rounded-3xl p-8">
          <div class="flex items-center space-x-3 mb-6">
            <div class="w-12 h-12 bg-gradient-to-br from-primary to-accent rounded-2xl flex items-center justify-center">
              <Bot class="w-6 h-6 text-white" />
            </div>
            <h3 class="text-xl font-bold text-dark">A² AI's agents help you to</h3>
          </div>
          <ul class="space-y-4">
            <li v-for="(item, index) in aiFeatures" :key="index" class="flex items-start space-x-3 group">
              <CheckCircle class="w-5 h-5 text-primary flex-shrink-0 mt-0.5 group-hover:scale-110 transition-transform" />
              <span class="text-gray-600 group-hover:text-dark transition-colors">{{ item }}</span>
            </li>
          </ul>
        </div>

        <!-- Dashboard Preview -->
        <div class="relative">
          <div class="bg-gradient-to-br from-dark to-secondary rounded-3xl p-1 shadow-2xl">
            <div class="bg-white rounded-2xl p-6">
              <div class="flex items-center space-x-2 mb-6">
                <div class="w-8 h-8 bg-primary rounded-lg flex items-center justify-center">
                  <span class="text-white font-bold text-sm">A²</span>
                </div>
                <h4 class="font-bold text-dark">A² AI Assortment Insights</h4>
              </div>
              
              <div class="grid grid-cols-2 gap-4 mb-4">
                <div class="bg-blue-50 rounded-xl p-4">
                  <p class="text-xs text-muted mb-1">Candy Sweden sales</p>
                  <p class="text-2xl font-bold text-primary">42.6M</p>
                  <p class="text-xs text-green-500">↑ 16.7% Strongest growth in market</p>
                </div>
                <div class="bg-blue-50 rounded-xl p-4">
                  <p class="text-xs text-muted mb-1">Value share</p>
                  <p class="text-2xl font-bold text-primary">14.35%</p>
                  <p class="text-xs text-green-500">↑ 0.52pp Gaining on both dimensions</p>
                </div>
                <div class="bg-blue-50 rounded-xl p-4">
                  <p class="text-xs text-muted mb-1">Volume share</p>
                  <p class="text-2xl font-bold text-primary">15.72%</p>
                  <p class="text-xs text-green-500">↑ 2.23pp Largest volume shift in market</p>
                </div>
                <div class="bg-blue-50 rounded-xl p-4">
                  <p class="text-xs text-muted mb-1">NPI Revenue</p>
                  <p class="text-2xl font-bold text-primary">10.4M</p>
                  <p class="text-xs text-muted">24% of total sales from NPIs</p>
                </div>
              </div>

              <div class="grid grid-cols-2 gap-4 mb-4">
                <div class="bg-gray-50 rounded-xl p-4">
                  <p class="text-xs text-muted mb-2">Assortment SKU Count</p>
                  <div class="h-16 flex items-end space-x-1">
                    <div v-for="i in 5" :key="i" class="flex-1 bg-primary/30 rounded-t" :style="{ height: `${40 + i * 12}%` }"></div>
                  </div>
                </div>
                <div class="bg-gray-50 rounded-xl p-4">
                  <p class="text-xs text-muted mb-2">NPI Revenue Contribution</p>
                  <div class="h-16 flex items-end space-x-1">
                    <div v-for="i in 5" :key="i" class="flex-1 bg-primary rounded-t" :style="{ height: `${20 + i * 15}%` }"></div>
                  </div>
                </div>
              </div>

              <div class="bg-gray-50 rounded-xl p-4">
                <p class="text-xs font-semibold text-dark mb-2">Recommendations for Candy Sweden</p>
                <div class="space-y-2">
                  <div class="flex items-center space-x-2">
                    <CheckCircle class="w-4 h-4 text-green-500" />
                    <span class="text-sm text-gray-600">Evaluate snack candy bags</span>
                  </div>
                  <div class="flex items-center space-x-2">
                    <CheckCircle class="w-4 h-4 text-green-500" />
                    <span class="text-sm text-gray-600">Rationalize pastilles</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Floating Elements -->
          <div class="absolute -left-4 top-1/4 w-16 h-16 bg-primary/10 rounded-2xl flex items-center justify-center animate-float">
            <BarChart3 class="w-8 h-8 text-primary" />
          </div>
          <div class="absolute -right-4 bottom-1/4 w-12 h-12 bg-accent/10 rounded-xl flex items-center justify-center animate-float" style="animation-delay: 1s;">
            <TrendingUp class="w-6 h-6 text-accent" />
          </div>
        </div>
      </div>

      <!-- Timeline -->
      <div class="grid md:grid-cols-3 gap-8">
        <div v-for="(milestone, index) in timeline" :key="index"
          class="text-center group"
        >
          <div class="w-16 h-16 bg-gradient-to-br from-primary/10 to-accent/10 rounded-2xl flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition-transform">
            <component :is="milestone.icon" class="w-8 h-8 text-primary" />
          </div>
          <h4 class="text-lg font-bold text-dark mb-2">{{ milestone.quarter }}</h4>
          <p class="text-muted text-sm leading-relaxed">{{ milestone.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Bot, CheckCircle, BarChart3, TrendingUp, Sparkles, Rocket, Globe } from 'lucide-vue-next'

const aiFeatures = [
  'Understand market and competitive landscape',
  'Respond to shifts in the market share changes',
  'Uncover drivers of sales, demand and competition',
  'Identify sales opportunities and assortment improvements',
  'Flag underperforming products',
  'Build fact-based arguments for retailers',
  'Produce full analyses and slide decks overnight'
]

const timeline = [
  {
    icon: Sparkles,
    quarter: 'Q2/2026',
    description: 'Free analyses and co-development for early access customers. If you are an A² BI customer or a trial customer, that could be you.'
  },
  {
    icon: Rocket,
    quarter: 'Q3/2026',
    description: 'Production deployments to early access customers start. Get the AI edge among the first.'
  },
  {
    icon: Globe,
    quarter: 'Q4/2026',
    description: 'General availability and support for additional data sources and use cases. A² expands from Finland to the entire Nordics.'
  }
]
</script>