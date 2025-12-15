<template>
    <div id="app" class="container mt-2"> 
        <h1 class="text-center mb-3 text-dark fw-bold">Lab 7: Frontend Tương Tác</h1>

        <ul class="nav nav-tabs nav-fill mb-3 shadow-sm bg-light rounded">
            <li class="nav-item">
                <a class="nav-link text-dark fw-bold" :class="{ 'active bg-primary text-white': currentView === 'bai1' }" @click="currentView = 'bai1'">
                    <i class="bi bi-list-task"></i> Bài 1
                </a>
            </li>
            <li class="nav-item">
                <a class="nav-link text-dark fw-bold" :class="{ 'active bg-primary text-white': currentView === 'bai2' }" @click="currentView = 'bai2'">
                    <i class="bi bi-lock-fill"></i> Bài 2
                </a>
            </li>
            <li class="nav-item">
                <a class="nav-link text-dark fw-bold" :class="{ 'active bg-primary text-white': currentView === 'bai3' }" @click="currentView = 'bai3'">
                    <i class="bi bi-person-plus-fill"></i> Bài 3
                </a>
            </li>
            <li class="nav-item">
                <a class="nav-link text-dark fw-bold" :class="{ 'active bg-primary text-white': currentView === 'bai4' }" @click="currentView = 'bai4'">
                    <i class="bi bi-chat-dots-fill"></i> Bài 4
                </a>
            </li>
        </ul>

        <div class="tab-content">
            <Bai1TodoList v-if="currentView === 'bai1'" />
            <Bai2LoginForm v-else-if="currentView === 'bai2'" />
            <Bai3RegisterForm v-else-if="currentView === 'bai3'" />
            <Bai4 v-else-if="currentView === 'bai4'" />
            <p v-else class="text-center mt-5 text-muted">Chọn một bài tập từ thanh điều hướng để xem giao diện.</p>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue';

const currentView = ref('bai1'); 

// Import các component:
import Bai1TodoList from './components/Bai1_TodoList.vue';
import Bai2LoginForm from './components/Bai2_LoginForm.vue';
import Bai3RegisterForm from './components/Bai3_RegisterForm.vue';
import Bai4 from './components/Bai4.vue'; 
</script>

<style scoped>
.nav-link {
    cursor: pointer; 
    transition: background-color 0.3s, color 0.3s;
}
.tab-content {
    min-height: 550px; 
}
.active {
    border-color: var(--bs-primary) !important;
}
</style>