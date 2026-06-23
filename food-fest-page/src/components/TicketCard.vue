<template>
  <div :class="['ticket-card', { 'featured-style': ticket.isFeatured }]">
    <span v-if="ticket.isFeatured" class="badge">Most Popular</span>
    
    <h3>{{ ticket.name }}</h3>
    <p class="price">R{{ ticket.price }}</p>
    <p class="description">{{ ticket.description }}</p>
    
    <ul class="benefits">
      <li v-for="(benefit, index) in ticket.benefits" :key="index">
         {{ benefit }}
      </li>
    </ul>

    <div class="card-actions">
      <slot name="actions">
        <button 
          :class="['fav-btn', { 'is-fav': ticket.isFavourite }]" 
          @click="$emit('toggle-favourite', ticket.id)"
        >
          {{ ticket.isFavourite ? ' Favourited' : ' Favourite' }}
        </button>
      </slot>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TicketCard',
  props: {
    ticket: {
      type: Object,
      required: true
    }
  }
}
</script>

<style scoped>
  .ticket-card {
    border: 1px solid #ccc;
    padding: 20px;
    border-radius: 8px;
    position: relative;
    transition: transform 0.2s;
  }
  .ticket-card:hover {
    transform: translateY(-5px); /* Stretch goal: Animation */
  }
  .featured-style {
    border: 2px solid #ff6b6b;
    box-shadow: 0 4px 15px rgba(255, 107, 107, 0.2);
  }
  .badge {
    background: #ff6b6b;
    color: white;
    padding: 4px 8px;
    position: absolute;
    top: -12px;
    right: 15px;
    font-size: 12px;
    border-radius: 4px;
  }
  .fav-btn {
    cursor: pointer;
    background: transparent;
    border: 1px solid #ddd;
    padding: 8px 12px;
    border-radius: 4px;
  }
  .fav-btn.is-fav {
    background: #ffe3e3;
    border-color: #ffb3b3;
  }
</style>