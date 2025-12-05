<template>
  <div class="container py-4">
    <h1 class="mb-3">Lợi ích khi sử dụng Nuxt.js</h1>
    <ul class="list-group mb-3">
      <li class="list-group-item">Hỗ trợ SSR và CSR cho hiệu suất tối ưu.</li>
      <li class="list-group-item">Quản lý routing tự động thông qua hệ thống Pages.</li>
      <li class="list-group-item">Tích hợp dễ dàng với Vuex cho quản lý trạng thái.</li>
      <li class="list-group-item">Hỗ trợ SEO tốt hơn nhờ SSR.</li>
      <li class="list-group-item">Quản lý cấu hình đơn giản với các modules có sẵn.</li>
    </ul>
    <div class="d-flex gap-3">
      <NuxtLink to="/">Trở về trang chính</NuxtLink>
      <NuxtLink to="/about">Xem so sánh với Vue.js</NuxtLink>
    </div>
  </div>
</template>
