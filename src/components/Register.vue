<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-100 p-4">
    <div class="flex flex-col-reverse md:flex-row bg-white rounded-2xl shadow-xl overflow-hidden w-full max-w-5xl h-auto md:h-[600px]">
      
      <div class="w-full md:w-5/12 bg-green-900 text-white p-8 md:p-12 flex flex-col justify-center relative overflow-hidden">
        <div class="absolute -top-24 -left-24 w-64 h-64 bg-green-800 rounded-full mix-blend-multiply filter blur-2xl opacity-50"></div>
        <div class="absolute -bottom-24 -right-24 w-64 h-64 bg-green-700 rounded-full mix-blend-multiply filter blur-2xl opacity-50"></div>
        
        <div class="relative z-10">
          <h1 class="text-3xl font-bold mb-4 leading-tight">Mulai Digitalisasi Warteg<br>Anda Sekarang.</h1>
          <p class="text-green-100 text-sm leading-relaxed mb-8">
            Daftarkan akun admin warteg Anda untuk mengelola menu harian, mencatat transaksi penjualan otomatis, dan melihat rekap pendapatan secara terpusat tanpa repot.
          </p>
          <div class="bg-green-800/50 border border-green-700 p-4 rounded-xl inline-block">
            <p class="text-xs uppercase font-bold text-green-300 mb-1">Terbuka Untuk</p>
            <p class="font-semibold">Pemilik & Internal Warteg</p>
          </div>
        </div>
      </div>

      <div class="w-full md:w-7/12 p-8 md:p-12 flex flex-col justify-center overflow-y-auto">
        <div class="mb-8">
          <h2 class="text-2xl font-bold text-gray-800 mb-1">Daftar Akun Admin</h2>
          <p class="text-gray-500 text-sm">Kelola bisnis warteg konvensional menjadi serba digital dan modern.</p>
        </div>

        <form @submit.prevent="handleRegister" class="space-y-5">
          <div>
            <label class="block text-xs font-semibold text-gray-500 uppercase mb-2">Nama Lengkap Pemilik</label>
            <input type="text" v-model="form.name" class="w-full border-b-2 border-gray-200 focus:border-green-700 outline-none py-2 transition-colors" placeholder="Contoh: Budi Santoso" required />
          </div>
          <div>
            <label class="block text-xs font-semibold text-gray-500 uppercase mb-2">Username Baru</label>
            <input type="text" v-model="form.username" class="w-full border-b-2 border-gray-200 focus:border-green-700 outline-none py-2 transition-colors" placeholder="Masukkan nama pengguna unik" required />
          </div>
          <div class="flex gap-4 flex-col md:flex-row">
            <div class="w-full">
              <label class="block text-xs font-semibold text-gray-500 uppercase mb-2">Kata Sandi</label>
              <input type="password" v-model="form.password" class="w-full border-b-2 border-gray-200 focus:border-green-700 outline-none py-2 transition-colors" placeholder="Minimal 8 karakter" required />
            </div>
            <div class="w-full">
              <label class="block text-xs font-semibold text-gray-500 uppercase mb-2">Konfirmasi Kata Sandi</label>
              <input type="password" v-model="form.confirmPassword" class="w-full border-b-2 border-gray-200 focus:border-green-700 outline-none py-2 transition-colors" placeholder="Ulangi kata sandi Anda" required />
            </div>
          </div>
          <button type="submit" class="w-full bg-gray-900 hover:bg-black text-white font-bold py-3 px-4 rounded-xl transition-colors mt-6 shadow-lg shadow-gray-900/30">
            BUAT AKUN ADMIN
          </button>
        </form>

        <div class="mt-6 text-center">
          <p class="text-sm text-gray-500">
            Sudah terdaftar? 
            <button @click="$emit('go-to-login')" class="text-green-700 font-bold hover:underline">Masuk Sekarang</button>
          </p>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

const emit = defineEmits(['go-to-login', 'register-success']);

const form = reactive({
  name: '',
  username: '',
  password: '',
  confirmPassword: ''
});

const handleRegister = () => {
  if (form.password !== form.confirmPassword) {
    alert('Kata sandi tidak cocok!');
    return;
  }
  emit('register-success');
};
</script>