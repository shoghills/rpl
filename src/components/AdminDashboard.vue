<template>
  <div class="min-h-screen bg-gray-50 flex flex-col md:flex-row font-sans text-gray-800">
    
    <aside class="hidden md:flex flex-col w-64 bg-white border-r border-gray-200 min-h-screen p-6">
      <div class="mb-8">
        <h1 class="text-2xl font-bold text-gray-800">Warteg.co <span class="text-green-700 text-xs font-bold px-2 py-0.5 bg-green-50 rounded-md">ADMIN</span></h1>
      </div>
      <nav class="space-y-2 flex-1">
        <button @click="activeTab = 'dashboard'" :class="['w-full flex items-center gap-3 px-4 py-3 rounded-xl font-semibold transition-all', activeTab === 'dashboard' ? 'bg-green-800 text-white shadow-md shadow-green-800/20' : 'text-gray-500 hover:bg-gray-50']">
          <span>📊</span> Dashboard
        </button>
        <button @click="activeTab = 'menu'" :class="['w-full flex items-center gap-3 px-4 py-3 rounded-xl font-semibold transition-all', activeTab === 'menu' ? 'bg-green-800 text-white shadow-md shadow-green-800/20' : 'text-gray-500 hover:bg-gray-50']">
          <span>🍲</span> Manajemen Lauk
        </button>
        <button @click="activeTab = 'transactions'" :class="['w-full flex items-center gap-3 px-4 py-3 rounded-xl font-semibold transition-all', activeTab === 'transactions' ? 'bg-green-800 text-white shadow-md shadow-green-800/20' : 'text-gray-500 hover:bg-gray-50']">
          <span>🧾</span> Catatan Transaksi
        </button>
      </nav>
      <div class="mt-auto border-t border-gray-100 pt-4">
        <button @click="$emit('logout')" class="w-full text-left px-4 py-3 text-red-500 font-bold hover:bg-red-50 rounded-xl transition-colors flex items-center gap-2">
          <span>➔</span> Keluar Ke Kasir
        </button>
      </div>
    </aside>

    <main class="flex-1 flex flex-col h-screen overflow-hidden">
      
      <header class="bg-white px-6 py-4 border-b border-gray-200 flex justify-between items-center z-10 shadow-sm">
        <div>
          <h2 class="text-xl font-bold text-gray-900">{{ pageTitle }}</h2>
          <p class="text-xs text-gray-500 hidden md:block mt-0.5">{{ pageSubtitle }}</p>
        </div>
        <div class="flex items-center gap-3">
          <div class="text-right">
            <p class="font-bold text-sm text-gray-800">Rabu, 10 Juni 2026</p>
            <p class="text-[10px] text-gray-400 uppercase font-bold tracking-wider">Pemilik Warteg</p>
          </div>
          <div class="w-10 h-10 bg-gradient-to-tr from-green-700 to-green-900 text-white rounded-full flex items-center justify-center font-bold shadow-md">A</div>
        </div>
      </header>

      <div class="flex-1 overflow-y-auto p-4 md:p-8 pb-24 md:pb-8">
        
        <div v-if="activeTab === 'dashboard'" class="space-y-6">
          <div class="bg-gradient-to-br from-green-800 to-green-950 p-6 rounded-3xl text-white shadow-xl relative overflow-hidden">
            <div class="absolute -right-10 -bottom-10 w-40 h-40 bg-white/5 rounded-full blur-xl"></div>
            <p class="text-green-200 font-semibold mb-1 uppercase tracking-wider text-xs">Total Pendapatan Hari Ini</p>
            <h3 class="text-4xl font-black">Rp 850.000</h3>
          </div>
          
          <div class="grid grid-cols-2 gap-4">
            <div class="bg-white p-5 rounded-2xl border border-gray-200 shadow-sm flex flex-col justify-between">
              <p class="text-gray-400 font-medium text-xs uppercase tracking-wider">Jumlah Transaksi</p>
              <h4 class="text-2xl font-black text-gray-800 mt-2">42 <span class="text-sm font-semibold text-gray-400">Pelanggan</span></h4>
            </div>
            <div class="bg-white p-5 rounded-2xl border border-gray-200 shadow-sm flex flex-col justify-between">
              <p class="text-gray-400 font-medium text-xs uppercase tracking-wider">Total Lauk Terjual</p>
              <h4 class="text-2xl font-black text-gray-800 mt-2">156 <span class="text-sm font-semibold text-gray-400">Porsi</span></h4>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div class="space-y-3">
              <h4 class="font-bold text-gray-900 text-base flex items-center gap-2">🔥 Total Penjualan Lauk Bulan Ini</h4>
              <div class="space-y-2">
                <div v-for="(item, index) in topSelling" :key="index" class="bg-white p-4 rounded-xl border border-gray-200 flex items-center justify-between shadow-sm">
                  <div class="flex items-center gap-3">
                    <div class="w-8 h-8 bg-green-50 text-green-800 font-bold rounded-lg flex items-center justify-center text-sm">{{ index + 1 }}</div>
                    <p class="font-bold text-sm text-gray-800">{{ item.name }}</p>
                  </div>
                  <span class="text-xs font-bold px-2.5 py-1 bg-gray-100 text-gray-600 rounded-md">{{ item.sold }} Porsi Terjual</span>
                </div>
              </div>
            </div>

            <div class="space-y-3">
              <h4 class="font-bold text-gray-900 text-base flex items-center gap-2">⏱️ Transaksi Terbaru</h4>
              <div class="space-y-2">
                <div v-for="(trx, index) in recentTransactions" :key="index" class="bg-white p-4 rounded-xl border border-gray-200 flex items-center justify-between shadow-sm">
                  <div>
                    <p class="font-bold text-sm text-gray-800">Rp {{ trx.amount.toLocaleString('id-ID') }}</p>
                    <p class="text-xs text-gray-400">{{ trx.time }}</p>
                  </div>
                  <span class="text-xs font-bold text-green-700 bg-green-50 px-2.5 py-1 rounded-md">Selesai</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div v-if="activeTab === 'menu'" class="space-y-6">
          <div class="flex flex-col sm:flex-row gap-4 justify-between sm:items-center">
            <div class="flex gap-2 overflow-x-auto pb-1 scrollbar-hide">
              <button class="px-4 py-1.5 bg-green-800 text-white text-xs font-bold rounded-full whitespace-nowrap shadow-sm shadow-green-800/20">SEMUA</button>
              <button class="px-4 py-1.5 bg-white border border-gray-200 text-gray-600 text-xs font-bold rounded-full whitespace-nowrap">AYAM & IKAN</button>
              <button class="px-4 py-1.5 bg-white border border-gray-200 text-gray-600 text-xs font-bold rounded-full whitespace-nowrap">SAYURAN</button>
              <button class="px-4 py-1.5 bg-white border border-gray-200 text-gray-600 text-xs font-bold rounded-full whitespace-nowrap">GORENGAN</button>
            </div>
            <button @click="showAddModal = true" class="bg-green-800 hover:bg-green-900 text-white px-4 py-2.5 rounded-xl font-bold text-xs shadow-md shadow-green-800/20 transition-all flex items-center justify-center gap-1.5">
              <span>+</span> Tambah Lauk Baru
            </button>
          </div>

          <div class="bg-white rounded-2xl border border-gray-200 shadow-sm overflow-hidden">
            <table class="w-full text-left border-collapse hidden md:table">
              <thead>
                <tr class="bg-gray-50 text-gray-400 text-[11px] font-bold uppercase tracking-wider border-b border-gray-100">
                  <th class="p-4">Info Menu</th>
                  <th class="p-4">Kategori</th>
                  <th class="p-4">Harga Porsi</th>
                  <th class="p-4">Status</th>
                  <th class="p-4 text-center">Aksi</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="menu in menuList" :key="menu.id" class="border-b border-gray-100 hover:bg-gray-50/50 transition-colors">
                  <td class="p-4 flex items-center gap-3">
                    <img :src="menu.image" class="w-12 h-12 rounded-xl object-cover border border-gray-100 shadow-inner" />
                    <span class="font-bold text-sm text-gray-900">{{ menu.name }}</span>
                  </td>
                  <td class="p-4 text-sm text-gray-500 font-medium">{{ menu.category }}</td>
                  <td class="p-4 text-sm font-bold text-gray-900">Rp {{ menu.price.toLocaleString('id-ID') }}</td>
                  <td class="p-4">
                    <span :class="['px-2.5 py-1 rounded-md text-[10px] font-bold tracking-wide uppercase', menu.available ? 'bg-green-50 text-green-700 border border-green-200' : 'bg-red-50 text-red-600 border border-red-100']">
                      {{ menu.available ? 'Tersedia' : 'Habis' }}
                    </span>
                  </td>
                  <td class="p-4 text-center">
                    <button @click="openEditModal(menu)" class="text-blue-600 font-bold text-xs bg-blue-50 hover:bg-blue-100 px-3 py-1.5 rounded-lg transition-colors">Edit</button>
                  </td>
                </tr>
              </tbody>
            </table>

            <div class="md:hidden divide-y divide-gray-100">
              <div v-for="menu in menuList" :key="menu.id" class="p-4 flex items-center gap-3 hover:bg-gray-50">
                <img :src="menu.image" class="w-16 h-16 rounded-xl object-cover shadow-inner" />
                <div class="flex-1 min-w-0">
                  <h4 class="font-bold text-sm text-gray-900 truncate">{{ menu.name }}</h4>
                  <p class="text-[11px] text-gray-400 font-semibold uppercase tracking-wider">{{ menu.category }}</p>
                  <p class="text-sm font-bold text-green-800 mt-0.5">Rp {{ menu.price.toLocaleString('id-ID') }}</p>
                </div>
                <div class="flex flex-col items-end gap-2 shrink-0">
                  <span :class="['text-[10px] font-bold uppercase tracking-wider', menu.available ? 'text-green-600' : 'text-red-500']">
                    {{ menu.available ? 'Tersedia' : 'Habis' }}
                  </span>
                  <button @click="openEditModal(menu)" class="bg-gray-100 hover:bg-gray-200 text-gray-700 px-3 py-1 text-xs font-bold rounded-lg transition-colors">Edit</button>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div v-if="activeTab === 'transactions'" class="space-y-4">
          <div class="flex items-center justify-between">
            <p class="font-bold text-xs text-gray-400 uppercase tracking-wider">Kalender Riwayat: 10/06/2026</p>
            <span class="text-xs bg-white border border-gray-200 px-3 py-1 rounded-md font-semibold text-gray-500 shadow-sm">Hari Ini</span>
          </div>
          
          <div class="space-y-2.5">
            <div v-for="(trx, index) in transactions" :key="index" 
                 @click="openDetailModal(trx)"
                 class="bg-white p-4 rounded-xl border border-gray-200 shadow-sm flex justify-between items-center cursor-pointer hover:border-green-600 hover:shadow-md transition-all group">
              <div>
                <h4 class="font-black text-base text-gray-900 group-hover:text-green-800 transition-colors">{{ trx.time }}</h4>
                <p class="text-xs text-gray-400 font-medium mt-0.5">{{ trx.items }} Lauk ({{ trx.portions }} Porsi)</p>
              </div>
              <div class="flex items-center gap-3">
                <h4 class="font-black text-base text-gray-800">Rp {{ trx.total.toLocaleString('id-ID') }}</h4>
                <span class="text-gray-300 group-hover:text-green-700 transform group-hover:translate-x-1 transition-all">➔</span>
              </div>
            </div>
          </div>
        </div>

      </div>
    </main>

    <nav class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-gray-200 flex justify-around pb-safe z-40 shadow-xl">
      <button @click="activeTab = 'dashboard'" :class="['flex flex-col items-center pt-3 pb-2 w-1/3 transition-all', activeTab === 'dashboard' ? 'text-green-800 font-black border-t-2 border-green-800' : 'text-gray-400']">
        <span class="text-xl mb-0.5">📊</span>
        <span class="text-[10px] uppercase font-bold tracking-wide">Dashboard</span>
      </button>
      <button @click="activeTab = 'menu'" :class="['flex flex-col items-center pt-3 pb-2 w-1/3 transition-all', activeTab === 'menu' ? 'text-green-800 font-black border-t-2 border-green-800' : 'text-gray-400']">
        <span class="text-xl mb-0.5">🍲</span>
        <span class="text-[10px] uppercase font-bold tracking-wide">Lauk</span>
      </button>
      <button @click="activeTab = 'transactions'" :class="['flex flex-col items-center pt-3 pb-2 w-1/3 transition-all', activeTab === 'transactions' ? 'text-green-800 font-black border-t-2 border-green-800' : 'text-gray-400']">
        <span class="text-xl mb-0.5">🧾</span>
        <span class="text-[10px] uppercase font-bold tracking-wide">Transaksi</span>
      </button>
    </nav>

    <div v-if="showAddModal" class="fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4 backdrop-blur-sm animate-fade-in">
      <div class="bg-white rounded-3xl w-full max-w-md overflow-hidden flex flex-col max-h-[90vh] shadow-2xl">
        <div class="p-6 overflow-y-auto">
          <div class="flex items-center gap-3 mb-6 pb-2 border-b border-gray-100">
            <button @click="showAddModal = false" class="text-gray-400 hover:text-gray-800 font-bold text-lg">←</button>
            <h3 class="text-lg font-black text-gray-900">Tambah Lauk</h3>
          </div>
          
          <div class="space-y-4">
            <div>
              <label class="block text-xs font-bold text-gray-400 uppercase tracking-wider mb-1.5">Nama Lauk</label>
              <input type="text" class="w-full bg-gray-50 border border-gray-200 rounded-xl px-4 py-2.5 text-sm outline-none focus:border-green-700 bg-white" placeholder="Nama makanan..." />
            </div>
            
            <div>
              <label class="block text-xs font-bold text-gray-400 uppercase tracking-wider mb-1.5">Kategori</label>
              <div class="flex flex-wrap gap-1.5">
                <button class="px-3 py-1.5 bg-green-800 text-white text-[11px] font-bold rounded-lg">AYAM & IKAN</button>
                <button class="px-3 py-1.5 bg-gray-50 text-gray-500 text-[11px] font-bold rounded-lg border border-gray-200">SAYURAN</button>
                <button class="px-3 py-1.5 bg-gray-50 text-gray-500 text-[11px] font-bold rounded-lg border border-gray-200">GORENGAN</button>
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold text-gray-400 uppercase tracking-wider mb-1.5">Harga Lauk</label>
              <div class="relative">
                <span class="absolute left-4 top-2.5 text-sm font-bold text-gray-400">Rp</span>
                <input type="number" class="w-full bg-gray-50 border border-gray-200 rounded-xl pl-10 pr-4 py-2.5 text-sm outline-none focus:border-green-700 bg-white" placeholder="Masukkan Harga.." />
              </div>
            </div>

            <div>
              <label class="block text-xs font-bold text-gray-400 uppercase tracking-wider mb-1.5">Upload Foto Makanan</label>
              <div class="border-2 border-dashed border-gray-200 bg-gray-50 rounded-2xl h-28 flex flex-col items-center justify-center text-gray-400 cursor-pointer hover:bg-gray-100/70 transition-colors">
                <span class="text-xl mb-0.5">↑</span>
                <span class="text-xs font-bold">Klik untuk upload foto</span>
              </div>
            </div>
          </div>
        </div>
        <div class="p-4 border-t border-gray-100 bg-gray-50 grid grid-cols-2 gap-3">
          <button @click="showAddModal = false" class="py-2.5 text-xs font-bold text-gray-500 bg-white border border-gray-200 rounded-xl hover:bg-gray-100">Kembali</button>
          <button @click="showAddModal = false" class="py-2.5 text-xs font-bold text-white bg-green-800 rounded-xl hover:bg-green-900 shadow-md shadow-green-800/10">Lanjut</button>
        </div>
      </div>
    </div>

    <div v-if="showEditModal" class="fixed inset-0 bg-black/60 z-50 flex items-center justify-center p-4 backdrop-blur-sm animate-fade-in">
      <div class="bg-white rounded-3xl w-full max-w-sm p-6 relative shadow-2xl">
        <button @click="showEditModal = false" class="absolute top-4 right-4 text-gray-400 hover:text-gray-800 font-bold text-base">✕</button>
        <h3 class="text-lg font-black text-gray-900 mb-5 border-b border-gray-100 pb-2">Edit Data Lauk</h3>
        
        <div class="space-y-4 mb-6">
          <div>
            <label class="block text-[10px] font-bold text-gray-400 uppercase tracking-wider mb-0.5">Nama Menu</label>
            <input type="text" v-model="selectedMenu.name" class="w-full border-b border-gray-200 py-1.5 font-bold text-sm text-gray-800 focus:outline-none focus:border-green-700 bg-white" />
          </div>
          <div>
            <label class="block text-[10px] font-bold text-gray-400 uppercase tracking-wider mb-0.5">Kategori</label>
            <select v-model="selectedMenu.category" class="w-full border-b border-gray-200 py-1.5 font-bold text-sm text-gray-800 focus:outline-none focus:border-green-700 bg-white">
              <option>Ayam & Ikan</option>
              <option>Sayuran</option>
              <option>Gorengan</option>
              <option>Lain-lain</option>
            </select>
          </div>
          <div>
            <label class="block text-[10px] font-bold text-gray-400 uppercase tracking-wider mb-0.5">Harga Porsi (Rp)</label>
            <input type="number" v-model="selectedMenu.price" class="w-full border-b border-gray-200 py-1.5 font-bold text-sm text-gray-800 focus:outline-none focus:border-green-700 bg-white" />
          </div>
          <div class="pt-1">
            <label class="block text-[10px] font-bold text-gray-400 uppercase tracking-wider mb-2">Status Ketersediaan</label>
            <div class="flex gap-4">
              <label class="flex items-center gap-1.5 cursor-pointer text-sm font-bold text-gray-700">
                <input type="radio" :value="true" v-model="selectedMenu.available" class="accent-green-800 w-4 h-4" />
                <span>Tersedia</span>
              </label>
              <label class="flex items-center gap-1.5 cursor-pointer text-sm font-bold text-gray-700">
                <input type="radio" :value="false" v-model="selectedMenu.available" class="accent-green-800 w-4 h-4" />
                <span>Habis</span>
              </label>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <button @click="showEditModal = false" class="py-2.5 text-xs font-bold text-gray-500 bg-gray-50 rounded-xl hover:bg-gray-100">Batal</button>
          <button @click="saveEdit" class="py-2.5 text-xs font-bold text-white bg-green-800 rounded-xl hover:bg-green-900 shadow-md shadow-green-800/10">Simpan</button>
        </div>
      </div>
    </div>

    <div v-if="showDetailModal" class="fixed inset-0 bg-black/60 z-50 flex items-end md:items-center justify-center md:p-4 backdrop-blur-sm animate-fade-in">
      <div class="bg-white rounded-t-3xl md:rounded-3xl w-full max-w-sm p-6 shadow-2xl relative">
        <div class="flex justify-between items-start border-b border-gray-100 pb-3 mb-4">
          <div>
            <h3 class="font-black text-lg text-gray-900">Detail Pesanan</h3>
            <p class="text-[10px] text-gray-400 font-medium mt-0.5">Selesai pada 10 Juni 2026 pukul {{ selectedTransaction.time }}</p>
          </div>
          <button @click="showDetailModal = false" class="text-gray-400 hover:text-gray-800 font-bold text-lg">✕</button>
        </div>

        <div class="space-y-3 mb-4 max-h-40 overflow-y-auto pr-1">
          <div class="flex justify-between items-center text-sm border-b border-gray-50 pb-2">
            <div>
              <p class="font-bold text-gray-800 text-sm">Nasi Putih</p>
              <p class="text-[11px] text-gray-400">Rp 4.000 x 1</p>
            </div>
            <p class="font-bold text-gray-800">Rp 4.000</p>
          </div>
          <div v-if="selectedTransaction.total > 6000" class="flex justify-between items-center text-sm border-b border-gray-50 pb-2">
            <div>
              <p class="font-bold text-gray-800 text-sm">Ayam Rica-Rica</p>
              <p class="text-[11px] text-gray-400">Rp 12.000 x 1</p>
            </div>
            <p class="font-bold text-gray-800">Rp 12.000</p>
          </div>
          <div v-if="selectedTransaction.total === 29000" class="flex justify-between items-center text-sm border-b border-gray-50 pb-2">
            <div>
              <p class="font-bold text-gray-800 text-sm">Sayur Sop & Es Teh</p>
              <p class="text-[11px] text-gray-400">Porsi Gabungan</p>
            </div>
            <p class="font-bold text-gray-800">Rp 13.000</p>
          </div>
        </div>

        <div class="border-t border-gray-100 pt-3 mb-5">
          <div class="flex justify-between text-xs text-gray-400 font-semibold mb-0.5">
            <span>Subtotal</span>
            <span>Rp {{ selectedTransaction.total?.toLocaleString('id-ID') }}</span>
          </div>
          <div class="flex justify-between text-base font-black text-gray-900">
            <span>Total Transaksi</span>
            <span class="text-green-800">Rp {{ selectedTransaction.total?.toLocaleString('id-ID') }}</span>
          </div>
        </div>

        <button @click="deleteTransaction" class="w-full border-2 border-red-500 text-red-500 hover:bg-red-50 font-bold text-xs py-2.5 rounded-xl transition-colors mb-3">
          HAPUS TRANSAKSI INI
        </button>
        <p class="text-[9px] text-gray-400 text-center px-4 leading-normal">
          Menghapus transaksi akan otomatis memotong nilai rekap pendapatan dan porsi lauk terjual pada laporan harian.
        </p>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// State Kontrol Utama
