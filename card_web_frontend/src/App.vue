<script setup>
import NavigationBar from './components/NavigationBar.vue'
import HeroSection from './components/HeroSection.vue'
import IntroSection from './components/IntroSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import ProcessSection from './components/ProcessSection.vue'
import CorporateCardSection from './components/CorporateCardSection.vue'
import InfoCardsSection from './components/InfoCardsSection.vue'
import FAQSection from './components/FAQSection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<template>
  <div class="app">
    <NavigationBar />
    <HeroSection />
    <IntroSection />
    <FeaturesSection />
    <ProcessSection />
    <CorporateCardSection />
    <InfoCardsSection />
    <FAQSection />
    <FooterSection />
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.app {
  min-height: 100vh;
}

html {
  scroll-behavior: smooth;
}
</style>
