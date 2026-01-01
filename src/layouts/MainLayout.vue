<template>
  <q-layout view="hHh lpR fFf" class="landing-layout">
    <q-header :class="headerClass" height-hint="98">
      <q-toolbar class="q-py-sm q-px-md">
        <q-btn flat no-caps no-wrap class="q-mr-sm" to="/">
          <q-icon name="school" color="primary" size="28px" />
          <q-toolbar-title shrink class="text-weight-bold text-dark q-ml-sm">
            TutorMate
          </q-toolbar-title>
        </q-btn>

        <q-space />

        <div class="gt-sm">
          <q-btn flat color="dark" label="Home" to="/" />
          <q-btn flat color="dark" label="Features" href="#features" />
          <q-btn flat color="dark" label="About" href="#about" />
          <q-btn flat color="dark" label="Contact" href="#contact" />
        </div>

        <div class="q-ml-md">
          <q-btn outline color="primary" label="Login" class="q-mr-sm" />
          <q-btn unelevated color="primary" label="Get Started" />
        </div>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <router-view />
    </q-page-container>

    <q-footer class="bg-secondary text-white q-py-md">
      <div class="container text-center">
        <div class="q-mb-sm">
          &copy; {{ new Date().getFullYear() }} TutorMate. All rights reserved.
        </div>
      </div>
    </q-footer>
  </q-layout>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const headerClass = ref('bg-transparent text-dark')

// Optional: Add scroll effect to header
const handleScroll = () => {
  if (window.scrollY > 50) {
    headerClass.value = 'bg-white text-dark shadow-2 transition-bg'
  } else {
    headerClass.value = 'bg-transparent text-dark transition-bg'
  }
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style lang="scss">
.landing-layout {
  background-color: #F8FAFC; // Light bg
}
.transition-bg {
  transition: all 0.3s ease;
}
</style>
