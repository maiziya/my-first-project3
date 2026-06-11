<template>
  <section class="py-24 bg-gradient-to-br from-dark via-secondary to-darker relative overflow-hidden">
    <!-- Background Pattern -->
    <div class="absolute inset-0 opacity-10">
      <div class="absolute inset-0" style="background-image: url('https://aidp.juejin.cn/agentic/api/v1/tool/text2image?prompt=abstract%20blue%20tech%20pattern%20data%20visualization&size=1920x1080'); background-size: cover; background-position: center;"></div>
    </div>
    
    <!-- Animated Particles -->
    <div class="absolute inset-0 overflow-hidden">
      <div v-for="(p, i) in particles" :key="i"
        class="absolute w-3 h-3 bg-primary/20 rounded-full animate-float"
        :style="{
          left: p.left,
          top: p.top,
          animationDelay: p.delay,
          animationDuration: p.duration
        }"
      ></div>
    </div>

    <div class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-12">
        <p class="text-sm font-semibold text-primary uppercase tracking-wider mb-4">
          REQUEST A DEMO
        </p>
        <h2 class="text-4xl sm:text-5xl md:text-6xl font-black text-white mb-6 leading-tight">
          See how our
          <br />
          <span class="gradient-text">solutions can improve</span>
          <br />
          your business
        </h2>
        <p class="text-lg text-white/60 max-w-2xl mx-auto leading-relaxed">
          Join leading FMCG companies across the Nordics already using Analyse² 
          to drive profitable growth and make data-driven decisions.
        </p>
      </div>

      <form @submit.prevent="handleSubmit" class="bg-white/10 backdrop-blur-xl rounded-3xl p-8 md:p-12 border border-white/20">
        <div class="grid md:grid-cols-2 gap-6 mb-6">
          <div>
            <label class="block text-white/80 text-sm font-medium mb-2">First name</label>
            <input 
              v-model="form.firstName"
              type="text" 
              class="w-full px-4 py-3 bg-white/10 border border-white/20 rounded-xl text-white placeholder-white/40 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent transition-all"
              placeholder="John"
            />
          </div>
          <div>
            <label class="block text-white/80 text-sm font-medium mb-2">Last name</label>
            <input 
              v-model="form.lastName"
              type="text" 
              class="w-full px-4 py-3 bg-white/10 border border-white/20 rounded-xl text-white placeholder-white/40 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent transition-all"
              placeholder="Doe"
            />
          </div>
        </div>
        
        <div class="grid md:grid-cols-2 gap-6 mb-6">
          <div>
            <label class="block text-white/80 text-sm font-medium mb-2">Email</label>
            <input 
              v-model="form.email"
              type="email" 
              class="w-full px-4 py-3 bg-white/10 border border-white/20 rounded-xl text-white placeholder-white/40 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent transition-all"
              placeholder="john@company.com"
            />
          </div>
          <div>
            <label class="block text-white/80 text-sm font-medium mb-2">Phone</label>
            <input 
              v-model="form.phone"
              type="tel" 
              class="w-full px-4 py-3 bg-white/10 border border-white/20 rounded-xl text-white placeholder-white/40 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent transition-all"
              placeholder="+358 40 123 4567"
            />
          </div>
        </div>

        <div class="mb-6">
          <label class="block text-white/80 text-sm font-medium mb-2">Company</label>
          <input 
            v-model="form.company"
            type="text" 
            class="w-full px-4 py-3 bg-white/10 border border-white/20 rounded-xl text-white placeholder-white/40 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent transition-all"
            placeholder="Your company name"
          />
        </div>

        <div class="mb-8">
          <label class="block text-white/80 text-sm font-medium mb-2">Message</label>
          <textarea 
            v-model="form.message"
            rows="4"
            class="w-full px-4 py-3 bg-white/10 border border-white/20 rounded-xl text-white placeholder-white/40 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent transition-all resize-none"
            placeholder="Tell us about your needs..."
          ></textarea>
        </div>

        <div class="flex items-start space-x-3 mb-8">
          <input 
            v-model="form.privacy"
            type="checkbox" 
            id="privacy"
            class="mt-1 w-5 h-5 rounded border-white/30 bg-white/10 text-primary focus:ring-primary"
          />
          <label for="privacy" class="text-sm text-white/60">
            Your privacy is important to us. By submitting this form, you agree to our 
            <a href="#" class="text-primary hover:underline">Privacy Policy</a>.
          </label>
        </div>

        <button 
          type="submit"
          :disabled="isSubmitting"
          class="w-full group px-8 py-4 bg-gradient-to-r from-primary to-accent text-white font-bold rounded-full hover:shadow-2xl transition-all duration-300 hover:scale-[1.02] flex items-center justify-center space-x-2 disabled:opacity-50 disabled:cursor-not-allowed"
        >
          <span v-if="!isSubmitting">Request a demo</span>
          <span v-else>Sending...</span>
          <ArrowRight v-if="!isSubmitting" class="w-5 h-5 group-hover:translate-x-1 transition-transform" />
          <Loader2 v-else class="w-5 h-5 animate-spin" />
        </button>

        <div v-if="submitSuccess" class="mt-6 p-4 bg-green-500/20 border border-green-500/30 rounded-xl text-green-300 text-center">
          Thank you! We'll get back to you soon.
        </div>
      </form>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'

const particles = Array.from({ length: 15 }, () => ({
  left: `${Math.random() * 100}%`,
  top: `${Math.random() * 100}%`,
  delay: `${(Math.random() * 5).toFixed(2)}s`,
  duration: `${(5 + Math.random() * 5).toFixed(2)}s`
}))
import { ArrowRight, Loader2 } from 'lucide-vue-next'

const form = reactive({
  firstName: '',
  lastName: '',
  email: '',
  phone: '',
  company: '',
  message: '',
  privacy: false
})

const isSubmitting = ref(false)
const submitSuccess = ref(false)

const handleSubmit = async () => {
  if (!form.privacy) {
    alert('Please accept the privacy policy')
    return
  }
  
  isSubmitting.value = true
  
  // Simulate API call
  await new Promise(resolve => setTimeout(resolve, 1500))
  
  isSubmitting.value = false
  submitSuccess.value = true
  
  // Reset form
  Object.keys(form).forEach(key => {
    form[key] = key === 'privacy' ? false : ''
  })
  
  setTimeout(() => {
    submitSuccess.value = false
  }, 5000)
}
</script>