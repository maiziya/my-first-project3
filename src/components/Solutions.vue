<template>
  <section id="solutions" class="py-24 bg-gradient-to-b from-dark to-darker">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16">
        <p class="text-sm font-semibold text-primary uppercase tracking-wider mb-4">
          ANALYSE² FOR FMCG BRANDS
        </p>
        <h2 class="text-4xl sm:text-5xl md:text-6xl font-black text-white mb-6 leading-tight">
          Spot growth
          <br />
          <span class="gradient-text">opportunities before</span>
          <br />
          your competitors do
        </h2>
        <p class="text-lg text-white/60 max-w-2xl mx-auto leading-relaxed">
          Analyse² for FMCG Brands provides what you need to understand your market, 
          drive your sales, succeed with your retailer partners, and grow your brands and categories.
        </p>
      </div>

      <div class="grid md:grid-cols-3 gap-8 mb-16">
        <div v-for="(solution, index) in solutions" :key="index"
          class="group bg-white rounded-3xl p-8 hover:shadow-2xl transition-all duration-500 hover:-translate-y-2"
        >
          <div class="w-14 h-14 bg-gradient-to-br from-primary/10 to-accent/10 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
            <component :is="solution.icon" class="w-7 h-7 text-primary" />
          </div>
          <h3 class="text-2xl font-bold text-dark mb-4">{{ solution.title }}</h3>
          <p class="text-muted mb-6 leading-relaxed">{{ solution.description }}</p>
          <ul class="space-y-3">
            <li v-for="(feature, fIndex) in solution.features" :key="fIndex" class="flex items-start space-x-3">
              <CheckCircle class="w-5 h-5 text-primary flex-shrink-0 mt-0.5" />
              <span class="text-gray-600">{{ feature }}</span>
            </li>
          </ul>
        </div>
      </div>

      <div class="text-center">
        <button class="group px-8 py-4 bg-primary text-white font-bold rounded-full hover:bg-primary-dark transition-all duration-300 hover:shadow-xl hover:scale-105 flex items-center space-x-2 mx-auto">
          <span>Learn more</span>
          <ArrowRight class="w-5 h-5 group-hover:translate-x-1 transition-transform" />
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { BarChart3, Brain, TrendingUp, CheckCircle, ArrowRight } from 'lucide-vue-next'

const solutions = [
  {
    icon: BarChart3,
    title: 'Analyse² BI',
    description: 'Outpace your competition with a unified view of the market, your business, opportunities and threats.',
    features: [
      'Market and competitor insights',
      'Sales analysis',
      'Assortment and pricing analysis',
      'Shopper insights'
    ]
  },
  {
    icon: Brain,
    title: 'Analyse² AI',
    description: 'Automate tedious, recurring analyses and use actionable recommendations to improve your business.',
    features: [
      'Agents that analyze 24/7',
      'Complete analyses w. conclusions',
      'Visualizations and presentations',
      'Recommended actions',
      'Works in conjunction with A² BI'
    ]
  },
  {
    icon: TrendingUp,
    title: 'Analyse² Trade Promotion',
    description: 'Maximize your campaign ROI by planning and analyzing promotions effectively.',
    features: [
      'Plan and optimize campaigns',
      'Identify tactics that work',
      'Measure promotion impact and lift',
      'Use AI-based forecasting models'
    ]
  }
]
</script>