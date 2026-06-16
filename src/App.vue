<script setup lang="ts">
import { computed, ref } from "vue";

const project = {
  "id": "hxwin-61710",
  "port": 61710,
  "framework": "vue",
  "title": "建筑声学测量记录",
  "subtitle": "RT60、背景噪声、倍频程数据与空间目标范围提示。",
  "stack": "Vue3 + Vite + TypeScript",
  "accent": "#6f4d8b",
  "filters": [
    "全部",
    "教室",
    "录音棚",
    "会议室",
    "超标"
  ],
  "metrics": [
    [
      "测量房间",
      "9间"
    ],
    [
      "平均RT60",
      "0.72s"
    ],
    [
      "超目标频段",
      "5个"
    ],
    [
      "摘要待导出",
      "3份"
    ]
  ],
  "fields": [
    "房间",
    "体积",
    "频段",
    "RT60",
    "背景噪声",
    "目标范围"
  ],
  "records": [
    [
      "录音棚A",
      "86m3",
      "500Hz",
      "0.34s",
      "24dBA",
      "达标"
    ],
    [
      "会议室B",
      "140m3",
      "1kHz",
      "0.82s",
      "31dBA",
      "偏长"
    ],
    [
      "教室C",
      "220m3",
      "2kHz",
      "1.12s",
      "36dBA",
      "超标"
    ]
  ],
  "details": [
    [
      "倍频程",
      "125Hz到4kHz分频段记录RT60，表格与柱状图同步。"
    ],
    [
      "空间类型",
      "教室、录音棚、会议室分别使用不同目标范围。"
    ],
    [
      "测量摘要",
      "生成一页现场可读的房间声学结果摘要。"
    ]
  ],
  "chart": [
    35,
    62,
    78,
    54,
    44
  ],
  "form": [
    "房间名称",
    "空间类型",
    "频段",
    "RT60"
  ]
} as const;
const filter = ref<string>(project.filters[0]);
const selected = ref(0);
const visibleRecords = computed(() => {
  if (filter.value === project.filters[0]) return project.records;
  return project.records.filter((row) => row.join(" ").includes(filter.value));
});
const rows = computed(() => visibleRecords.value.length ? visibleRecords.value : project.records);
</script>

<template>
  <main class="app-shell" :style="{ '--accent': project.accent }">
    <header class="topbar">
      <div>
        <p class="eyebrow">{{ project.stack }}</p>
        <h1>{{ project.title }}</h1>
        <p class="subtitle">{{ project.subtitle }}</p>
      </div>
      <div class="port-card">
        <span>本地开发端口</span>
        <strong>{{ project.port }}</strong>
        <span>{{ project.id }}</span>
      </div>
    </header>

    <section class="workspace">
      <div>
        <div class="metric-grid">
          <article class="metric" v-for="item in project.metrics" :key="item[0]">
            <span>{{ item[0] }}</span>
            <strong>{{ item[1] }}</strong>
          </article>
        </div>

        <section class="panel">
          <h2>专业记录列表</h2>
          <div class="filters">
            <button v-for="item in project.filters" :key="item" :class="['chip', { active: filter === item }]" @click="filter = item">
              {{ item }}
            </button>
          </div>
          <table class="data-table">
            <thead>
              <tr><th v-for="field in project.fields" :key="field">{{ field }}</th></tr>
            </thead>
            <tbody>
              <tr v-for="(row, index) in rows" :key="row.join('-')" :class="{ selected: selected === index }" @click="selected = index">
                <td v-for="cell in row" :key="cell">{{ cell }}</td>
              </tr>
            </tbody>
          </table>
        </section>

        <section class="panel">
          <h2>指标趋势</h2>
          <div class="chart" aria-label="指标趋势图">
            <div class="bar" v-for="(value, index) in project.chart" :key="index" :style="{ height: value + '%' }">
              <span>{{ value }}</span>
            </div>
          </div>
          <p class="mini-note">图表使用前端mock数据展示关键指标变化，适合作为后续接口联调的UI骨架。</p>
        </section>
      </div>

      <aside>
        <section class="panel">
          <h2>详情工作区</h2>
          <div class="detail-list">
            <div class="detail-item" v-for="item in project.details" :key="item[0]">
              <strong>{{ item[0] }}</strong>
              <p>{{ item[1] }}</p>
            </div>
          </div>
        </section>

        <section class="panel">
          <h2>快速录入</h2>
          <div class="form-grid">
            <label v-for="field in project.form" :key="field">{{ field }}<input :placeholder="'填写' + field" /></label>
            <textarea placeholder="补充专业备注"></textarea>
          </div>
          <div class="actions">
            <button class="primary">保存记录</button>
            <button class="secondary">导出JSON</button>
          </div>
        </section>
      </aside>
    </section>
  </main>
</template>
