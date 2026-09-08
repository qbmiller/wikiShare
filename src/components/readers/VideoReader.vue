<script setup lang="ts">
import type { SharedFile } from '@/types'

defineProps<{
  contentUrl: string
  file: SharedFile
}>()
</script>

<template>
  <section class="reader-format video-reader">
    <video class="video-player" controls preload="metadata" :src="contentUrl">
      当前浏览器不支持 MP4 视频播放。
    </video>
    <p class="reader-note">推荐使用 H.264 视频和 AAC 音频编码。</p>
  </section>
</template>