const activeTab = ref('dashboard');
const showAddModal = ref(false);
const showEditModal = ref(false);
const showDetailModal = ref(false);

const selectedMenu = ref({});
const selectedTransaction = ref({});

// Fungsi Navigasi Judul Header Dinamis
const pageTitle = computed(() => {
  if (activeTab.value === 'dashboard') return 'Ringkasan Penjualan';
  if (activeTab.value === 'menu') return 'Manajemen Lauk';
  return 'Catatan Transaksi';
});

const pageSubtitle = computed(() => {
  if (activeTab.value === 'dashboard') return 'Pantau performa omzet dan lauk warteg Anda secara real-time.';
  if (activeTab.value === 'menu') return 'Kelola daftar menu, atur harga, dan perbarui ketersediaan lauk hari ini.';
  return 'Daftar riwayat penjualan kasir harian.';
});

// ==========================================
// DUMMY STATE DATA (SESUAI PDF DESAIN)
// ==========================================
const topSelling = ref([
  { name: 'Ayam Rica-Rica', sold: 540 },
  { name: 'Telur Balado', sold: 420 },
  { name: 'Sayur Sop', sold: 310 }
]);

const recentTransactions = ref([
  { amount: 24000, time: 'Baru Saja' },
  { amount: 16000, time: '5 menit yang lalu' },
  { amount: 45000, time: '12 menit yang lalu' }
]);

