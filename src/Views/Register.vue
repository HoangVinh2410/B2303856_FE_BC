<template>
  <div 
    class="min-h-screen flex items-center justify-center bg-cover bg-center px-4"
    :style="{ backgroundImage: `url('https://images.unsplash.com/photo-1524995997946-a1c2e315a42f?auto=format&fit=crop&w=1170&q=80')` }"
  >
    <!-- Container form mờ -->
    <div class="bg-white/90 backdrop-blur-sm p-8 rounded-2xl shadow-xl w-full max-w-md">
      <h2 class="text-3xl font-extrabold text-center text-gray-900 mb-6">
        Tạo tài khoản mới
      </h2>

      <form @submit.prevent="handleRegister" class="space-y-4">
        <!-- Họ tên -->
        <div>
          <label class="block text-sm font-semibold text-gray-700 mb-1">Họ tên <span class="text-red-500">*</span></label>
          <input v-model="hoLot" type="text" placeholder="Họ lót" class="w-full border border-gray-300 rounded-xl px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-400" />
          <p v-if="errorHoLot" class="text-red-600 text-sm mt-1">{{ errorHoLot }}</p>
        </div>

        <div>
          <input v-model="ten" type="text" placeholder="Tên" class="w-full border border-gray-300 rounded-xl px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-400" />
          <p v-if="errorTen" class="text-red-600 text-sm mt-1">{{ errorTen }}</p>
        </div>

        <!-- Email -->
        <div>
          <label class="block text-sm font-semibold text-gray-700 mb-1">Email <span class="text-red-500">*</span></label>
          <input v-model="email" type="email" placeholder="Ví dụ: ban@example.com" class="w-full border border-gray-300 rounded-xl px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-400" />
          <p v-if="errorEmail" class="text-red-600 text-sm mt-1">{{ errorEmail }}</p>
        </div>

        <!-- Mật khẩu -->
        <div>
          <label class="block text-sm font-semibold text-gray-700 mb-1">Mật khẩu <span class="text-red-500">*</span></label>
          <input v-model="password" type="password" placeholder="Mật khẩu từ 6 ký tự" class="w-full border border-gray-300 rounded-xl px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-400" />
          <p v-if="errorPassword" class="text-red-600 text-sm mt-1">{{ errorPassword }}</p>
        </div>

        <!-- Xác nhận mật khẩu -->
        <div>
          <input v-model="confirm" type="password" placeholder="Xác nhận mật khẩu" class="w-full border border-gray-300 rounded-xl px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-400" />
          <p v-if="errorConfirm" class="text-red-600 text-sm mt-1">{{ errorConfirm }}</p>
        </div>

        <!-- Ngày sinh -->
        <div>
          <input v-model="ngaySinh" type="date" class="w-full border border-gray-300 rounded-xl px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-400" />
        </div>

        <!-- Địa chỉ -->
        <div>
          <input v-model="diaChi" type="text" placeholder="Địa chỉ" class="w-full border border-gray-300 rounded-xl px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-400" />
        </div>

        <button type="submit" class="w-full bg-indigo-600 text-white font-bold py-3 rounded-xl shadow-lg hover:bg-indigo-500 transition transform hover:-translate-y-1">
          Đăng ký
        </button>

        <p v-if="message" :class="message.includes('thành công') ? 'text-green-600' : 'text-red-600'" class="text-center font-medium mt-2">
          {{ message }}
        </p>

        <p class="text-center text-sm text-gray-600 mt-3">
          Đã có tài khoản?
          <router-link to="/auth/login" class="text-indigo-600 font-semibold hover:underline">
            Đăng nhập ngay
          </router-link>
        </p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import apiClient from '../services/apiService'

const hoLot = ref('');
const ten = ref('');
const email = ref('');
const password = ref('');
const confirm = ref('');
const ngaySinh = ref('');
const diaChi = ref('');
const message = ref('');

const errorHoLot = ref('');
const errorTen = ref('');
const errorEmail = ref('');
const errorPassword = ref('');
const errorConfirm = ref('');

const router = useRouter();

const validate = () => {
  errorHoLot.value = '';
  errorTen.value = '';
  errorEmail.value = '';
  errorPassword.value = '';
  errorConfirm.value = '';

  let hasError = false;
  if (!hoLot.value) { errorHoLot.value = 'Vui lòng nhập họ lót.'; hasError = true; }
  if (!ten.value) { errorTen.value = 'Vui lòng nhập tên.'; hasError = true; }
  if (!email.value) { errorEmail.value = 'Vui lòng nhập email.'; hasError = true; }
  else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value)) { errorEmail.value = 'Email không hợp lệ.'; hasError = true; }
  if (!password.value) { errorPassword.value = 'Vui lòng nhập mật khẩu.'; hasError = true; }
  else if (password.value.length < 6) { errorPassword.value = 'Mật khẩu phải từ 6 ký tự.'; hasError = true; }
  if (password.value !== confirm.value) { errorConfirm.value = 'Mật khẩu không khớp.'; hasError = true; }

  return !hasError;
};

const handleRegister = async () => {
  if (!validate()) {
    message.value = 'Vui lòng kiểm tra lại các trường bị lỗi.';
    return;
  }

  message.value = 'Đang xử lý...';
  try {
    // Tạo User
    const userRes = await apiClient.post('/users', {
      hoLot: hoLot.value,
      ten: ten.value,
      ngaySinh: ngaySinh.value,
      diaChi: diaChi.value,
      email: email.value
    });

    const refId = userRes.data._id;

    // Tạo Account
    await apiClient.post('/account/register', {
      email: email.value,
      password: password.value,
      role: 'user',
      refId,
      refModel: 'User'
    });

    message.value = 'Tạo tài khoản thành công 🎉';
    setTimeout(() => router.push('/auth/login'), 2000);
  } catch (err) {
    message.value = err.response?.data?.message || 'Đã có lỗi xảy ra khi đăng ký.';
  }
};
</script>
