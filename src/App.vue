<script setup>
import Header from './components/ui/Header.vue'
import Footer from './components/ui/Footer.vue'
</script>

<template>
  <div class="layout">
    <Header />

    <main>
      <router-view />
    </main>

    <Footer />
  </div>
</template>