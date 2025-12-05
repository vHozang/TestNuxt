<template>
  <div>
    <nav class="navbar navbar-expand navbar-light bg-light mb-4">
      <div class="container">
        <NuxtLink to="/" class="navbar-brand fw-semibold">Nuxt Demo</NuxtLink>
        <div class="navbar-nav gap-2">
          <NuxtLink to="/" class="nav-link">Trang chủ</NuxtLink>
          <NuxtLink to="/about" class="nav-link">So sánh</NuxtLink>
          <NuxtLink to="/benefits" class="nav-link">Lợi ích</NuxtLink>
        </div>
      </div>
    </nav>
    <NuxtPage />
  </div>
</template>
