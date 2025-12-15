<template>
    <div class="mx-auto mt-5 border rounded shadow-lg bg-white" style="max-width: 450px;">
        
        <div v-if="!isLoggedIn" class="p-5">
            <h3 class="text-center mb-4 text-info">Đăng nhập Hệ thống</h3>
            <form @submit.prevent="login">
                <div class="mb-3 mt-3">
                    <label class="form-label fw-bold">Email:</label>
                    <input type="email" class="form-control" v-model="email" placeholder="Nhập email">
                    <div v-if="emailError" class="alert alert-danger p-1 mt-1 small">
                        <i class="bi bi-exclamation-triangle-fill"></i> {{ emailError }}
                    </div>
                </div>
                
                <div class="mb-3">
                    <label class="form-label fw-bold">Mật khẩu: </label>
                    <input type="password" class="form-control" v-model="password" placeholder="Nhập mật khẩu">
                    <div v-if="passwordError" class="alert alert-danger p-1 mt-1 small">
                        <i class="bi bi-exclamation-triangle-fill"></i> {{ passwordError }}
                    </div>
                </div>
                
                <button type="submit" class="btn btn-info w-100 mt-2">Đăng nhập</button>
            </form>
        </div>

        <div v-else class="p-5 text-center bg-success text-white rounded">
            <i class="bi bi-check-circle-fill display-4 mb-3"></i>
            <h3 class="mb-3">Chào mừng, {{ email }}!</h3>
            <p>Bạn đã đăng nhập thành công.</p>
            <button @click="logout" class="btn btn-light mt-3">Đăng xuất</button>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue';

const isLoggedIn = ref(false); 
const email = ref('');
const password = ref('');
const emailError = ref('');
const passwordError = ref('');

const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

const login = () => {
    emailError.value = '';
    passwordError.value = "";

    if (!email.value) {
        emailError.value = 'Email là bắt buộc.';
    } else if (!emailRegex.test(email.value)) {
        emailError.value = 'Vui lòng nhập email hợp lệ.';
    }

    if (!password.value) {
        passwordError.value = 'Mật khẩu là bắt buộc.';
    }

    if (!emailError.value && !passwordError.value) {
        isLoggedIn.value = true;
    }
}

const logout = () => {
    isLoggedIn.value = false; 
    email.value = '';
    password.value = '';
    emailError.value = '';
    passwordError.value = '';
}
</script>