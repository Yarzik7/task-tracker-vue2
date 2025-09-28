<template>
  <main class="main">
    <section class="section">
      <div class="container">
        <h1 class="visually-hidden">Todo list page</h1>
        <div class="task-status-boards-wrapper">
          <ul class="task-status-boards-list">
            <li class="task-status-boards-list__item">
              <task-status-board />
            </li>
            <li class="task-status-boards-list__item">
              <task-status-board />
            </li>
            <li class="task-status-boards-list__item">
              <task-status-board />
            </li>
          </ul>
        </div>
      </div>
    </section>
  </main>
</template>
<script>
import TaskStatusBoard from '@/components/TaskStatusBoard/TaskStatusBoard.vue';

export default {
  name: 'AppMain',
  components: {
    TaskStatusBoard,
  },
};
</script>
<style scoped>
.task-status-boards-list {
  display: flex;
  gap: 16px;
  padding-bottom: 10px;
  overflow-x: scroll;
}
.task-status-boards-list__item {
  min-width: 100%;
}
</style>
