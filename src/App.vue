<template>
  <div class="font-sans text-gray-800 bg-gray-100 min-h-screen">
    <Login v-if="currentView === 'login'" @login-success="handleLogin" @go-to-register="currentView = 'register'" />
    
    <Register v-else-if="currentView === 'register'" @go-to-login="currentView = 'login'" @register-success="handleLogin" />
    
    <PosCashier v-else-if="currentView === 'cashier'" @logout="logout" />
    
    <AdminDashboard v-else-if="currentView === 'admin'" @logout="logout" />

    <div class="fixed bottom-20 md:bottom-4 left-4 flex flex-wrap gap-2 z-50 max-w-xs">
      <button @click="currentView = 'login'" class="bg-gray-800 text-white text-[10px] px-2 py-1 rounded">Login</button>
      <button @click="currentView = 'register'" class="bg-gray-800 text-white text-[10px] px-2 py-1 rounded">Register</button>
      <button @click="currentView = 'cashier'" class="bg-blue-800 text-white text-[10px] px-2 py-1 rounded">Kasir</button>
      <button @click="currentView = 'admin'" class="bg-blue-800 text-white text-[10px] px-2 py-1 rounded">Admin</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import Login from './components/Login.vue';
import Register from './components/Register.vue';
import PosCashier from './components/PosCashier.vue';
import AdminDashboard from './components/AdminDashboard.vue';

const currentView = ref('login'); // login | register | cashier | admin

const handleLogin = () => {
  currentView.value = 'cashier';
};

const logout = () => {
  currentView.value = 'login';
};
</script>