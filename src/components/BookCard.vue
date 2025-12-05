<template>
  <div class="bg-white rounded-xl shadow-xl border border-gray-100 overflow-hidden flex flex-col min-h-[400px]
              transform transition-all duration-300 hover:scale-[1.015] hover:shadow-2xl hover:border-gray-200">
    
    <img
      :src="book.hinhAnh || defaultImg"
      :alt="`Bìa sách ${book.tenSach}`"
      class="w-full h-56 object-cover mb-4 rounded-t-xl" 
    />

    <div class="p-4 flex flex-col flex-grow">
      <h3 class="font-bold text-lg md:text-xl text-gray-900 mb-2 line-clamp-2 leading-snug">
        {{ book.tenSach }}
      </h3>

      <p class="text-sm text-gray-700 mb-1">
        Tác giả: <span class="font-medium">{{ book.tacGia }}</span>
      </p>
      <p class="text-sm text-gray-800 font-semibold mb-3">
        Giá: {{ book.donGia ? book.donGia.toLocaleString() + '₫' : 'Chưa cập nhật' }}
      </p>
      <router-link
        :to="`/books/masach/${book.maSach}`"
        class="mt-auto inline-flex items-center justify-center 
               px-6 py-3.5 bg-gray-800 text-white rounded-lg font-semibold text-base 
               hover:bg-gray-700 transition-all duration-300 shadow-md hover:shadow-lg"
        >
        Xem chi tiết 
        <svg class="ml-2 w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path></svg>
      </router-link>
    </div>
  </div>
</template>

<script setup>
const defaultImg = 'https://encrypted-tbn0.gstatic.com/imahttps://media.istockphoto.com/id/169993375/vi/anh/gi%C3%A1-s%C3%A1ch-b%C3%AAn-trong-th%C6%B0-vi%E1%BB%87n-c%C3%B4ng-c%E1%BB%99ng-stockholm.jpg?s=612x612&w=0&k=20&c=mS7c-qYohSNeW1mmjNQczSGUBtJMi3_RlnPgVJFgoEc=ges?q=tbn:ANd9GcTA6n3XTWWtTAYF4s6Fqixv6GEq07WL9I_6S-VETdjEiA&s';
defineProps({
  book: Object
});
</script>
