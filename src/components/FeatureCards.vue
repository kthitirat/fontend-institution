<template>
  <section class="px-4 pb-10 lg:px-8 mt-10">
    <div class="grid grid-cols-1 gap-6 md:grid-cols-2 xl:grid-cols-4">
      <div
        v-for="(card, index) in cards"
        :key="index"
        class="card bg-base-100 shadow-md"
        >
        <div class="card-body">
          <h2 class="card-title">{{ card.title }}</h2>
          <p>{{ card.description }}</p>
          <div class="card-actions justify-end">
            <button class="btn btn-sm" :class="card.buttonClass">
              {{ card.buttonText }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
    defineProps({
    cards: {
        type: Array,
        required: true,
    },
})
</script>