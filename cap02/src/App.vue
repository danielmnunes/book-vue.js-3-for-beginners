<script setup lang="ts">
import VFBIconOpt from './VFBIconOpt.vue'
import VFBIconComp from './VFBIconComp.vue'
</script>

<template>
  <h1>VFBIcon - Options API vs Composition API</h1>

  <section>
    <h2>Options API</h2>
    <VFBIconOpt name="home" size="small" />
    <VFBIconOpt name="star" size="medium" />
    <VFBIconOpt name="user" size="large" />
  </section>

  <section>
    <h2>Composition API</h2>
    <VFBIconComp name="home" size="small" />
    <VFBIconComp name="star" size="medium" />
    <VFBIconComp name="user" size="large" />
  </section>
</template>

<style scoped></style>
