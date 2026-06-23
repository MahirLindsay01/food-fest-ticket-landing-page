<template>
  <main :class="['app', { light: isLightMode }]">
    <header class="hero">
      <nav class="nav">
        <div class="brand">Cape Town Food Fest</div>
        <div class="nav-actions">
          <span class="fav-counter">♥ {{ favouriteCount }} Favourite{{ favouriteCount === 1 ? '' : 's' }}</span>
          <button class="mode-btn" @click="isLightMode = !isLightMode">
            {{ isLightMode ? 'Dark Mode' : 'Light Mode' }}
          </button>
        </div>
      </nav>

      <section class="hero-content">
        <p class="eyebrow">Premium Outdoor Food Experience</p>
        <h1>Eat, celebrate, and discover Cape Town’s finest flavours.</h1>
        <p class="hero-text">
          Explore exclusive ticket tiers for a weekend of chef showcases, street food,
          live music, and unforgettable community experiences.
        </p>
        <div class="hero-buttons">
          <a href="#tickets" class="primary-link">Explore Tickets</a>
          <button class="secondary-link" @click="sortByPrice = !sortByPrice">
            {{ sortByPrice ? 'Original Order' : 'Sort by Price' }}
          </button>
        </div>
      </section>
    </header>

    <section id="tickets" class="tickets-section">
      <div class="section-heading">
        <p class="eyebrow">Ticket Tiers</p>
        <h2>Choose your Food Fest experience</h2>
        <p>Favourite the ticket that catches your eye and compare each tier’s value.</p>
      </div>

      <div class="ticket-grid">
        <TicketCard
          v-for="ticket in displayedTickets"
          :key="ticket.id"
          :ticket="ticket"
          @toggle-favourite="toggleFavourite"
        />
      </div>
    </section>

    <section class="chefs-section">
      <div class="section-heading">
        <p class="eyebrow">Featured Chefs</p>
        <h2>Meet the chefs behind the flavour</h2>
        <p>Two celebrity headliners and a hand-picked lineup of local and international chefs will bring premium food demos, tastings, and festival energy.</p>
      </div>

      <div class="chef-grid">
        <ChefCard
          v-for="chef in chefs"
          :key="chef.id"
          :chef="chef"
        />
      </div>
    </section>
  </main>
</template>

<script setup>
import { computed, ref } from 'vue'
import TicketCard from './components/TicketCard.vue'
import ChefCard from './components/ChefCard.vue'

import gordonRamsay from './assets/chefs/gordon-ramsay.svg'
import jamieOliver from './assets/chefs/jamie-oliver.svg'
import thaboMolefe from './assets/chefs/thabo-molefe.svg'
import nomsaDlamini from './assets/chefs/nomsa-dlamini.svg'
import lucaMoretti from './assets/chefs/luca-moretti.svg'
import aishaPatel from './assets/chefs/aisha-patel.svg'

const isLightMode = ref(false)
const sortByPrice = ref(false)

const tickets = ref([
  {
    id: 1,
    name: 'Bronze Pass',
    level: 'Entry Access',
    price: 250,
    description: 'Perfect for casual visitors who want to enjoy the main festival atmosphere.',
    featured: false,
    favourite: false,
    benefits: [
      'General festival entry',
      'Access to street food vendors',
      'Live music area access',
      'Digital event guide'
    ]
  },
  {
    id: 2,
    name: 'Silver Pass',
    level: 'Most Popular',
    price: 450,
    description: 'A balanced festival experience with extra tastings and priority access.',
    featured: true,
    favourite: false,
    benefits: [
      'Everything in Bronze package',
      '3 tasting vouchers included',
      'Priority entrance queue',
      'Chef demo seating access'
    ]
  },
  {
    id: 3,
    name: 'Gold Pass',
    level: 'VIP Experience',
    price: 750,
    description: 'The premium option for food lovers who want the best festival experience.',
    featured: false,
    favourite: false,
    benefits: [
      'Everything in Silver package',
      'VIP lounge access',
      'Meet-and-greet with chefs',
      'Complimentary welcome drink',
    ]
  }
])

const chefs = [
  {
    id: 1,
    name: 'Gordon Ramsay',
    role: 'Celebrity Headliner',
    description: 'A world-famous chef bringing high-energy cooking demos and premium festival moments.',
    image: gordonRamsay,
    featured: true
  },
  {
    id: 2,
    name: 'Jamie Oliver',
    role: 'Special Guest Chef',
    description: 'Known for approachable, flavour-packed food and live demonstrations that inspire home cooks.',
    image: jamieOliver,
    featured: true
  },
  {
    id: 3,
    name: 'Chef Thabo Molefe',
    role: 'South African Cuisine',
    description: 'A local chef celebrating traditional South African flavours with a modern festival twist.',
    image: thaboMolefe,
    featured: false
  },
  {
    id: 4,
    name: 'Chef Nomsa Dlamini',
    role: 'Pastry Specialist',
    description: 'A dessert-focused chef creating elegant pastries, cakes, and sweet tasting experiences.',
    image: nomsaDlamini,
    featured: false
  },
  {
    id: 5,
    name: 'Chef Luca Moretti',
    role: 'Italian Cuisine',
    description: 'A pasta and wood-fired food specialist bringing warm Italian comfort food to Cape Town.',
    image: lucaMoretti,
    featured: false
  },
  {
    id: 6,
    name: 'Chef Aisha Patel',
    role: 'Fusion Cuisine',
    description: 'A creative fusion chef blending African, Asian, and European flavours into bold dishes.',
    image: aishaPatel,
    featured: false
  }
]

const favouriteCount = computed(() => tickets.value.filter(ticket => ticket.favourite).length)

const displayedTickets = computed(() => {
  if (!sortByPrice.value) return tickets.value
  return [...tickets.value].sort((a, b) => a.price - b.price)
})

function toggleFavourite(id) {
  const selectedTicket = tickets.value.find(ticket => ticket.id === id)
  if (selectedTicket) {
    selectedTicket.favourite = !selectedTicket.favourite
  }
}
</script>