const menuList = ref([
  { id: 1, name: 'Ayam Rica-Rica', category: 'Ayam & Ikan', price: 12000, available: true, image: 'https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?w=150' },
  { id: 2, name: 'Telur Balado', category: 'Lain-lain', price: 6000, available: false, image: 'https://images.unsplash.com/photo-1588168333986-5078d3ae3976?w=150' },
  { id: 3, name: 'Nasi Putih', category: 'Lain-lain', price: 4000, available: true, image: 'https://images.unsplash.com/photo-1536304929831-ee1ca9d44906?w=150' }
]);

const transactions = ref([
  { time: '12:30 WIB', items: 2, portions: 2, total: 16000 },
  { time: '12:15 WIB', items: 3, portions: 4, total: 29000 },
  { time: '11:45 WIB', items: 1, portions: 1, total: 6000 }
]);

// ==========================================
// LOGIK LOGAL EVENT HANDLER
// ==========================================
const openEditModal = (menu) => {
  selectedMenu.value = { ...menu };
  showEditModal.value = true;
};

const saveEdit = () => {
  const index = menuList.value.findIndex(m => m.id === selectedMenu.value.id);
  if (index !== -1) {
    menuList.value[index] = selectedMenu.value;
  }
  showEditModal.value = false;
};

const openDetailModal = (trx) => {
  selectedTransaction.value = trx;
  showDetailModal.value = true;
};

const deleteTransaction = () => {
  transactions.value = transactions.value.filter(t => t.time !== selectedTransaction.value.time);
  showDetailModal.value = false;
  alert('Transaksi berhasil dihapus dari rekap penjualan harian.');
};
</script>

<style scoped>
/* Transisi Animasi Sederhana */
.scrollbar-hide::-webkit-scrollbar { display: none; }
.scrollbar-hide { -ms-overflow-style: none; scrollbar-width: none; }
.pb-safe { padding-bottom: env(safe-area-inset-bottom); }

.animate-fade-in {
  animation: fadeIn 0.2s ease-out;
}
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
</style>