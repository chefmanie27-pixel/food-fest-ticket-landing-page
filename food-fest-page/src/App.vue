<template>
  <div id="app">
    <header class="hero">
      <h1>Cape Town Food Fest Ticket Landing</h1>
      <p>Join us for a weekend of outstanding food, street vendors, and music! Explore our ticket tiers below.</p>
      <p class="counter">Total Favorited Tiers: {{ totalFavourites }}</p>
    </header>

    <main class="tickets-grid">
      <TicketCard 
        v-for="tier in ticketTiers" 
        :key="tier.id" 
        :ticket="tier"
        @toggle-favourite="handleFavouriteToggle"
      />
    </main>
  </div>
</template>

<script>
import { ref, computed } from 'vue';
import TicketCard from './components/TicketCard.vue';

export default {
  name: 'App',
  components: {
    TicketCard
  },
  setup() {
    
    const ticketTiers = ref([
      {
        id: 1,
        name: 'Bronze Tier',
        price: 50,
        description: 'General admission access to the festival grounds.',
        benefits: ['Access to all food stalls', 'Standard standing room at concert stages'],
        isFeatured: false,
        isFavourite: false
      },
      {
        id: 2,
        name: 'Silver Tier',
        price: 150,
        description: 'Enhanced access with added comfort perks.',
        benefits: ['Access to all food stalls', 'Shaded seating areas', '1 complimentary beverage token'],
        isFeatured: true, 
        isFavourite: false
      },
      {
        id: 3,
        name: 'Gold Tier',
        price: 500,
        description: 'The ultimate VIP weekend culinary experience.',
        benefits: ['VIP fast-track entry lines', 'Exclusive lounge access & private bars', '3 complimentary beverage tokens', 'Meet & greet with headline chefs and music artists.'],
        isFeatured: false,
        isFavourite: false
      }
    ]);

    const totalFavourites = computed(() => {
      return ticketTiers.value.filter(tier => tier.isFavourite).length;
    });

    const handleFavouriteToggle = (id) => {
      const tier = ticketTiers.value.find(t => t.id === id);
      if (tier) {
        tier.isFavourite = !tier.isFavourite;
      }
    };

    return {
      ticketTiers,
      totalFavourites,
      handleFavouriteToggle
    };
  }
}
</script>

<style>

  #app {
    font-family: Arial, sans-serif;
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
  }
  .hero {
    text-align: center;
    margin-bottom: 40px;
  }
  .tickets-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
  }
</style>