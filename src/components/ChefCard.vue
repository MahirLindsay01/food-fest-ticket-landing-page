<template>
  <article :class="['chef-card', { featured: chef.featured }]">
    <div class="chef-image-wrap">
      <img :src="chef.image" :alt="`${chef.name} portrait`" class="chef-image" />
      <span v-if="chef.featured" class="chef-badge">Featured</span>
    </div>

    <div class="chef-content">
      <p class="chef-role">{{ chef.role }}</p>
      <h3>{{ chef.name }}</h3>
      <p>{{ chef.description }}</p>
    </div>
  </article>
</template>

<script setup>
defineProps({
  chef: {
    type: Object,
    required: true
  }
})
</script>
