<template>
  <section class="py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-4xl sm:text-5xl md:text-6xl font-black text-dark mb-6 leading-tight">
          Why leading brands
          <br />
          <span class="gradient-text">choose Analyse²</span>
        </h2>
        <p class="text-lg text-muted max-w-2xl mx-auto leading-relaxed">
          We help our clients react to market changes and spot opportunities faster, 
          combining cutting-edge technology with deep domain expertise to deliver 
          unparalleled analytics solutions for the FMCG industry.
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
        <div v-for="(feature, index) in features" :key="index"
          class="group text-center"
        >
          <div class="w-20 h-20 bg-gradient-to-br from-primary/10 to-accent/10 rounded-3xl flex items-center justify-center mx-auto mb-6 group-hover:scale-110 group-hover:shadow-lg transition-all duration-300">
            <component :is="feature.icon" class="w-10 h-10 text-primary" />
          </div>
          <h3 class="text-xl font-bold text-dark mb-3">{{ feature.title }}</h3>
          <p class="text-muted leading-relaxed">{{ feature.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Sparkles, Database, Brain, Lightbulb } from 'lucide-vue-next'

const features = [
  {
    icon: Sparkles,
    title: 'Easy to use',
    description: 'Intuitive and flexible interface designed for simple users and simple tasks alike, capable of deep analysis. NPS 60.'
  },
  {
    icon: Database,
    title: 'Unified data',
    description: 'Seamlessly integrate data from multiple sources into one comprehensive platform for complete market visibility.'
  },
  {
    icon: Brain,
    title: 'AI-powered analytics',
    description: 'Leverage advanced generative AI and machine learning to uncover insights and create complete analyses automatically.'
  },
  {
    icon: Lightbulb,
    title: 'Actionable insights',
    description: 'Transform complex data into clear, actionable recommendations that drive business impact.'
  }
]
</script>