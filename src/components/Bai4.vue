<template>
    <div class="p-4 border rounded shadow-sm mx-auto mt-4 bg-white" style="max-width: 600px;">
        <h3 class="text-center mb-4 text-info">Bài 4: Ứng dụng Bình luận (Giao tiếp Component)</h3>
        
        <div v-if="!isLoggedIn" class="text-center">
            <h4 class="mb-3 text-muted">Vui lòng Đăng nhập để bình luận</h4>
            <LoginComponent @loggedIn="handleLoginSuccess" />
        </div>
        
        <div v-else>
            <CommentComponent :username="loggedInUser" />
            
            <div class="mt-4 text-center">
                <button @click="logout" class="btn btn-warning btn-sm">
                    <i class="bi bi-box-arrow-right"></i> Đăng xuất
                </button>
            </div>
        </div>
        
    </div>
</template>

<script setup>
import { ref } from 'vue';

// Import các component con. Đảm bảo đúng đường dẫn: './' nếu chúng cùng thư mục
import LoginComponent from './LoginComponent.vue';
import CommentComponent from './CommentComponent.vue';

// Quản lý trạng thái đăng nhập và tên người dùng
const isLoggedIn = ref(false); 
const loggedInUser = ref(''); 

// Xử lý khi người dùng đăng nhập thành công (nhận username từ emit)
function handleLoginSuccess(username) {
    loggedInUser.value = username;
    isLoggedIn.value = true;     
}

// Xử lý đăng xuất (reset trạng thái)
function logout() {
    isLoggedIn.value = false;
    loggedInUser.value = '';
}
</script>