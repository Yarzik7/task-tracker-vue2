<template>
  <div id="app">
    <app-header />
    <app-main />
  </div>
</template>

<script>
import AppHeader from '@/components/AppHeader/AppHeader.vue';
import AppMain from '@/components/Main/AppMain.vue';

export default {
  components: {
    AppHeader,
    AppMain,
  },
};
</script>

<style></style>
