<template>
  <section class="py-24 bg-gray-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-4xl sm:text-5xl md:text-6xl font-black text-dark mb-6 leading-tight">
          See what drives
          <br />
          <span class="gradient-text">revenue and act on it</span>
        </h2>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div v-for="(capability, index) in capabilities" :key="index"
          class="group bg-white rounded-2xl p-8 hover:shadow-xl transition-all duration-300 hover:-translate-y-1"
        >
          <div class="w-14 h-14 bg-gradient-to-br from-primary/10 to-accent/10 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
            <component :is="capability.icon" class="w-7 h-7 text-primary" />
          </div>
          <h3 class="text-xl font-bold text-dark mb-3">{{ capability.title }}</h3>
          <p class="text-muted leading-relaxed">{{ capability.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { 
  TrendingUp, Layers, ShoppingCart, 
  Package, Target, Users 
} from 'lucide-vue-next'

const capabilities = [
  {
    icon: TrendingUp,
    title: 'Market and competition',
    description: 'Understand market development, competitive situation and respond to opportunities and threats fast and effectively.'
  },
  {
    icon: Layers,
    title: 'Categories and brands',
    description: 'Get in-depth understanding of each category, identify emerging trends and evaluate the strengths and weaknesses of your brand portfolio.'
  },
  {
    icon: ShoppingCart,
    title: 'Sales and distribution',
    description: 'Analyze your sales performance, identify sales opportunities and develop fact-based arguments to effectively engage with retailers.'
  },
  {
    icon: Package,
    title: 'Assortments and pricing',
    description: 'Pinpoint gaps and opportunities in the existing assortments and identify underperforming items. See competitor price changes and correct your price position.'
  },
  {
    icon: Target,
    title: 'Strategy',
    description: 'Summarize key insights for executive overviews and strategy meetings and informed decisions. Prepare strategy materials and group reporting.'
  },
  {
    icon: Users,
    title: 'Shoppers',
    description: 'See sales in different shopper segments and understand shopper KPIs and basket metrics to see what drives your performance.'
  }
]
</script>