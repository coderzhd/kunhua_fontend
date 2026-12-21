<template>
  <el-card shadow="never" class="expectation-card">
    <template #header><span class="expectation-title">{{result.target}}</span></template>
    <div class="expectation-metrics">
      <div v-for="(value, key) in result.metrics" :key="key" class="expectation-metric">
        <span>{{metricLabels[key]}}</span>
        <strong>{{percent(value)}}</strong>
      </div>
    </div>
    <p v-if="result.stages_used?.length" class="input-note">
      已使用阶段 {{result.stages_used.map(stage => 'D' + stage).join('、')}}
    </p>
    <p class="input-note">{{result.input_note}}</p>
    <details>
      <summary>本次使用的参数</summary>
      <dl class="input-parameters">
        <div v-for="(value, key) in result.properties_used" :key="key">
          <dt>{{fieldLabels[key] ?? key}}</dt><dd>{{value}}</dd>
        </div>
      </dl>
    </details>
  </el-card>
</template>

<script>
const metricLabels = {
  blastocyst_formation_rate: '囊胚形成期望',
  quality_blastocyst_rate: '优质囊胚期望',
  clinical_pregnancy_expectancy: '鲜胚临床妊娠期望',
  frozen_clinical_pregnancy_expectancy: '冻胚临床妊娠期望',
  pregnancy_success_rate: '妊娠成功率',
}

export default {
  name: 'GroupExpectationResult',
  props: {
    result: {type: Object, required: true},
    fieldLabels: {type: Object, required: true},
  },
  setup() {
    function percent(value) {
      return value != null && Number.isFinite(Number(value)) ? (Number(value) * 100).toFixed(1) + '%' : '—'
    }
    return {metricLabels, percent}
  },
}
</script>

<style scoped>
.expectation-card {margin-top:8px; border-color:#e3eae6; border-radius:10px}
.expectation-card :deep(.el-card__header) {padding:8px 12px}
.expectation-card :deep(.el-card__body) {padding:10px 12px}
.expectation-title {font-size:16px; font-weight:600; color:#35443e}
.expectation-metrics {display:grid; grid-template-columns:repeat(auto-fit, minmax(min(100%,160px),1fr)); gap:8px}
.expectation-metric {display:grid; gap:4px; padding:8px 10px; border-radius:8px; background:#f2f6f3; color:#52655a; font-size:14px}
.expectation-metric strong {color:#346453; font-size:24px; font-variant-numeric:tabular-nums}
.input-note {margin:5px 0; color:#5f6e65; font-size:13px; line-height:1.5}
details {margin-top:8px; color:#52655a; font-size:13px}
summary {cursor:pointer}
.input-parameters {display:flex; flex-wrap:wrap; gap:8px; margin:8px 0 0}
.input-parameters div {display:flex; gap:6px; padding:5px 8px; background:#f2f6f3; border-radius:6px}
.input-parameters dd {margin:0; font-weight:600}
</style>
