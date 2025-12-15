<template>
<div class="mx-auto mt-5 border rounded shadow-lg bg-white" style="max-width: 900px;">
    <div class="row g-0">
        
        <div class="p-4 col-md-6 border-end">
            <h3 class="mb-4 text-primary">Form Đăng Ký</h3>
            <form @submit.prevent="register">
                <div class="mb-3">
                    <label class="form-label fw-bold">Họ tên:</label>
                    <input type="text" class="form-control" v-model="user.fullName" placeholder="Tên của bạn">
                </div>

                <div class="row">
                    <div class="col-md-6 mb-3">
                        <label class="form-label fw-bold">Email:</label>
                        <input type="email" class="form-control" v-model="user.email" placeholder="email@example.com">
                    </div>
                    <div class="col-md-6 mb-3">
                        <label class="form-label fw-bold">Mật khẩu:</label>
                        <input type="password" class="form-control" v-model="user.password" placeholder="***">
                    </div>
                </div>

                <div class="row">
                    <div class="col-md-6 mb-3">
                        <label class="form-label fw-bold">Ngày sinh:</label>
                        <input type="date" class="form-control" v-model="user.birthDate">
                    </div>
                    <div class="col-md-6 mb-3">
                        <label class="form-label fw-bold d-block">Giới tính:</label>
                        <div class="pt-2">
                            <div class="form-check form-check-inline">
                                <input class="form-check-input" type="radio" id="male" value="Nam" v-model="user.gender">
                                <label class="form-check-label" for="male">Nam</label>
                            </div>
                            <div class="form-check form-check-inline">
                                <input class="form-check-input" type="radio" id="female" value="Nữ" v-model="user.gender">
                                <label class="form-check-label" for="female">Nữ</label>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="mb-3">
                    <label class="form-label fw-bold">Ngôn ngữ:</label><br>
                    <div class="form-check form-check-inline">
                        <input class="form-check-input" type="checkbox" id="vietnamese" value="Tiếng Việt" v-model="user.languages">
                        <label class="form-check-label" for="vietnamese">Tiếng Việt</label>
                    </div>
                    <div class="form-check form-check-inline">
                        <input class="form-check-input" type="checkbox" id="english" value="Tiếng Anh" v-model="user.languages">
                        <label class="form-check-label" for="english">Tiếng Anh</label>
                    </div>
                    <div class="form-check form-check-inline">
                        <input class="form-check-input" type="checkbox" id="japanese" value="Tiếng Nhật" v-model="user.languages">
                        <label class="form-check-label" for="japanese">Tiếng Nhật</label>
                    </div>
                </div>
                
                <button type="submit" class="btn btn-primary mt-3 w-100">Đăng ký</button>
            </form>
        </div>

        <div class="p-4 col-md-6 bg-light">
            <h3 class="mb-4 text-success">Thông tin đã đăng ký:</h3>
            <p><strong>Họ tên:</strong> <span class="text-info">{{ user.fullName || '...' }}</span></p>
            <p><strong>Email:</strong> <span class="text-info">{{ user.email || '...' }}</span></p>
            <p><strong>Ngày sinh:</strong> <span class="text-info">{{ user.birthDate || '...' }}</span></p>
            <p><strong>Giới tính:</strong> <span class="text-info">{{ user.gender || '...' }}</span></p>
            <p><strong>Ngôn ngữ:</strong> <span class="text-info">{{ user.languages.join(', ') || '...' }}</span></p>
        </div>
    </div>
</div>
</template>

<script setup>
import { ref } from 'vue';

const user = ref({
    fullName: '',
    email: '',
    password: '',
    birthDate: '',
    gender: 'Nam', 
    languages: [], 
});

const register = () => {
    console.log('Thông tin người dùng đã được đăng ký:', user.value);
    alert(`Đăng ký thành công cho: ${user.value.fullName}`);
};
</script>