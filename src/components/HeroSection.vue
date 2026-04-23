<template>
  <section class="w-full bg-[#f8e8ee]">
    <div
      class="flex w-full items-center justify-center overflow-hidden
             min-h-[220px] sm:min-h-[300px] md:min-h-[420px] lg:min-h-[520px] xl:min-h-[620px]"
    >
      <img
        :src="heroSlide"
        alt="Hero Slide"
        class="block h-auto w-full max-w-full object-contain object-center"
      />
    </div>
  </section>
</template>

<script setup>
    import heroSlide from '../assets/images/hero-bg.jpg'
</script>