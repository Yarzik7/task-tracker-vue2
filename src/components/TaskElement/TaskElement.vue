<template>
  <div class="task">
    <h3 class="task__title">TaskTitle</h3>
    <p class="task__description">
      Lorem ipsum, dolor sit amet consectetur adipisicing elit. Consectetur, atque ut blanditiis voluptate doloremque
      iusto qui perferendis deleniti incidunt impedit? Fuga officia omnis eaque! Mollitia dolor esse ad vero fugiat.
    </p>
    <div class="task__control">
      <tooltip-element :tooltip-text="'Change status'">
        <button type="button" class="task__control-btn">
          <icon-svg :svg-id="'change'" />
        </button>
      </tooltip-element>

      <tooltip-element :tooltip-text="'Edit task'">
        <button type="button" class="task__control-btn">
          <icon-svg :svg-id="'edit'" />
        </button>
      </tooltip-element>

      <tooltip-element :tooltip-text="'Delete task'">
        <button type="button" class="task__control-btn">
          <icon-svg :svg-id="'delete'" />
        </button>
      </tooltip-element>
    </div>
  </div>
</template>
<script>
import IconSvg from '../IconSvg/IconSvg.vue';
import TooltipElement from '../TooltipElement/TooltipElement.vue';

export default {
  name: 'TaskElement',
  components: {
    IconSvg,
    TooltipElement,
  },
};
</script>
<style scoped>
.task {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 8px;
  background-color: #fff;
  border-radius: var(--border-radius);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
.task__title {
  color: var(--secondary-text-color);
}
.task__description {
  color: var(--secondary-text-color);
}
.task__control {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-left: auto;
}
.task__control-btn {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 26px;
  height: 26px;
  padding: 2px;
  border-radius: 50%;
  fill: var(--secondary-text-color);
  transition: fill var(--transition-duration) var(--transition-timing-function);
}

.task__control-btn:hover {
  fill: var(--accent-color);
}
</style>
