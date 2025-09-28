<template>
  <svg class="svg-icon">
    <use :xlink:href="`${svgSpritePath}#${svgId}`"></use>
  </svg>
</template>
<script>
import svgSprite from '@/assets/icons/sprite.svg';

export default {
  name: 'IconSvg',
  props: {
    svgId: {
      type: String,
      default: '',
    },
  },
  data: () => {
    return {
      svgSpritePath: svgSprite,
    };
  },
};
</script>
<style scoped>
.svg-icon {
  width: 100%;
  height: 100%;
  fill: inherit;
}
</style>
