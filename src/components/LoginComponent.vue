<template>
    <div class="m-5 col-sm-12 card p-4 mx-auto">
        <h4 class="text-center text-primary">Đăng Nhập</h4>
        <form @submit.prevent="handleLogin">
            <div class="mb-3">
                <label for="username" class="form-label">Tên đăng nhập: </label>
                <input type="text" class="form-control" id="username" v-model="username"
                    placeholder="Nhập tên đăng nhập" />
            </div>
            <div class="mb-3">
                <label for="password" class="form-label">Mật khẩu: </label>
                <input type="password" class="form-control" id="password" v-model="password"
                    placeholder="Nhập mật khẩu" />
            </div>
            <button type="submit" class="btn btn-primary w-100">Đăng nhập</button>
        </form>
    </div>
</template>

<script setup>
import { ref } from 'vue';

// Khai báo biến lưu dữ liệu form đăng nhập
const username = ref('');
const password = ref('');

// Khai báo sự kiện 'loggedIn' để giao tiếp với component cha
const emit = defineEmits(['loggedIn']);

// Hàm xử lý đăng nhập
function handleLogin() {
    if (username.value && password.value) {
        // Phát sự kiện 'loggedIn' và truyền tên người dùng lên component cha
        emit('loggedIn', username.value);
    }
}
</script>