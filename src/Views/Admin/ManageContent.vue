<template>
  <div class="p-6">
    <!-- Header -->
    <div class="mb-8">
      <h1 class="text-3xl font-bold text-slate-800">Quản lý Nội dung</h1>
      <p class="mt-1 text-slate-500">Thêm, sửa, xóa sách và nhà xuất bản trong hệ thống.</p>
    </div>

    <!-- Tabs -->
    <div class="border-b border-slate-200 mb-6">
      <nav class="-mb-px flex space-x-6">
        <button @click="activeTab='books'" 
          :class="['py-4 px-1 border-b-2 font-medium text-sm', activeTab==='books' ? 'border-indigo-500 text-indigo-600' : 'border-transparent text-slate-500 hover:text-slate-700 hover:border-slate-300']">
          Quản lý Sách
        </button>
        <button @click="activeTab='publishers'" 
          :class="['py-4 px-1 border-b-2 font-medium text-sm', activeTab==='publishers' ? 'border-indigo-500 text-indigo-600' : 'border-transparent text-slate-500 hover:text-slate-700 hover:border-slate-300']">
          Quản lý Nhà xuất bản
        </button>
      </nav>
    </div>

    <!-- Content -->
    <div>
      <!-- Books Tab -->
      <div v-if="activeTab==='books'">
        <div class="flex flex-col md:flex-row gap-4 mb-4">
          <div class="relative flex-1">
            <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-slate-400" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
            </div>
            <input v-model="bookSearchTerm" type="text" placeholder="Tìm theo tên sách hoặc tác giả..." class="w-full p-3 pl-10 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 transition"/>
          </div>
          <button @click="openBookModal()" class="flex items-center gap-2 bg-indigo-600 text-white px-5 py-3 rounded-lg shadow font-semibold hover:bg-indigo-700 transition">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6m0 0v6m0-6h6m-6 0H6"/></svg>
            <span>Thêm sách mới</span>
          </button>
        </div>

        <!-- Books Table -->
        <div class="bg-white rounded-xl shadow-md overflow-x-auto">
          <table class="w-full text-left">
            <thead class="bg-slate-50">
              <tr class="border-b border-slate-200">
                <th class="p-4 text-sm font-semibold text-slate-600">Tên sách</th>
                <th class="p-4 text-sm font-semibold text-slate-600">Tác giả</th>
                <th class="p-4 text-sm font-semibold text-slate-600">Số lượng</th>
                <th class="p-4 text-sm font-semibold text-slate-600">Hành động</th>
              </tr>
            </thead>
            <tbody class="text-slate-700">
              <tr v-for="book in filteredBooks" :key="book._id" class="border-b border-slate-200 hover:bg-slate-50 transition-colors">
                <td class="p-4 font-medium">{{ book.tenSach }}</td>
                <td class="p-4">{{ book.tacGia }}</td>
                <td class="p-4">{{ book.soQuyen }}</td>
                <td class="p-4 flex gap-2">
                  <button @click="openBookModal(book)" class="p-1.5 text-yellow-500 rounded-full hover:bg-yellow-100 hover:text-yellow-700 transition" title="Sửa">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.5L15.232 5.232z"/></svg>
                  </button>
                  <button @click="deleteBook(book._id, book.tenSach)" class="p-1.5 text-red-500 rounded-full hover:bg-red-100 hover:text-red-700 transition" title="Xóa">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Publishers Tab -->
      <div v-if="activeTab==='publishers'">
        <div class="flex flex-col md:flex-row gap-4 mb-4">
          <input v-model="publisherSearchTerm" type="text" placeholder="Tìm theo tên hoặc địa chỉ NXB..." class="w-full md:w-1/3 p-3 border border-slate-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 transition"/>
          <div class="flex-grow"></div>
          <button @click="openPublisherModal()" class="flex items-center gap-2 bg-indigo-600 text-white px-5 py-3 rounded-lg shadow font-semibold hover:bg-indigo-700 transition">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6m0 0v6m0-6h6m-6 0H6"/></svg>
            <span>Thêm NXB mới</span>
          </button>
        </div>

        <!-- Publishers Table -->
        <div class="bg-white rounded-xl shadow-md overflow-x-auto">
          <table class="w-full text-left">
            <thead class="bg-slate-50">
              <tr class="border-b border-slate-200">
                <th class="p-4 text-sm font-semibold text-slate-600">Tên Nhà xuất bản</th>
                <th class="p-4 text-sm font-semibold text-slate-600">Địa chỉ</th>
                <th class="p-4 text-sm font-semibold text-slate-600">Hành động</th>
              </tr>
            </thead>
            <tbody class="text-slate-700">
              <tr v-for="pub in filteredPublishers" :key="pub._id" class="border-b border-slate-200 hover:bg-slate-50 transition-colors">
                <td class="p-4">{{ pub.tenNXB }}</td>
                <td class="p-4">{{ pub.diaChi }}</td>
                <td class="p-4 flex gap-2">
                  <button @click="openPublisherModal(pub)" class="p-1.5 text-yellow-500 rounded-full hover:bg-yellow-100 hover:text-yellow-700 transition" title="Sửa">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.5L15.232 5.232z"/></svg>
                  </button>
                  <button @click="deletePublisher(pub._id, pub.tenNXB)" class="p-1.5 text-red-500 rounded-full hover:bg-red-100 hover:text-red-700 transition" title="Xóa">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- Book Modal -->
    <Modal v-if="showBookModal" :title="editingBook?'Chỉnh sửa sách':'Thêm sách mới'" @close="showBookModal=false">
      <BookForm :form="bookForm" :publishers="publishers" @submit="saveBook" @cancel="showBookModal=false"/>
    </Modal>

    <!-- Publisher Modal -->
    <Modal v-if="showPublisherModal" :title="editingPublisher?'Chỉnh sửa NXB':'Thêm NXB mới'" @close="showPublisherModal=false">
      <PublisherForm :form="publisherForm" @submit="savePublisher" @cancel="showPublisherModal=false"/>
    </Modal>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import apiClient from '../../services/apiService'

