<template>
  <div class="tooltip-wrapper">
    <slot></slot>
    <span class="tooltip-text">{{ tooltipText }}</span>
  </div>
</template>
<script>
export default {
  name: 'TooltipElement',
  props: {
    tooltipText: {
      type: String,
      default: '',
    },
  },
};
</script>
<style scoped>
.tooltip-wrapper {
  position: relative;
}
.tooltip-wrapper:hover .tooltip-text {
  transform: translateX(-50%) scale(1);
}
.tooltip-text {
  position: absolute;
  left: 50%;
  bottom: calc(100% + 5px);
  transform: translateX(-50%) scale(0);
  transform-origin: bottom center;

  width: fit-content;
  padding: 8px;
  white-space: nowrap;
  background-color: var(--accent-color);
  border-radius: var(--border-radius);

  transition: transform var(--transition-duration) var(--transition-timing-function);
}
.tooltip-text::after {
  content: '';
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);

  display: block;
  width: 0;
  height: 0;

  border-left: 8px solid transparent;
  border-right: 8px solid transparent;
  border-top: 8px solid var(--accent-color);
}
</style>
