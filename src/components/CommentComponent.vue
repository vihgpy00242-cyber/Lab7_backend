<template>
    <div class="col-sm-12 p-2">
        <h4>Bình luận bài viết</h4>
        
        <div class="card mb-3">
            <img src="../assets/anh1.jpg" alt="Hình ảnh" class="card-img-top" /> 
            <div class="card-body">
                <h5 class="card-title text-success">8 loại rau củ quả giàu canxi</h5>
                <p class="card-text small text-muted">
                    Canxi là khoáng chất cần thiết đối với cơ thể người.
                    Có nhiều cách để bổ sung canxi, trong đó bổ sung qua đường ăn uống là cách tốt nhất.
                    Có 8 loại rau củ giàu canxi...
                </p>
            </div>
        </div>

        <form @submit.prevent="submitComment">
            <div class="mt-3">
                <textarea id="commentText" rows="3" class="form-control" v-model="commentText"
                    placeholder="Nhập bình luận của bạn"></textarea>
            </div>
            <button type="submit" class="btn btn-success mt-2">Gửi bình luận</button>
        </form>

        <div v-if="comments.length" class="mt-3">
            <h5 class="text-primary">Danh sách các bình luận: </h5>
            <ul class="list-group">
                <li class="list-group-item" v-for="(comment, index) in comments" :key="index">
                    <p class="mb-0">
                        <strong>{{ comment.name }}</strong>: {{ comment.text }}
                    </p>
                </li>
            </ul>
        </div>
    </div>
</template>

<script setup>
import { ref } from 'vue';

// Khai báo props để nhận tên người dùng đã đăng nhập từ component cha
const props = defineProps(['username']); 

const commentText = ref('');
// Mảng chứa các bình luận đã gửi
const comments = ref([]);

// Xử lý gửi bình luận
function submitComment() {
    if (commentText.value) {
        // Thêm bình luận mới vào mảng comments
        comments.value.push({
            name: props.username, // Sử dụng tên từ props
            text: commentText.value
        });
        // Xóa dữ liệu trong form sau khi gửi
        commentText.value = '';
    }
}
</script>