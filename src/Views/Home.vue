<template>
  <div class="bg-gray-50 font-sans antialiased">

    <!-- Hero Section -->
    <section class="relative min-h-[80vh] flex items-start justify-center text-white overflow-hidden">

      <!-- Background Image -->
      <div 
        class="absolute inset-0 bg-cover bg-center transition-transform duration-1000 ease-out transform hover:scale-102"
        :style="{ backgroundImage: `url('https://bcp.cdnchinhphu.vn/Uploaded/hoangtrongdien/2020_04_07/thu%20vien.jpg')` }"
      ></div>

      <!-- Gradient Overlay -->
      <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-black/20 to-transparent"></div>

      <!-- Content -->
      <div class="relative z-10 flex flex-col items-center w-full max-w-4xl mx-auto pt-16 px-4">

        <!-- SEARCH FORM TRÊN CÙNG -->
        <form 
          @submit.prevent="handleSearch" 
          class="mb-8 flex items-center bg-white/90 rounded-full shadow-lg p-2 backdrop-blur-sm group w-full max-w-xl"
        >
          <input 
            v-model="searchQuery"
            type="text" 
            placeholder="Tìm kiếm sách, tác giả"
            class="w-full bg-transparent px-5 py-3 text-gray-800 placeholder-gray-500 focus:outline-none focus:ring-2 focus:ring-yellow-300 rounded-full text-lg"
          />
          <button 
            type="submit" 
            class="bg-yellow-500 text-white rounded-full p-4 hover:bg-yellow-400 transition-all duration-300 transform group-hover:scale-105 active:scale-95 shadow-md flex items-center justify-center"
          >
            🔍
          </button>
        </form>

        <!-- Title -->
        <h1 class="text-4xl md:text-6xl font-bold tracking-wide drop-shadow-lg animate-fade-in-down text-center">
          <span v-if="user.isLoggedIn" class="text-yellow-400">Chào mừng {{ user.username }}</span>
          <span v-else class="text-white">Đi Một Ngày Đàng, Học Một Sàng Khôn</span>
        </h1>

        <!-- Subtitle -->
        <p class="mt-4 md:mt-6 text-lg md:text-xl text-gray-200 leading-relaxed max-w-2xl mx-auto animate-fade-in-up delay-200 text-center">
          Sách Mở Ra Chân Trời Mới
        </p>

      </div>
    </section>

    <!-- Featured Books Section -->
    <section 
      ref="featuredBooksSection" 
      class="max-w-7xl mx-auto px-6 sm:px-8 lg:px-10 py-20 bg-white rounded-xl shadow-lg relative z-20 transform transition-all duration-700 ease-out hover:-translate-y-1 mt-12" 
      :class="{ 'opacity-0 translate-y-6': !isFeaturedBooksSectionVisible, 'opacity-100 translate-y-0': isFeaturedBooksSectionVisible }"
    >
      <h2 class="text-4xl font-extrabold text-gray-900 mb-12 text-center relative after:absolute after:w-16 after:h-1 after:bg-yellow-500 after:bottom-[-10px] after:left-1/2 after:-translate-x-1/2 after:rounded-full">
        Sách Nổi Bật Trong Tháng
      </h2>

      <div v-if="featuredBooks.length > 0" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
        <BookCard
          v-for="book in featuredBooks"
          :key="book._id"
          :book="book"
          class="transition-transform duration-500 ease-out hover:scale-105 hover:shadow-2xl rounded-lg overflow-hidden"
        />
      </div>
      <div v-else class="text-center text-gray-500 text-xl py-10">
        <p>Đang tải những cuốn sách nổi bật nhất...</p>
      </div>

      <div class="mt-16 text-center">
        <router-link to="/books" class="inline-flex items-center bg-yellow-500 text-white px-10 py-4 rounded-full font-semibold text-lg hover:bg-yellow-400 transition-all duration-300 shadow-md transform hover:-translate-y-1 animate-bounce-subtle">
          Xem Tất Cả Sách Thôi Nào ➔
        </router-link>
      </div>
    </section>

  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import apiClient from '../services/apiService';
import { useRouter } from 'vue-router';
import BookCard from '../components/BookCard.vue';
import { useUserStore } from '../stores/userStore';

const featuredBooks = ref([]);
const user = useUserStore();
const searchQuery = ref('');
const router = useRouter();

const featuredBooksSection = ref(null);
const quoteSection = ref(null);

const isFeaturedBooksSectionVisible = ref(false);
const isQuoteSectionVisible = ref(false);

const fetchFeaturedBooks = async () => {
  try {
    const res = await apiClient.get('/books');
    featuredBooks.value = res.data.slice(0, 8);
  } catch (err) {
    console.error('Lỗi khi tải sách nổi bật:', err);
  }
};

const handleSearch = () => {
  if (searchQuery.value.trim()) {
    router.push({ name: 'BookList', query: { q: searchQuery.value.trim() } });
  }
};

onMounted(() => {
  fetchFeaturedBooks();

  const observer = new IntersectionObserver(
    (entries, observerInstance) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          if (entry.target === featuredBooksSection.value) {
            isFeaturedBooksSectionVisible.value = true;
          } else if (entry.target === quoteSection.value) {
            isQuoteSectionVisible.value = true;
          }
          observerInstance.unobserve(entry.target);
        }
      });
    },
    { root: null, rootMargin: '0px', threshold: 0.2 }
  );

  if (featuredBooksSection.value) observer.observe(featuredBooksSection.value);
  if (quoteSection.value) observer.observe(quoteSection.value);

  onUnmounted(() => observer.disconnect());
});
</script>

<style>
@keyframes fadeInDown { from { opacity:0; transform: translateY(-15px); } to { opacity:1; transform: translateY(0); } }
@keyframes fadeInUp { from { opacity:0; transform: translateY(15px); } to { opacity:1; transform: translateY(0); } }
@keyframes bounceSubtle { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-5px); } }

.animate-fade-in-down { animation: fadeInDown 0.9s ease-out forwards; }
.animate-fade-in-up { animation: fadeInUp 0.9s ease-out forwards; }
.animate-bounce-subtle { animation: bounceSubtle 1.5s infinite ease-in-out; }
</style>
