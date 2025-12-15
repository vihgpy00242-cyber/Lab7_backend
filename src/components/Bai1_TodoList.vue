<template>
<div class="col-md-6 p-4 border rounded shadow-lg mx-auto mt-5 bg-white">
    <h3 class="text-center mb-4 text-primary">Quản lý Công việc (Todo List)</h3>

    <div class="card p-3 mb-4 bg-light border-info">
        <div class="d-flex justify-content-between align-items-center">
            <strong>Tổng số công việc:</strong>
            <span class="badge bg-primary rounded-pill">{{ jobs.length }}</span>
        </div>
    </div>

    <form @submit.prevent="addList" class="mb-4 d-flex">
        <input type="text" class="form-control me-2" v-model="newToDo" placeholder="Nhập tên công việc mới..." required>
        <button type="submit" class="btn btn-success" :disabled="!newToDo.trim()">Thêm</button>
    </form>

    <ul class="list-group">
        <li class="list-group-item d-flex justify-content-between align-items-center animate-item" 
            v-for="(job, index) in jobs" :key="index">
            <span :class="{ 'text-muted': job.done }">{{ job.text }}</span>
            
            <div>
                <button class="btn btn-danger btn-sm" @click="removeList(index)">
                    <i class="bi bi-trash"></i> Xóa
                </button>
            </div>
        </li>
        <li v-if="jobs.length === 0" class="list-group-item text-center text-muted">Chưa có công việc nào.</li>
    </ul>
</div>
</template>

<script setup>
import { ref } from 'vue';

const newToDo = ref(''); 
const jobs = ref([
    { text: 'Ăn sáng', done: false }, 
    { text: 'Đi học', done: false }, 
    { text: 'Chơi bóng rổ', done: false }
]); 

const addList = () => {
    if (newToDo.value.trim()) { 
        jobs.value.push({ text: newToDo.value.trim(), done: false }); 
        newToDo.value = ''; 
    }
};

const removeList = (index) => {
    jobs.value.splice(index, 1); 
};
</script>

<style scoped>
/* Yêu cầu thêm icon Bootstrap (hoặc Font Awesome) cho các nút để đẹp hơn */
.animate-item {
    transition: all 0.3s ease-in-out;
}
</style>