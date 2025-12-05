<script setup>
import { ref, onMounted } from 'vue';
import apiClient from '../../services/apiService'
import { useUserStore } from "../../stores/userStore";

const userStore = useUserStore();

const loading = ref(true);
const error = ref(null);
const stats = ref({
  totalBookTitles: 0,
  totalUsers: 0,
  currentlyBorrowed: 0,
  overdueBooks: 0,
});
const overdueList = ref([]);
const outOfStockBooks = ref([]);

async function fetchDashboardData() {
  loading.value = true;
  error.value = null;
  try {
    const [booksRes, usersRes, borrowsRes, outOfStockRes] = await Promise.all([
      apiClient.get('/books'),
      apiClient.get('/users'),
      apiClient.get('/borrows'),
      apiClient.get('/books/out-of-stock'),
    ]);

    stats.value.totalBookTitles = booksRes.data?.length || 0;
    stats.value.totalUsers = usersRes.data?.length || 0;
    outOfStockBooks.value = outOfStockRes.data;

    if (borrowsRes.data) {
      const allBorrows = borrowsRes.data;
      const now = new Date();
      const activeBorrows = allBorrows.filter(b => b.status === 'Đang mượn');
      stats.value.currentlyBorrowed = activeBorrows.length;

      overdueList.value = activeBorrows.filter(b => new Date(b.ngayTra) < now);
      stats.value.overdueBooks = overdueList.value.length;
    }

  } catch (err) {
    error.value = "Không thể tải dữ liệu từ máy chủ.";
    console.error(err);
  } finally {
    loading.value = false;
  }
}

onMounted(fetchDashboardData);

function formatDate(dateString) {
  if (!dateString) return 'N/A';
  return new Date(dateString).toLocaleDateString('vi-VN');
}

function getCardGradient(type) {
  switch(type) {
    case 'books': return 'bg-gradient-to-r from-indigo-100 to-indigo-300';
    case 'users': return 'bg-gradient-to-r from-purple-100 to-purple-300';
    case 'borrowed': return 'bg-gradient-to-r from-yellow-100 to-yellow-300';
    case 'overdue': return 'bg-gradient-to-r from-red-100 to-red-300';
    default: return 'bg-gray-100';
  }
}

function getCardIcon(type) {
  switch(type) {
    case 'books': return `<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-indigo-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.246 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" /></svg>`;
    case 'users': return `<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-purple-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M15 21v-1a6 6 0 00-1.78-4.125a4 4 0 00-6.44-6.44" /></svg>`;
    case 'borrowed': return `<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-yellow-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>`;
    case 'overdue': return `<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-red-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" /></svg>`;
  }
}
</script>

<template>
  <div class="p-6">
    <!-- Header -->
    <div class="mb-8">
      <h1 class="text-3xl font-bold text-gray-800">Dashboard</h1>
      <p class="mt-1 text-gray-500">Chào mừng trở lại, <span class="font-semibold">{{ userStore.username }}</span>! Đây là tổng quan hệ thống.</p>
    </div>

    <!-- Loading & Error -->
    <div v-if="loading" class="text-center text-gray-500 py-20">Đang tải dữ liệu...</div>
    <div v-if="error" class="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded-lg mb-6" role="alert">
      <strong class="font-bold">Lỗi!</strong>
      <span class="block sm:inline"> {{ error }}</span>
    </div>

    <!-- Stats Cards -->
    <div v-if="!loading && !error" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
      <div v-for="type in ['books','users','borrowed','overdue']" :key="type" :class="getCardGradient(type) + ' p-6 rounded-xl shadow-lg flex items-center gap-4 transform hover:-translate-y-1 transition'">
        <div v-html="getCardIcon(type)"></div>
        <div>
          <p class="text-sm font-semibold text-gray-700">
            {{ type === 'books' ? 'Tổng số đầu sách' :
               type === 'users' ? 'Tổng số độc giả' :
               type === 'borrowed' ? 'Sách đang mượn' : 'Sách quá hạn' }}
          </p>
          <span class="text-2xl font-bold text-gray-900">
            {{ type === 'books' ? stats.totalBookTitles :
               type === 'users' ? stats.totalUsers :
               type === 'borrowed' ? stats.currentlyBorrowed : stats.overdueBooks }}
          </span>
        </div>
      </div>
    </div>

    <!-- Lists -->
    <div v-if="!loading && !error" class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      <!-- Overdue Books -->
      <div class="bg-white p-6 rounded-xl shadow-lg">
        <h2 class="text-xl font-bold text-gray-800 mb-4">Sách quá hạn</h2>
        <div v-if="overdueList.length > 0" class="space-y-3 max-h-96 overflow-y-auto">
          <div v-for="item in overdueList" :key="item._id" class="p-3 rounded-lg bg-red-50 flex justify-between items-center hover:bg-red-100 transition">
            <div>
              <p class="font-semibold text-gray-800">{{ item.bookId?.tenSach }}</p>
              <p class="text-sm text-gray-600">{{ item.borrowerId ? (item.borrowerId.hoTenNV || `${item.borrowerId.hoLot} ${item.borrowerId.ten}`) : 'Không rõ' }}</p>
            </div>
            <span class="text-red-600 font-semibold">{{ formatDate(item.ngayTra) }}</span>
          </div>
        </div>
        <p v-else class="text-gray-500 text-center py-8">Không có sách nào quá hạn.</p>
      </div>

      <!-- Out of Stock -->
      <div class="bg-white p-6 rounded-xl shadow-lg">
        <h2 class="text-xl font-bold text-gray-800 mb-4">Sách đã hết</h2>
        <div v-if="outOfStockBooks.length > 0" class="space-y-3 max-h-96 overflow-y-auto">
          <div v-for="book in outOfStockBooks" :key="book._id" class="p-3 rounded-lg bg-gray-50 flex justify-between items-center hover:bg-gray-100 transition">
            <div>
              <p class="font-semibold text-gray-800">{{ book.tenSach }}</p>
              <p class="text-sm text-gray-600">{{ book.tacGia }}</p>
            </div>
          </div>
        </div>
        <p v-else class="text-gray-500 text-center py-8">Không có sách nào hết hàng.</p>
      </div>
    </div>
  </div>
</template>
