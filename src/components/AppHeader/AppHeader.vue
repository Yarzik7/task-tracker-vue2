<template>
  <header class="header">
    <div class="header__container">
      <a href="/" class="logo">TaskTracker</a>
    </div>
  </header>
</template>
<script>
export default {
  name: 'AppHeader',
};
</script>
<style scoped>
.header {
  background-color: var(--accent-color);
}
.header__container {
  padding: 0 30px;
  margin: 0 auto;
}
.logo {
  display: block;
  padding: 20px 0;
}
</style>
