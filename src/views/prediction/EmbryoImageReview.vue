<template>
  <article class="image-review" :aria-label="imageLabel">
    <el-card shadow="never" class="day-fields">
      <div class="image-analysis-summary">
        <span>图像形态观察 <strong>{{morphologyLabels[analysis.development_state] || '待确认'}}</strong></span>
        <span>模型建议阶段 <strong>{{topCandidate?.label || '待确认'}}</strong></span>
        <span v-if="topCandidate?.confidence != null">阶段得分 <strong>{{(topCandidate.confidence * 100).toFixed(1)}}%</strong></span>
      </div>
      <div class="stage-choice">
        <label :for="'confirm-stage-' + imageId">医生确认阶段</label>
        <el-select :id="'confirm-stage-' + imageId" :model-value="review.stage" size="small"
                   :disabled="disabled" @change="$emit('change-stage', $event)">
          <el-option v-for="stage in stages" :key="stage" :label="stageLabels[stage]" :value="stage"/>
        </el-select>
      </div>
      <p v-if="analysis.recorded_fields == null" class="hint record-status">原始记录暂不可读取。</p>
      <p v-else-if="review.stage !== day" class="hint record-status">已切换确认阶段。真实值取自拍摄日的原始记录。</p>
      <el-table :data="fields" class="comparison-fields" size="small">
        <el-table-column prop="label" label="字段" min-width="112"/>
        <el-table-column label="真实值" min-width="88">
          <template #default="{row}">
            {{analysis.recorded_fields?.[row.property] ?? (review.stage === day ? '未记录' : '—')}}
          </template>
        </el-table-column>
        <el-table-column label="预测值" min-width="93">
          <template #default="{row}">
            <span v-if="hasValue(row.suggestion)">{{row.suggestion}}</span>
            <span v-else class="hint">{{row.source === 'manual' ? '无字段模型' : '暂无预测'}}</span>
          </template>
        </el-table-column>
        <el-table-column label="医生确认值" min-width="150">
          <template #default="{row}">
            <el-select v-if="!row.numeric && fieldOptions(row).length" :model-value="row.value"
                       :aria-label="row.label" :disabled="disabled" size="small" filterable allow-create default-first-option clearable
                       placeholder="选择或填写" @change="$emit('change-field', row.property, $event)">
              <el-option v-for="option in fieldOptions(row)" :key="option" :label="option" :value="option"/>
            </el-select>
            <el-input v-else :model-value="row.value" :aria-label="row.label" :disabled="disabled" size="small"
                      :placeholder="row.numeric ? (row.integer ? '非负整数' : '碎片比例 0–100') : row.property.startsWith('fd') ? '例如 4AA' : '手动填写'"
                      @input="$emit('change-field', row.property, $event)"/>
            <small v-if="!row.used_by_expectation_model" class="hint field-note">仅供观察</small>
          </template>
        </el-table-column>
      </el-table>
    </el-card>
  </article>
</template>

<script>
import {computed} from 'vue'

const stageLabels = {
  1: 'D1 · 原核观察',
  2: 'D2 · 卵裂观察',
  3: 'D3 · 卵裂 / 致密化观察',
  5: 'D5 · 囊胚观察',
  6: 'D6 · 囊胚观察',
  7: 'D7 · 囊胚观察',
}
const morphologyLabels = {
  oocyte: '卵母细胞形态',
  pronuclear: '原核期形态',
  cleavage: '卵裂期形态',
  compaction: '致密化形态',
  blastocyst: '囊胚形态',
  uncertain: '形态待确认',
}

export default {
  name: 'EmbryoImageReview',
  props: {
    day: {type: Number, required: true},
    pictureNumber: {type: Number, required: true},
    imageId: {type: String, required: true},
    analysis: {type: Object, required: true},
    review: {type: Object, required: true},
    stages: {type: Array, required: true},
    disabled: {type: Boolean, default: false},
  },
  emits: ['change-stage', 'change-field'],
  setup(props) {
    const imageLabel = computed(() => `Day ${props.day} · 图片 ${props.pictureNumber}`)
    const topCandidate = computed(() => props.analysis.stage_candidates?.[0])
    const fields = computed(() => props.review.fieldsByStage[props.review.stage] ?? [])

    function hasValue(value) {
      return value != null && String(value).trim() !== ''
    }
    function fieldOptions(row) {
      const options = row.options ?? []
      return ['sd2_size', 'sd3_size'].includes(row.property) ? [...new Set([...options, '正常'])] : options
    }

    return {imageLabel, topCandidate, fields, stageLabels, morphologyLabels, hasValue, fieldOptions}
  },
}
</script>

<style scoped>
.day-fields {min-width:0; border-radius:10px}
.day-fields :deep(.el-card__body) {padding:8px 10px}
.hint {color:#738195; font-size:13px; line-height:1.5}
.image-analysis-summary {display:flex; flex-wrap:wrap; gap:4px 12px; color:#52647a; font-size:13px}
.image-analysis-summary strong {color:#24354b}
.stage-choice {display:flex; align-items:center; flex-wrap:wrap; gap:8px; margin:6px 0; font-size:13px}
.stage-choice .el-select {width:160px}
.record-status {margin:0 0 4px}
.field-note {display:block; margin-top:2px; font-size:11px}
.comparison-fields .el-select {width:100%}
</style>
