<template>
  <div class="min-h-screen bg-gray-50 flex flex-col md:flex-row">
    <div class="w-full md:w-2/3 p-4 md:p-6 flex flex-col h-screen overflow-hidden">
      <header class="flex justify-between items-center mb-6">
        <div>
          <h1 class="text-2xl font-bold text-gray-800">Warteg.co POS</h1>
          <p class="text-sm text-gray-500">Morning Shift - Main Cashier</p>
        </div>
        <button @click="$emit('logout')" class="text-red-500 text-sm font-semibold hover:underline">Keluar</button>
      </header>

      <div class="flex space-x-2 overflow-x-auto pb-2 mb-4 scrollbar-hide">
        <button v-for="cat in categories" :key="cat" 
          @click="activeCategory = cat"
          :class="['px-4 py-2 rounded-full whitespace-nowrap text-sm font-semibold transition-colors', 
            activeCategory === cat ? 'bg-green-800 text-white' : 'bg-white text-gray-600 border border-gray-200']">
          {{ cat }}
        </button>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-3 gap-4 overflow-y-auto pb-20 md:pb-0 pr-2">
        <div v-for="item in filteredMenu" :key="item.id" @click="addToCart(item)" 
             class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden cursor-pointer hover:shadow-md transition-shadow">
          <div class="h-32 bg-gray-200 overflow-hidden">
            <img :src="item.image" alt="Food" class="w-full h-full object-cover" />
          </div>
          <div class="p-3">
            <h3 class="font-bold text-gray-800 text-sm mb-1 line-clamp-1">{{ item.name }}</h3>
            <p class="text-green-700 font-semibold text-sm">Rp {{ item.price.toLocaleString('id-ID') }}</p>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full md:w-1/3 bg-white border-l border-gray-200 shadow-xl md:shadow-none fixed md:relative bottom-0 md:bottom-auto h-[60vh] md:h-screen flex flex-col rounded-t-3xl md:rounded-none z-50 transform transition-transform" 
         :class="{'translate-y-full md:translate-y-0': !isCartOpen && isMobile}">
      
      <div class="md:hidden flex justify-center p-2 bg-gray-100 rounded-t-3xl cursor-pointer" @click="isCartOpen = !isCartOpen">
        <div class="w-12 h-1.5 bg-gray-300 rounded-full"></div>
      </div>

      <div class="p-6 flex-1 flex flex-col h-full">
        <h2 class="text-xl font-bold mb-4">New Order</h2>
        
        <div class="flex-1 overflow-y-auto space-y-4 pr-2">
          <div v-if="cart.length === 0" class="text-center text-gray-400 mt-10 text-sm">
            Belum ada pesanan
          </div>
          <div v-for="(cartItem, index) in cart" :key="index" class="flex justify-between items-center border-b border-gray-100 pb-3">
            <div class="w-1/2">
              <h4 class="font-semibold text-sm text-gray-800">{{ cartItem.name }}</h4>
              <p class="text-xs text-gray-500">Rp {{ cartItem.price.toLocaleString('id-ID') }}</p>
            </div>
            
            <div class="flex items-center bg-gray-100 rounded-lg p-1">
              <button @click="updateQty(index, -1)" class="w-6 h-6 flex items-center justify-center text-gray-600 font-bold hover:bg-white rounded">-</button>
              <span class="w-6 text-center text-sm font-semibold">{{ cartItem.qty }}</span>
              <button @click="updateQty(index, 1)" class="w-6 h-6 flex items-center justify-center text-gray-600 font-bold hover:bg-white rounded">+</button>
            </div>
          </div>
        </div>

        <div class="border-t border-gray-200 pt-4 mt-4 space-y-2">
          <div class="flex justify-between text-gray-500 text-sm">
            <span>Sub-Total</span>
            <span>Rp {{ subtotal.toLocaleString('id-ID') }}</span>
          </div>
          <div class="flex justify-between font-bold text-lg text-gray-800">
            <span>Total</span>
            <span>Rp {{ subtotal.toLocaleString('id-ID') }}</span>
          </div>
          <button @click="payNow" :disabled="cart.length === 0" 
            class="w-full mt-4 bg-green-800 disabled:bg-gray-400 hover:bg-green-900 text-white font-bold py-3 rounded-xl transition-colors">
            PAY NOW
          </button>
        </div>
      </div>
    </div>

    <button v-if="!isCartOpen && isMobile" @click="isCartOpen = true" class="md:hidden fixed bottom-6 right-6 bg-green-800 text-white p-4 rounded-full shadow-2xl flex items-center gap-2 font-bold z-40">
      <span>🛍️</span>
      <span v-if="cart.length > 0">{{ cart.length }} Item</span>
    </button>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

const emit = defineEmits(['logout']);

// Data Master
const categories = ['All Side Dishes', 'Chicken & Fish', 'Vegetables', 'Fried food'];
const activeCategory = ref('All Side Dishes');

const menuItems = ref([
  { id: 1, name: 'Ayam Rica-Rica', price: 12000, category: 'Chicken & Fish', image: 'https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?auto=format&fit=crop&q=80&w=300' },
  { id: 2, name: 'Telur Balado', price: 6000, category: 'Fried food', image: 'https://images.unsplash.com/photo-1588168333986-5078d3ae3976?auto=format&fit=crop&q=80&w=300' },
  { id: 3, name: 'Sayur Sop', price: 5000, category: 'Vegetables', image: 'https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&q=80&w=300' },
  { id: 4, name: 'Nasi Putih', price: 4000, category: 'All Side Dishes', image: 'https://images.unsplash.com/photo-1536304929831-ee1ca9d44906?auto=format&fit=crop&q=80&w=300' },
]);

// Logika Cart
const cart = ref([]);
const isCartOpen = ref(false); // Untuk Mobile Bottom Sheet

const filteredMenu = computed(() => {
  if (activeCategory.value === 'All Side Dishes') return menuItems.value;
  return menuItems.value.filter(item => item.category === activeCategory.value);
});

const addToCart = (item) => {
  const existingItem = cart.value.find(c => c.id === item.id);
  if (existingItem) {
    existingItem.qty++;
  } else {
    cart.value.push({ ...item, qty: 1 });
  }
};

const updateQty = (index, amount) => {
  cart.value[index].qty += amount;
  if (cart.value[index].qty <= 0) {
    cart.value.splice(index, 1);
  }
};

const subtotal = computed(() => {
  return cart.value.reduce((total, item) => total + (item.price * item.qty), 0);
});

const payNow = () => {
  alert(`Pesanan berhasil dibayar! Total: Rp ${subtotal.value.toLocaleString('id-ID')}`);
  cart.value = [];
  isCartOpen.value = false;
};

// Deteksi ukuran layar untuk logic tampilan Cart di Mobile
const isMobile = ref(false);
const checkScreen = () => {
  isMobile.value = window.innerWidth < 768;
};

onMounted(() => {
  checkScreen();
  window.addEventListener('resize', checkScreen);
});
onUnmounted(() => window.removeEventListener('resize', checkScreen));
</script>

<style scoped>
/* Menyembunyikan scrollbar tapi tetap bisa di-scroll */
.scrollbar-hide::-webkit-scrollbar {
    display: none;
}
.scrollbar-hide {
    -ms-overflow-style: none;
    scrollbar-width: none;
}
</style>