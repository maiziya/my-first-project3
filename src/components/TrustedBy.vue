<template>
  <section class="py-20 bg-white overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mb-12">
      <p class="text-center text-xs font-bold text-muted uppercase tracking-widest">
        Trusted by leading FMCG brands and retailers
      </p>
    </div>

    <!-- Row 1: right to left -->
    <div class="relative mb-4">
      <div class="absolute left-0 top-0 bottom-0 w-24 bg-gradient-to-r from-white to-transparent z-10 pointer-events-none"></div>
      <div class="absolute right-0 top-0 bottom-0 w-24 bg-gradient-to-l from-white to-transparent z-10 pointer-events-none"></div>
      <div class="flex animate-marquee-ltr">
        <div
          v-for="(brand, index) in [...row1, ...row1]"
          :key="'r1-' + index"
          class="flex-shrink-0 flex items-center justify-center mx-2 bg-gray-50 border border-gray-100 rounded-2xl overflow-hidden"
          style="width: 180px; height: 100px;"
        >
          <img
            :src="brand.image"
            :alt="brand.name"
            class="w-full h-full object-contain grayscale opacity-60 p-4"
          />
        </div>
      </div>
    </div>

    <!-- Row 2: left to right -->
    <div class="relative">
      <div class="absolute left-0 top-0 bottom-0 w-24 bg-gradient-to-r from-white to-transparent z-10 pointer-events-none"></div>
      <div class="absolute right-0 top-0 bottom-0 w-24 bg-gradient-to-l from-white to-transparent z-10 pointer-events-none"></div>
      <div class="flex animate-marquee-rtl">
        <div
          v-for="(brand, index) in [...row2, ...row2]"
          :key="'r2-' + index"
          class="flex-shrink-0 flex items-center justify-center mx-2 bg-gray-50 border border-gray-100 rounded-2xl overflow-hidden"
          style="width: 180px; height: 100px;"
        >
          <img
            :src="brand.image"
            :alt="brand.name"
            class="w-full h-full object-contain grayscale opacity-60 p-4"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const row1 = [
  { name: 'MARS',      image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=MARS%20chocolate%20brand%20wordmark%20logo%20bold%20black%20text%20on%20white%20background&size=1024x1024' },
  { name: 'Lejos',     image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=Lejos%20brand%20logo%20black%20text%20serif%20font%20on%20white%20background&size=1024x1024' },
  { name: "Kellogg's", image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=Kelloggs%20brand%20wordmark%20logo%20cursive%20script%20on%20white%20background&size=1024x1024' },
  { name: 'Kavli',     image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=Kavli%20brand%20logo%20circular%20emblem%20black%20on%20white%20background&size=1024x1024' },
  { name: 'TOKMANNI',  image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=TOKMANNI%20retail%20brand%20wordmark%20logo%20bold%20uppercase%20on%20white%20background&size=1024x1024' },
  { name: 'PRESCOTT',  image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=PRESCOTT%20brand%20wordmark%20logo%20clean%20sans-serif%20uppercase%20on%20white%20background&size=1024x1024' },
  { name: 'COOP',      image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=COOP%20retail%20brand%20wordmark%20logo%20bold%20on%20white%20background&size=1024x1024' },
]

const row2 = [
  { name: 'Findus',        image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=Findus%20food%20brand%20logo%20with%20fish%20icon%20black%20on%20white%20background&size=1024x1024' },
  { name: 'JUUSTOPORTTI',  image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=JUUSTOPORTTI%20dairy%20brand%20logo%20black%20text%20on%20white%20background&size=1024x1024' },
  { name: 'HALEON',        image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=HALEON%20healthcare%20brand%20wordmark%20logo%20bold%20uppercase%20on%20white%20background&size=1024x1024' },
  { name: 'bolsius',       image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=bolsius%20candle%20brand%20wordmark%20logo%20lowercase%20elegant%20on%20white%20background&size=1024x1024' },
  { name: 'DAVA Foods',    image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=DAVA%20Foods%20brand%20logo%20with%20leaf%20icon%20black%20on%20white%20background&size=1024x1024' },
  { name: 'Eckes-Granini', image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=ECKES%20granini%20juice%20brand%20logo%20two%20line%20text%20on%20white%20background&size=1024x1024' },
  { name: 'Fazer',         image: 'https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=Fazer%20Nordic%20food%20brand%20circular%20logo%20emblem%20black%20on%20white%20background&size=1024x1024' },
]
</script>

<style scoped>
@keyframes marquee-ltr {
  0%   { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

@keyframes marquee-rtl {
  0%   { transform: translateX(-50%); }
  100% { transform: translateX(0); }
}

.animate-marquee-ltr {
  animation: marquee-ltr 25s linear infinite;
}

.animate-marquee-rtl {
  animation: marquee-rtl 25s linear infinite;
}

.animate-marquee-ltr:hover,
.animate-marquee-rtl:hover {
  animation-play-state: paused;
}
</style>
