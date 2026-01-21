<template>
  <div class="app-container">
    <!-- 導航列 -->
    <nav class="navbar navbar-expand-lg navbar-light bg-light shadow-sm">
      <div class="container">
        <a class="navbar-brand fw-bold" href="#">My Vue App</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav ms-auto">
            <li class="nav-item">
              <a class="nav-link active" href="#">首頁</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">關於</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">聯絡</a>
            </li>
          </ul>
        </div>
      </div>
    </nav>

    <!-- 主要內容 -->
    <div class="container mt-5">
      <div class="row">
        <div class="col-lg-8 mx-auto">
          <div class="text-center mb-5">
            <h1 class="display-4 fw-bold text-primary mb-3">
              歡迎使用 Vue 3 + Vite + Bootstrap
            </h1>
            <p class="lead text-muted">
              這是一個使用 Google Sans 字型的現代化專案模板
            </p>
          </div>

          <!-- 卡片示範 -->
          <div class="row g-4 mb-5">
            <div class="col-md-4" v-for="card in cards" :key="card.id">
              <div class="card h-100 shadow-sm">
                <div class="card-body">
                  <div class="mb-3">
                    <span class="badge bg-primary">{{ card.badge }}</span>
                  </div>
                  <h5 class="card-title fw-bold">{{ card.title }}</h5>
                  <p class="card-text text-muted">{{ card.description }}</p>
                </div>
              </div>
            </div>
          </div>

          <!-- 按鈕示範 -->
          <div class="text-center mb-5">
            <h3 class="mb-4">Bootstrap 元件示範</h3>
            <div class="d-flex gap-2 justify-content-center flex-wrap">
              <button class="btn btn-primary">Primary</button>
              <button class="btn btn-secondary">Secondary</button>
              <button class="btn btn-success">Success</button>
              <button class="btn btn-danger">Danger</button>
              <button class="btn btn-warning">Warning</button>
              <button class="btn btn-info">Info</button>
            </div>
          </div>

          <!-- 表單示範 -->
          <div class="card shadow-sm mb-5">
            <div class="card-body">
              <h4 class="card-title fw-bold mb-4">聯絡表單</h4>
              <form @submit.prevent="handleSubmit">
                <div class="mb-3">
                  <label for="name" class="form-label">姓名</label>
                  <input type="text" class="form-control" id="name" v-model="formData.name" placeholder="請輸入您的姓名">
                </div>
                <div class="mb-3">
                  <label for="email" class="form-label">Email</label>
                  <input type="email" class="form-control" id="email" v-model="formData.email" placeholder="name@example.com">
                </div>
                <div class="mb-3">
                  <label for="message" class="form-label">訊息</label>
                  <textarea class="form-control" id="message" rows="3" v-model="formData. message" placeholder="請輸入您的訊息"></textarea>
                </div>
                <button type="submit" class="btn btn-primary">送出</button>
              </form>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 頁尾 -->
    <footer class="bg-light py-4 mt-5">
      <div class="container text-center">
        <p class="text-muted mb-0">&copy; 2026 My Vue App. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const cards = ref([
  {
    id: 1,
    badge: 'Vue 3',
    title: 'Composition API',
    description: '使用最新的 Vue 3 Composition API 開發'
  },
  {
    id: 2,
    badge: 'Vite',
    title: '極速建置',
    description:  '利用 Vite 提供快速的開發體驗'
  },
  {
    id: 3,
    badge: 'Bootstrap 5',
    title: '響應式設計',
    description: '使用 Bootstrap 5 建立美觀的介面'
  }
])

const formData = ref({
  name: '',
  email: '',
  message: ''
})

const handleSubmit = () => {
  console.log('表單資料:', formData.value)
  alert('表單已送出！請查看控制台。')
}
</script>

<style scoped>
.navbar-brand {
  font-size: 1.5rem;
}

.card {
  transition: transform 0.2s;
}

.card:hover {
  transform: translateY(-5px);
}
</style>