// --- State ---
const activeTab = ref('books')
const books = ref([])
const publishers = ref([])
const bookSearchTerm = ref('')
const publisherSearchTerm = ref('')

// Modal & Forms
const showBookModal = ref(false)
const editingBook = ref(null)
const bookForm = ref({ maSach:null, tenSach:'', tacGia:'', soQuyen:1, maNXB:'', hinhAnh:'', donGia:0, namXuatBan:null })

const showPublisherModal = ref(false)
const editingPublisher = ref(null)
const publisherForm = ref({ maNXB:null, tenNXB:'', diaChi:'' })

// --- Fetch Data ---
async function fetchData() {
  try {
    const [booksRes, publishersRes] = await Promise.all([
      apiClient.get('/books'),
      apiClient.get('/publishers')
    ])
    books.value = booksRes.data
    publishers.value = publishersRes.data
  } catch (err) { console.error(err); alert('Không thể tải dữ liệu') }
}
onMounted(fetchData)

// --- Search ---
const filteredBooks = computed(() => {
  const q = bookSearchTerm.value.toLowerCase()
  return books.value.filter(b => b.tenSach.toLowerCase().includes(q) || b.tacGia.toLowerCase().includes(q))
})
const filteredPublishers = computed(() => {
  const q = publisherSearchTerm.value.toLowerCase()
  return publishers.value.filter(p => p.tenNXB.toLowerCase().includes(q) || (p.diaChi && p.diaChi.toLowerCase().includes(q)))
})

// --- Book Modal ---
function openBookModal(book=null){
  editingBook.value = book
  bookForm.value = book ? { ...book, maNXB: book.maNXB?._id||book.maNXB } : { maSach:null, tenSach:'', tacGia:'', soQuyen:1, maNXB:'', hinhAnh:'', donGia:0, namXuatBan:null }
  showBookModal.value=true
}
async function saveBook(){
  try{
    if(editingBook.value) await apiClient.put(`/books/${editingBook.value._id}`, bookForm.value)
    else await apiClient.post('/books', bookForm.value)
    showBookModal.value=false
    await fetchData()
    alert('Lưu sách thành công!')
  } catch(err){ console.error(err); alert('Lưu sách thất bại.') }
}
async function deleteBook(id,name){
  if(!confirm(`Bạn có chắc chắn muốn xóa sách "${name}" không?`)) return
  try{ await apiClient.delete(`/books/${id}`); await fetchData(); alert('Xóa sách thành công!') }
  catch(err){ console.error(err); alert('Xóa thất bại') }
}

// --- Publisher Modal ---
function openPublisherModal(pub=null){
  editingPublisher.value = pub
  publisherForm.value = pub? {...pub} : { maNXB:null, tenNXB:'', diaChi:'' }
  showPublisherModal.value=true
}
async function savePublisher(){
  try{
    if(editingPublisher.value) await apiClient.put(`/publishers/${editingPublisher.value._id}`, publisherForm.value)
    else await apiClient.post('/publishers', publisherForm.value)
    showPublisherModal.value=false
    await fetchData()
    alert('Lưu NXB thành công!')
  } catch(err){ console.error(err); alert('Lưu NXB thất bại') }
}
async function deletePublisher(id,name){
  if(!confirm(`Bạn có chắc chắn muốn xóa NXB "${name}" không?`)) return
  try{ await apiClient.delete(`/publishers/${id}`); await fetchData(); alert('Xóa NXB thành công!') }
  catch(err){ console.error(err); alert('Xóa thất bại') }
}
</script>
