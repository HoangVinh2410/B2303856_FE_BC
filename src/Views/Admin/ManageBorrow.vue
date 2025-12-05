<script setup>
import { ref, onMounted, computed } from 'vue';
import apiClient from '../../services/apiService'

const borrows = ref([]);
const searchTerm = ref('');
const filterStatus = ref('Tất cả');

async function fetchData() {
  try {
    const res = await apiClient.get('/borrows');
    borrows.value = res.data;
  } catch (error) {
    console.error("Lỗi khi tải lịch sử mượn:", error);
  }
}

onMounted(fetchData);

const filteredBorrows = computed(() => {
  let filtered = borrows.value;

  if (filterStatus.value !== 'Tất cả') {
    if (filterStatus.value === 'Quá hạn') {
      filtered = filtered.filter(b => b.status === 'Đang mượn' && new Date(b.ngayTra) < new Date());
    } else {
      filtered = filtered.filter(b => b.status === filterStatus.value);
    }
  }

  if (searchTerm.value) {
    const lowerCaseSearch = searchTerm.value.toLowerCase();
    filtered = filtered.filter(b => 
      b.bookId?.tenSach.toLowerCase().includes(lowerCaseSearch) ||
      getBorrowerName(b.borrowerId).toLowerCase().includes(lowerCaseSearch)
    );
  }

  return filtered;
});

async function deleteBorrow(borrowId) {
  if (!window.confirm("Bạn có chắc chắn muốn XÓA VĨNH VIỄN phiếu mượn này không?")) return;
  try {
    await apiClient.delete(`/borrows/${borrowId}`);
    await fetchData();
    alert("Xóa phiếu mượn thành công!");
  } catch (error) {
    alert("Xóa thất bại.");
  }
}

async function markAsReturned(borrowId) {
  if (!window.confirm("Bạn có chắc chắn muốn đánh dấu phiếu mượn này là đã trả không?")) return;
  try {
    await apiClient.patch(`/borrows/return/${borrowId}`);
    await fetchData();
    alert("Cập nhật thành công!");
  } catch (error) {
    alert("Cập nhật thất bại.");
  }
}

// --- Helper ---
function getBorrowerName(borrower) {
  if (!borrower) return 'Không rõ';
  return borrower.hoTenNV || `${borrower.hoLot} ${borrower.ten}`;
}

function formatDate(dateString) {
  if (!dateString) return 'N/A';
  return new Date(dateString).toLocaleDateString('vi-VN');
}

function getStatusText(item) {
  if (item.status === 'Đã trả') return 'Đã trả';
  if (new Date(item.ngayTra) < new Date()) return 'Quá hạn';
  return 'Đang mượn';
}

function getStatusClass(item) {
  const status = getStatusText(item);
  if (status === 'Đã trả') return 'bg-green-200 text-green-900';
  if (status === 'Quá hạn') return 'bg-red-200 text-red-900';
  return 'bg-yellow-200 text-yellow-900';
}

function getFilterClass(status) {
  return [
    'px-4 py-1 rounded-full text-sm font-semibold transition-all',
    filterStatus.value === status ? 'bg-indigo-500 text-white shadow-lg' : 'bg-gray-200 text-gray-700 hover:bg-indigo-100 hover:text-indigo-600'
  ];
}
</script>

<template>
  <div class="p-6">
    <!-- Header -->
    <div class="mb-6">
      <h1 class="text-2xl font-bold text-gray-800">Quản lý Mượn/Trả</h1>
      <p class="text-sm text-gray-500">Theo dõi mọi hoạt động mượn trả sách. Responsive & đẹp mắt.</p>
    </div>

    <!-- Controls -->
    <div class="flex flex-col md:flex-row gap-3 mb-6 items-center">
      <div class="relative flex-1">
        <input 
          v-model="searchTerm"
          type="text"
          placeholder="Tìm sách hoặc người mượn..."
          class="w-full border border-gray-300 rounded-lg pl-10 pr-3 py-2 text-sm focus:ring-2 focus:ring-indigo-400 focus:border-transparent transition"
        />
        <svg class="absolute left-3 top-1/2 -translate-y-1/2 h-4 w-4 text-gray-400" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
        </svg>
      </div>
      <div class="flex gap-2 flex-wrap">
        <button @click="filterStatus = 'Tất cả'" :class="getFilterClass('Tất cả')">Tất cả</button>
        <button @click="filterStatus = 'Đang mượn'" :class="getFilterClass('Đang mượn')">Đang mượn</button>
        <button @click="filterStatus = 'Quá hạn'" :class="getFilterClass('Quá hạn')">Quá hạn</button>
        <button @click="filterStatus = 'Đã trả'" :class="getFilterClass('Đã trả')">Đã trả</button>
      </div>
    </div>

    <!-- Card List -->
    <div class="grid gap-4 md:grid-cols-1 lg:grid-cols-2 xl:grid-cols-3">
      <div v-for="item in filteredBorrows" :key="item._id" class="p-4 rounded-xl shadow hover:shadow-lg transition bg-gradient-to-br from-white to-gray-50 border border-gray-100">
        <h2 class="font-bold text-gray-800 mb-1">{{ item.bookId?.tenSach || 'Sách đã xóa' }}</h2>
        <p class="text-sm text-gray-500 mb-1">Người mượn: {{ getBorrowerName(item.borrowerId) }}</p>
        <p class="text-sm text-gray-500 mb-1">Ngày mượn: {{ formatDate(item.ngayMuon) }}</p>
        <p class="text-sm text-gray-500 mb-2">Ngày trả: {{ formatDate(item.ngayTra) }}</p>
        <span :class="getStatusClass(item) + ' px-2 py-0.5 rounded-full text-xs font-semibold mb-2 inline-block'">
          {{ getStatusText(item) }}
        </span>
        <div class="flex gap-2 mt-2">
          <button
            v-if="item.status !== 'Đã trả'"
            @click="markAsReturned(item._id)"
            class="flex-1 bg-green-100 text-green-800 hover:bg-green-200 rounded py-1 text-xs font-semibold transition"
          >
            Đã trả
          </button>
          <button
            @click="deleteBorrow(item._id)"
            class="flex-1 bg-red-100 text-red-800 hover:bg-red-200 rounded py-1 text-xs font-semibold transition"
          >
            Xóa
          </button>
        </div>
      </div>
      <p v-if="filteredBorrows.length === 0" class="text-center text-gray-400 col-span-full mt-4">Không có phiếu mượn nào.</p>
    </div>
  </div>
</template>
