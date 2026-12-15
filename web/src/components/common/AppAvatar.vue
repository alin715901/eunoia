<template>
  <div class="app-avatar" :style="boxStyle">
    <img v-if="isImage && !imgFailed" :src="avatar" :alt="name" @error="imgFailed = true" />
    <span v-else>{{ text }}</span>
  </div>
</template>

<script setup>
import { computed, ref, watch } from 'vue'

const props = defineProps({
  name: { type: String, default: '' },
  avatar: { type: String, default: '' }, // 图片路径（/assets/... 或 http/blob）或空
  size: { type: Number, default: 46 },
  bg: { type: String, default: 'var(--avatar-bg)' },
  color: { type: String, default: 'var(--avatar-fg)' }
})

const isImage = computed(() =>
  !!props.avatar &&
  (props.avatar.startsWith('data:') ||
    props.avatar.startsWith('/assets') ||
    props.avatar.startsWith('http') ||
    props.avatar.startsWith('blob:'))
)
/* 图片加载失败（坏 URL / OSS 私有读 403 / 旧数据失效）时降级显示昵称首字，
   不再暴露「破图小图标 + alt 昵称全文」。avatar 变化时必须重置，否则同一组件
   换新头像后 img 仍被隐藏、无法重新触发加载。 */
const imgFailed = ref(false)
watch(() => props.avatar, () => { imgFailed.value = false })
// 非空且非图片路径时，原样显示（emoji 或文字）；否则取名字首字
const showRaw = computed(() => !isImage.value && !!props.avatar && props.avatar.trim() !== '')
const text = computed(() => showRaw.value ? props.avatar : (props.name || '·').charAt(0))
const boxStyle = computed(() => ({
  width: props.size + 'px',
  height: props.size + 'px',
  background: props.bg,
  color: props.color,
  fontSize: Math.round(props.size * (showRaw.value ? 0.6 : 0.4)) + 'px'
}))
</script>

<style scoped>
.app-avatar {
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  font-weight: 700;
  flex: 0 0 auto;
  box-shadow: var(--shadow);
  user-select: none;
}
.app-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
</style>
