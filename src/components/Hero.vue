<template>
  <div class="hero">
    <div class="container flex justify-space-between">
      <div class="hero-logo">
        <img :src="Logo" alt="logo-workit" />
      </div>
      <button>Apply for access</button>
    </div>
  </div>
</template>
<script setup>
import Logo from '@/assets/images/logo-light.svg'
</script>
<style lang="css" scoped>
.hero {
  background-color: var(--cl-purple-900);
  padding-top: var(--spacing-700);
  img {
    width: 96px;
    height: 25px;
  }
  button {
    border: none;
    background-color: transparent;
    color: var(--cl-white);
  }
}
</style>
