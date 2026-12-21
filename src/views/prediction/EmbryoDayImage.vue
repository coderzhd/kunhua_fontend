<template>
  <figure class="day-picture">
    <figcaption>Day {{day}} <span>图片 {{number}}</span></figcaption>
    <div class="day-picture-frame">
      <img v-if="image?.blobUrl" :src="image.blobUrl" :alt="`Day ${day} · 图片 ${number}`"/>
      <span v-else>{{loading ? '加载中…' : image ? '图片加载失败' : '暂无图片'}}</span>
    </div>
  </figure>
</template>

<script>
export default {
  name: 'EmbryoDayImage',
  props: {
    day: {type: Number, required: true},
    number: {type: Number, required: true},
    image: {type: Object, default: null},
    loading: {type: Boolean, default: false},
  },
}
</script>

<style scoped>
.day-picture {margin:0; width:100%; max-width:var(--picture-size); min-width:0}
figcaption {display:flex; align-items:baseline; gap:6px; margin-bottom:4px; font-weight:600; white-space:nowrap}
figcaption span {color:#738195; font-size:13px; font-weight:400}
.day-picture-frame {display:grid; place-items:center; aspect-ratio:1; overflow:hidden; border-radius:8px; background:#f4f7fb; color:#738195; font-size:13px; text-align:center}
img {display:block; width:100%; height:100%; object-fit:contain}
</style>
