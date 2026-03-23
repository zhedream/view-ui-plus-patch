<template>
  <div style="padding: 20px">
    <h2>DatePicker dateRender Slot 测试</h2>

    <h3>基础用法 - 显示红点标记</h3>
    <DatePicker v-model="value1" multiple placeholder="请选择日期" style="width: 220px" transfer>
      <template #dateRender="{ cell }">
        <em style="position: relative; display: inline-block">
          {{ cell.desc }}
          <i v-if="hasTask(cell.date)" class="red-dot"></i>
        </em>
      </template>
    </DatePicker>
    <p>选中值: {{ value1 }}</p>

    <h3>高亮今天和周末</h3>
    <DatePicker v-model="value2" placeholder="选择日期" style="width: 220px" transfer>
      <template #dateRender="{ cell }">
        <em
          :style="{
            color: getCellColor(cell),
            fontWeight: cell.type === 'today' ? 'bold' : 'normal',
          }"
        >
          {{ cell.desc }}
        </em>
      </template>
    </DatePicker>
    <p>选中值: {{ value2 }}</p>

    <h3>显示额外信息</h3>
    <DatePicker v-model="value3" type="date" placeholder="选择日期" style="width: 220px" transfer>
      <template #dateRender="{ cell }">
        <div style="position: relative; height: 100%; width: 100%">
          <div>{{ cell.desc }}</div>
          <div
            v-if="cell.type !== 'prevMonth' && cell.type !== 'nextMonth'"
            style="font-size: 10px; line-height: 1"
          >
            <span
              v-if="cell.date.getDay() === 0 || cell.date.getDay() === 6"
              style="color: #ff4d4f"
            >
              休
            </span>
            <span v-else style="color: #52c41a">班</span>
          </div>
        </div>
      </template>
    </DatePicker>
    <p>选中值: {{ value3 }}</p>

    <h3>普通用法（无自定义渲染）</h3>
    <DatePicker v-model="value4" multiple placeholder="普通用法" style="width: 220px" />
    <p>选中值: {{ value4 }}</p>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { DatePicker } from 'view-ui-plus'

// 有任务的日期集合
const taskDays = new Set(['2026-03-15', '2026-03-20', '2026-03-25'])

const value1 = ref<string[]>([])
const value2 = ref('')
const value3 = ref('')
const value4 = ref<string[]>([])

// 判断日期是否有任务
function hasTask(date: Date): boolean {
  const dateStr = formatDate(date)
  return taskDays.has(dateStr)
}

// 根据 cell 类型返回颜色
function getCellColor(cell: { type: string; date: Date }): string {
  if (cell.type === 'today') {
    return '#1890ff'
  }
  // 周末
  const day = cell.date?.getDay?.()
  if (day === 0 || day === 6) {
    return '#ff4d4f'
  }
  return ''
}

// 格式化日期为 YYYY-MM-DD
function formatDate(date: Date): string {
  const year = date.getFullYear()
  const month = String(date.getMonth() + 1).padStart(2, '0')
  const day = String(date.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}
</script>

<style scoped>
/* 红点标记样式 */
.red-dot {
  display: block;
  background: #ff4d4f;
  border-radius: 50%;
  width: 6px;
  height: 6px;
  position: absolute;
  top: -2px;
  right: 2px;
}

h2 {
  margin-bottom: 20px;
}

h3 {
  margin-top: 20px;
  margin-bottom: 10px;
  color: #333;
}

p {
  margin: 10px 0 20px;
  color: #666;
}
</style>
