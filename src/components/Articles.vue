<template>
  <section class="py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between mb-12">
        <h2 class="text-3xl sm:text-4xl font-black text-dark">Latest articles</h2>
        <a href="#" class="group flex items-center space-x-2 text-primary font-semibold hover:text-primary-dark transition-colors">
          <span>View all</span>
          <ArrowRight class="w-5 h-5 group-hover:translate-x-1 transition-transform" />
        </a>
      </div>

      <div class="grid md:grid-cols-3 gap-8">
        <article v-for="(article, index) in articles" :key="index"
          class="group bg-white rounded-3xl overflow-hidden shadow-lg hover:shadow-2xl transition-all duration-500 hover:-translate-y-2"
        >
          <div class="relative h-56 overflow-hidden">
            <img 
              :src="article.image" 
              :alt="article.title"
              class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-dark/60 to-transparent"></div>
            <span class="absolute bottom-4 left-4 px-3 py-1 bg-white/90 text-dark text-xs font-semibold rounded-full">
              {{ article.category }}
            </span>
          </div>
          
          <div class="p-6">
            <h3 class="text-xl font-bold text-dark mb-3 group-hover:text-primary transition-colors line-clamp-2">
              {{ article.title }}
            </h3>
            <p class="text-muted mb-4 line-clamp-3 leading-relaxed">
              {{ article.excerpt }}
            </p>
            <a href="#" class="inline-flex items-center space-x-2 text-primary font-semibold hover:text-primary-dark transition-colors">
              <span>Read more</span>
              <ArrowRight class="w-4 h-4 group-hover:translate-x-1 transition-transform" />
            </a>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ArrowRight } from 'lucide-vue-next'

const articles = [
  {
    title: 'Understanding growth through shopper segments',
    excerpt: 'Shopper segment analysis is an effective way to understand your brand market position at a more granular level. While total sales provide a high-level...',
    category: 'ARTICLE',
    image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=data%20visualization%20charts%20graphs%20business%20analytics%20blue%20theme&size=1024x1024'
  },
  {
    title: 'Kasvyn ymmärtäminen kanta-asiakassegmenttien kautta',
    excerpt: 'Shopper segmentti analyysi on tehokas tapa ymmärtää brändisi markkina-asemaa tarkemmin. Sillä voidaan...',
    category: 'ARTICLE',
    image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=business%20analytics%20dashboard%20with%20charts%20and%20graphs%20blue%20professional&size=1024x1024'
  },
  {
    title: 'Eckes-Granini Finland ja Ab veivät tiedolla johtamistaan uuteen tasolle Analyse²:n avulla',
    excerpt: 'Eckes-Granini Finland halusi siirtää päätöksentekoaan uuteen tasoon. Yhtiö etsi...',
    category: 'CUSTOMER CASE',
    image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=FMCG%20products%20beverages%20juices%20on%20store%20shelves%20professional%20photography&size=1024x1024'
  }
]
</script>