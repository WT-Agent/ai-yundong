<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  {
    "text": "用户 138****2211 完成了居家 30 天减脂 5 斤训练与食谱计划"
  },
  {
    "text": "用户 189****9900 获得了健身房 PPL 推拉腿三分化增肌表格"
  },
  {
    "text": "用户 131****4455 完成了改善圆肩驼背 10 分钟弹力带训练"
  },
  {
    "text": "用户 156****7788 生成了突破减脂平台期碳水循环饮食法"
  },
  {
    "text": "图解深蹲膝盖内扣纠正与臀大肌发力 SOP"
  }
]);
</script>
