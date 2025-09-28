<template>
  <div class="task-status-board">
    <h2 class="task-status-board__title">Title</h2>
    <ul class="task-list">
      <li class="task-list__item">
        <task-element />
      </li>
      <li class="task-list__item">
        <task-element />
      </li>
      <li class="task-list__item">
        <task-element />
      </li>
    </ul>
    <button type="button" class="task-status-board__add-task-btn">Add task</button>
  </div>
</template>
<script>
import TaskElement from '@/components/TaskElement/TaskElement.vue';

export default {
  name: 'TaskStatusBoard',
  components: {
    TaskElement,
  },
};
</script>
<style scoped>
.task-status-board {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 10px;
  background-color: gray;
  border-radius: var(--border-radius);
}
.task-status-board__title {
  text-align: center;
}

.task-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.task-status-board__add-task-btn {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 50px;

  border-radius: var(--border-radius);
  background-color: var(--accent-color);
}
</style>
