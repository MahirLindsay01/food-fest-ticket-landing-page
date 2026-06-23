<template>
  <article class="ticket-card" :class="{ featured: ticket.featured, favourite: ticket.favourite }">
    <div v-if="ticket.featured" class="badge">Featured</div>

    <div class="ticket-top">
      <div>
        <p class="tier-label">{{ ticket.level }}</p>
        <h3>{{ ticket.name }}</h3>
      </div>

      <button class="heart-btn" @click="$emit('toggle-favourite', ticket.id)" :aria-label="`Favourite ${ticket.name}`">
        {{ ticket.favourite ? '♥' : '♡' }}
      </button>
    </div>

    <p class="price">R{{ ticket.price }}</p>
    <p class="description">{{ ticket.description }}</p>

    <ul class="benefits">
      <li v-for="benefit in ticket.benefits" :key="benefit">{{ benefit }}</li>
    </ul>

    <button class="cta-btn">
      {{ ticket.featured ? 'Choose Popular Tier' : 'View Ticket' }}
    </button>
  </article>
</template>

<script setup>
defineProps({
  ticket: {
    type: Object,
    required: true
  }
})

defineEmits(['toggle-favourite'])
</script>
