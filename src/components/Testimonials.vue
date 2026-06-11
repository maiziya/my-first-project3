<template>
  <section class="py-24 bg-gradient-to-b from-gray-50 to-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-4xl sm:text-5xl md:text-6xl font-black text-dark mb-6 leading-tight">
          Helping customers
          <br />
          <span class="gradient-text">succeed</span>
        </h2>
        <p class="text-lg text-muted max-w-2xl mx-auto leading-relaxed">
          Please contact our sales for more thorough reference cases of leading brands in the Nordics.
        </p>
      </div>

      <div class="grid md:grid-cols-2 gap-8">
        <div v-for="(testimonial, index) in testimonials" :key="index"
          class="group bg-white rounded-3xl p-8 shadow-lg hover:shadow-2xl transition-all duration-500 hover:-translate-y-2"
        >
          <div class="flex items-center space-x-1 mb-6">
            <Star v-for="i in 5" :key="i" class="w-5 h-5 text-yellow-400 fill-yellow-400" />
          </div>
          
          <blockquote class="text-xl text-dark font-medium mb-8 leading-relaxed">
            "{{ testimonial.quote }}"
          </blockquote>
          
          <div class="flex items-center space-x-4">
            <div class="w-14 h-14 bg-gradient-to-br from-primary to-accent rounded-full flex items-center justify-center">
              <User class="w-7 h-7 text-white" />
            </div>
            <div>
              <p class="font-bold text-dark">{{ testimonial.name }}</p>
              <p class="text-sm text-muted">{{ testimonial.title }}</p>
              <p class="text-sm text-primary font-medium">{{ testimonial.company }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Star, User } from 'lucide-vue-next'

const testimonials = [
  {
    quote: 'Analyse² is the most functional, advanced and versatile solution for analyzing POS data and increasing market understanding in Finland.',
    name: 'Anna Vartiainen',
    title: 'Category Development & Trade Marketing Manager',
    company: 'Eckes-Granini Finland Oy Ab'
  },
  {
    quote: 'With Analyse², we took a major leap in more modern and efficient way of working. Our decision-making gained data-driven clarity, speed, and transparency.',
    name: 'Miika Salmi',
    title: 'Senior Key Account Manager',
    company: 'Fazer Finland Oy'
  }
]
</script>