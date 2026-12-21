<template>
  <main class="image-prediction">
    <header class="page-heading">
      <h2>图像数据预测</h2>
    </header>

    <el-card shadow="never" class="section-card selection-card">
      <div class="filter-bar">
        <label for="image-case-date">病例日期</label>
        <el-select id="image-case-date" v-model="date" filterable clearable placeholder="请选择日期" @change="loadPatients">
          <el-option v-for="d in dates" :key="d.date" :value="d.date" :label="d.date"/>
        </el-select>
        <el-input v-model="search" clearable :disabled="!date" placeholder="搜索病例编号、取卵周期或图片库编号" class="search"/>
        <el-button :loading="loadingDates" @click="loadDates">刷新日期</el-button>
      </div>
      <p class="hint">病例日期取自病例编号中的日期。</p>
      <el-table v-if="date" :data="filteredPatients" v-loading="loadingPatients" row-key="key" size="small"
                :current-row-key="currentPatient?.key" highlight-current-row @row-click="choosePatient"
                :empty-text="loadingPatients ? '正在加载患者…' : search.trim() ? '没有符合搜索条件的患者' : '该日期暂无患者'">
        <el-table-column label="病例编号" min-width="135">
          <template #default="{row}">
            <el-button link type="primary" @click.stop="choosePatient(row)">{{displayValue(row.patient_id)}}</el-button>
          </template>
        </el-table-column>
        <el-table-column prop="cycle_id" label="取卵周期" min-width="110"/>
        <el-table-column prop="archive_case" label="图片库编号" min-width="130"/>
        <el-table-column label="基础信息" width="110">
          <template #default="{row}">
            <el-tag :type="row.patient_db_id ? 'success' : 'warning'" size="small">
              {{row.patient_db_id ? '已匹配' : '未匹配'}}
            </el-tag>
          </template>
        </el-table-column>
      </el-table>
      <el-empty v-else description="请选择病例日期查看患者" :image-size="52"/>
    </el-card>

    <template v-if="currentPatient">
      <el-card shadow="never" class="section-card patient-card">
        <template #header>患者基础信息</template>
        <el-descriptions :column="3" border size="small" class="patient-identifiers">
          <el-descriptions-item label="病例编号">{{currentPatient.patient_id}}</el-descriptions-item>
          <el-descriptions-item label="取卵周期">{{currentPatient.cycle_id}}</el-descriptions-item>
          <el-descriptions-item label="图片库编号">{{currentPatient.archive_case}}</el-descriptions-item>
        </el-descriptions>
        <el-descriptions :column="4" border size="small">
          <el-descriptions-item v-for="field in patientFields" :key="field.key" :label="field.label">
            {{displayValue(patientInfo?.[field.key])}}
          </el-descriptions-item>
        </el-descriptions>
      </el-card>
      <el-alert v-if="!currentPatient.patient_db_id" title="图像可分析；尚未匹配系统患者基础信息，暂不能计算期望。" type="warning" :closable="false" class="patient-warning"/>

      <section class="image-sequence well-gallery" aria-labelledby="well-gallery-title">
        <h3 id="well-gallery-title">Well 发育图</h3>
        <p class="hint">勾选一个 Well 后分析。Day 表示图片拍摄日。</p>
        <div :key="currentPatient.key" class="well-gallery-grid" role="group" aria-label="选择要分析的 Well" tabindex="0">
          <div v-for="well in wellPreviews" :key="well.well"
               class="well-preview" :class="{'well-preview--selected': selectedWell === well.well}">
            <div class="well-preview-heading">
              <el-checkbox :model-value="selectedWell === well.well" @change="selectWell(well.well, $event)">
                {{well.well}}
              </el-checkbox>
              <el-button v-if="well.loadError" link type="primary" size="small"
                         :aria-label="`重试加载 ${well.well} 的图片`" @click="loadWellImages(well)">重试</el-button>
            </div>
            <div class="well-preview-images">
              <EmbryoDayImage v-for="picture in well.pictures" :key="picture.day" :day="picture.day"
                              :number="picture.number" :image="picture.image" :loading="well.loading"/>
            </div>
          </div>
        </div>
        <div class="group-actions">
          <el-button class="group-analyze" type="primary" :loading="analyzingWell"
                     :disabled="!canAnalyzeWell" @click="analyzeSelectedWell">
            分析本组图片
          </el-button>
          <span v-if="selectedWell" class="hint" role="status">已选 {{selectedWell}}</span>
        </div>
      </section>

      <section v-if="reviewStarted" ref="wellReview" tabindex="-1" class="well-review" :aria-label="selectedWell + ' 分析结果'">
        <h3>{{selectedWell}} 分析结果</h3>
        <section v-for="group in dayGroups" :key="group.heading" class="image-sequence">
          <h3>{{group.heading}}</h3>
          <div class="group-images">
            <div v-for="picture in group.pictures" :key="picture.day" class="group-image-row">
              <EmbryoDayImage :day="picture.day" :number="picture.number" :image="picture.image"/>
              <div class="group-image-result">
                <EmbryoImageReview v-if="picture.analysis" :day="picture.day" :picture-number="picture.number"
                                   :image-id="picture.image.image_id" :analysis="picture.analysis" :review="picture.review"
                                   :stages="group.stages" :disabled="group.prediction?.status === 'loading'"
                                   @change-stage="changeReviewStage(group, picture, $event)"
                                   @change-field="(property, value) => changeReviewField(group, picture, property, value)"/>
                <p v-else class="hint comparison-status" role="status">
                  {{picture.failed ? '分析失败，可在图册下方重试' : picture.image?.blobUrl ? '待分析' : '暂无可分析的图片'}}
                </p>
              </div>
            </div>
          </div>
          <div class="group-actions">
            <el-button v-if="group.pictures.some(picture => picture.review)" class="group-submit" type="success"
                       :loading="group.prediction?.status === 'loading'"
                       :disabled="!current?.patient_db_id || !group.hasConfirmedFields || analyzingWell"
                       @click="submitGroup(group)">
              提交
            </el-button>
          </div>
          <p v-if="group.prediction?.message" class="group-submit-status" role="status">{{group.prediction.message}}</p>
          <section v-if="group.prediction?.result" :id="group.id + '-expectation'" class="group-expectation"
                   tabindex="-1" :aria-label="group.heading + ' 期望'">
            <GroupExpectationResult :result="group.prediction.result" :field-labels="group.prediction.fieldLabels"/>
          </section>
        </section>
      </section>
    </template>
  </main>
</template>

<script>
import {computed, nextTick, onBeforeUnmount, onMounted, ref} from 'vue'
import {ElMessage} from 'element-plus'
import request from '../../utils/request'
import EmbryoDayImage from './EmbryoDayImage.vue'
import EmbryoImageReview from './EmbryoImageReview.vue'
import GroupExpectationResult from './GroupExpectationResult.vue'

export default {
  name: 'ImageDataPrediction',
  components: {EmbryoDayImage, EmbryoImageReview, GroupExpectationResult},
  setup() {
    const dates=ref([]), date=ref(''), search=ref(''), embryos=ref([])
    const currentPatient=ref(null), selectedWell=ref(null), wellReview=ref(null)
    const loadingDates=ref(false), loadingPatients=ref(false)
    const analyses = ref(new Map()), failedAnalyses = ref(new Set()), analyzingWell = ref(false)
    const reviews = ref(new Map()), groupPredictions = ref(new Map())
    const wellImages = ref(new Map())
    let contextVersion=0, dateVersion=0, datesVersion=0
    let galleryController
    const blobUrls=new Set()
    const dayGroupDefinitions = [
      {id: 'day-1-3', heading: 'Day 1–3', pictures: [{day: 1, number: 1}, {day: 2, number: 2}, {day: 3, number: 3}]},
      {id: 'day-5-7', heading: 'Day 5–7', pictures: [{day: 5, number: 4}, {day: 6, number: 5}, {day: 7, number: 6}]},
    ]
    const picturesByDay = dayGroupDefinitions.flatMap(group => group.pictures)
    const current = computed(() => currentPatient.value?.imageGroups.find(well => well.well === selectedWell.value))
    const patientInfo = computed(() => (current.value ?? currentPatient.value?.imageGroups[0])?.patient_info)
    const orderedWells = computed(() => [...(currentPatient.value?.imageGroups ?? [])]
      .sort((a, b) => a.well.localeCompare(b.well, 'en', {numeric: true})))
    const selectedWellImages = computed(() => wellImages.value.get(selectedWell.value))
    const reviewStarted = computed(() => analyzingWell.value || analyses.value.size > 0 || failedAnalyses.value.size > 0)
    const canAnalyzeWell = computed(() => !analyzingWell.value && !selectedWellImages.value?.loading &&
      ![...groupPredictions.value.values()].some(prediction => prediction.status === 'loading') &&
      picturesByDay.some(picture => selectedWellImages.value?.byDay.get(picture.day)?.blobUrl && !analyses.value.has(picture.day)))
    const wellPreviews = computed(() => orderedWells.value.map(well => {
      const images = wellImages.value.get(well.well)
      return {
        ...well,
        loading: images?.loading ?? true,
        loadError: !images?.loading && images?.loadError,
        pictures: picturesByDay.map(picture => ({...picture, image: images?.byDay.get(picture.day)})),
      }
    }))
    const dayGroups = computed(() => dayGroupDefinitions.map(group => {
      const pictures = group.pictures.map(picture => ({
        ...picture,
        image: selectedWellImages.value?.byDay.get(picture.day),
        analysis: analyses.value.get(picture.day),
        review: reviews.value.get(picture.day),
        failed: failedAnalyses.value.has(picture.day),
      }))
      return {
        id: group.id,
        heading: group.heading,
        stages: pictures.map(picture => picture.day),
        pictures,
        prediction: groupPredictions.value.get(group.id),
        hasConfirmedFields: pictures.some(picture => fieldsToSubmit(picture.review).length > 0),
      }
    }))
    const patientFields=[{key:'female_age',label:'女方年龄'},{key:'male_age',label:'男方年龄'},
      {key:'female_bmi',label:'女方 BMI'},{key:'infertility_years',label:'不孕年限'},
      {key:'infertility_type',label:'不孕类型'},{key:'infertility_object',label:'不孕对象'},
      {key:'infertility_cause',label:'不孕原因'},{key:'treatment_cycle',label:'治疗周期'},
      {key:'stimulation_scheme',label:'促排方案'},{key:'fertilization_method',label:'授精方式'},
      {key:'AMH',label:'AMH'},{key:'bFSH',label:'基础 FSH'}]
    const patients = computed(() => {
      const groups = new Map()
      for (const embryo of embryos.value) {
        const {patient_id, cycle_id, archive_case, patient_db_id} = embryo
        const key = JSON.stringify([patient_id, cycle_id, archive_case])
        if (!groups.has(key)) {
          groups.set(key, {key, patient_id, cycle_id, archive_case, patient_db_id, imageGroups: []})
        }
        const patient = groups.get(key)
        patient.imageGroups.push(embryo)
      }
      return [...groups.values()]
    })
    const filteredPatients = computed(() => {
      const keyword = search.value.trim().toLowerCase()
      return patients.value.filter(patient => [patient.patient_id, patient.cycle_id, patient.archive_case]
        .some(value => String(value ?? '').toLowerCase().includes(keyword)))
    })
    function displayValue(value) {
      return value === null || value === undefined || String(value).trim() === '' ? '—' : value
    }
    function clearReview() {
      contextVersion++
      analyses.value.clear()
      reviews.value.clear()
      groupPredictions.value.clear()
      failedAnalyses.value.clear()
      analyzingWell.value = false
    }
    function clearGallery() {
      galleryController?.abort()
      galleryController = null
      selectedWell.value = null
      clearReview()
      wellImages.value.clear()
      blobUrls.forEach(url => URL.revokeObjectURL(url))
      blobUrls.clear()
    }
    async function loadDates(){
      const version=++datesVersion
      loadingDates.value=true
      try{
        const data=(await request.get('/image-analysis/dates')).data.data
        if(version===datesVersion)dates.value=data
      }
      catch(error){if(version===datesVersion)report(error,'日期加载失败')}
      finally{if(version===datesVersion)loadingDates.value=false}
    }
    async function loadPatients(selectedDate) {
      const version = ++dateVersion
      clearGallery()
      currentPatient.value = null
      embryos.value = []
      search.value = ''
      loadingPatients.value = Boolean(selectedDate)
      if (!selectedDate) return
      try {
        const {data} = await request.get(`/image-analysis/dates/${selectedDate}/embryos`)
        if (version === dateVersion) embryos.value = data.data
      } catch (error) {
        if (version === dateVersion) report(error, '患者列表加载失败')
      } finally {
        if (version === dateVersion) loadingPatients.value = false
      }
    }
    function choosePatient(patient) {
      if (currentPatient.value?.key === patient.key) return
      clearGallery()
      currentPatient.value = patient
      galleryController = new AbortController()
      loadGallery(orderedWells.value, galleryController.signal)
    }
    function selectWell(well, checked) {
      const nextWell = checked ? well : null
      if (selectedWell.value === nextWell) return
      clearReview()
      selectedWell.value = nextWell
    }
    async function loadGallery(wells, signal) {
      for (let index = 0; index < wells.length && !signal.aborted; index += 3) {
        await Promise.all(wells.slice(index, index + 3).map(well => loadWellImages(well, signal)))
      }
    }
    async function loadWellImages(row, signal = galleryController?.signal) {
      const previous = wellImages.value.get(row.well)
      if (!signal || signal.aborted || previous?.loading) return
      const byDay = previous?.byDay ?? new Map()
      wellImages.value.set(row.well, {loading: true, byDay})
      try {
        const {data} = await request.get(`/image-analysis/embryos/${encodeURIComponent(row.archive_case)}/${encodeURIComponent(row.well)}/images`, {
          params: {include_capture_day: true}, signal,
        })
        await Promise.all(data.data.map(async image => {
          if (signal.aborted || byDay.get(image.capture_day)?.blobUrl) return
          let blobUrl = null
          try {
            const response = await request.get(image.url, {responseType: 'blob', signal})
            if (signal.aborted) return
            blobUrl = URL.createObjectURL(response.data)
            blobUrls.add(blobUrl)
          } catch {
            if (signal.aborted) return
          }
          byDay.set(image.capture_day, {...image, blobUrl})
        }))
        if (!signal.aborted) {
          wellImages.value.set(row.well, {loading: false, byDay, loadError: [...byDay.values()].some(image => !image.blobUrl)})
        }
      } catch {
        if (!signal.aborted) wellImages.value.set(row.well, {loading: false, byDay, loadError: true})
      }
    }
    async function analyzeSelectedWell() {
      if (!canAnalyzeWell.value || !current.value) return
      const version = contextVersion
      const {archive_case, well} = current.value
      const pending = dayGroups.value.flatMap(group => group.pictures
        .filter(picture => picture.image?.blobUrl && !picture.analysis)
        .map(picture => ({...picture, groupId: group.id})))
      analyzingWell.value = true
      try {
        await nextTick()
        if (version !== contextVersion) return
        wellReview.value?.scrollIntoView({block: 'start'})
        wellReview.value?.focus({preventScroll: true})
        for (const picture of pending) {
          failedAnalyses.value.delete(picture.day)
          try {
            const {data} = await request.post('/image-analysis/analyze', {
              archive_case, well, image_id: picture.image.image_id,
            }, {params: {include_recorded_fields: true}})
            if (version !== contextVersion) return
            analyses.value.set(picture.day, data.data)
            reviews.value.set(picture.day, {
              stage: picture.day,
              fieldsByStage: Object.fromEntries(Object.entries(data.data.stage_fields).map(([stage, fields]) => [
                stage, fields.map(field => ({
                  ...field,
                  suggestion: field.value,
                  value: field.numeric && !Number.isFinite(Number(field.value)) ? '' : (field.value ?? ''),
                })),
              ])),
            })
            markGroupEdited(picture.groupId)
          } catch (error) {
            if (version !== contextVersion) return
            failedAnalyses.value.add(picture.day)
            if (error.response?.status === 401) return
          }
        }
      } finally {
        if (version === contextVersion) analyzingWell.value = false
      }
    }
    function fieldsToSubmit(review) {
      return (review?.fieldsByStage[review.stage] ?? [])
        .filter(field => field.used_by_expectation_model && field.value != null && String(field.value).trim())
    }
    function markGroupEdited(groupId) {
      if (groupPredictions.value.has(groupId)) {
        groupPredictions.value.set(groupId, {message: '参数已更新，请重新提交。'})
      }
    }
    function changeReviewStage(group, picture, stage) {
      if (!group.stages.includes(stage) || groupPredictions.value.get(group.id)?.status === 'loading') return
      picture.review.stage = stage
      markGroupEdited(group.id)
    }
    function changeReviewField(group, picture, property, value) {
      if (groupPredictions.value.get(group.id)?.status === 'loading') return
      const field = picture.review.fieldsByStage[picture.review.stage].find(item => item.property === property)
      if (!field) return
      field.value = value
      if (field.used_by_expectation_model) markGroupEdited(group.id)
    }
    async function submitGroup(group) {
      if (!current.value?.patient_db_id || analyzingWell.value || groupPredictions.value.get(group.id)?.status === 'loading') return
      const version = contextVersion
      const {archive_case, well} = current.value
      const inputs = []
      const fieldLabels = {}
      for (const picture of group.pictures) {
        const fields = fieldsToSubmit(picture.review)
        if (!fields.length) continue
        const properties = {}
        for (const field of fields) {
          const value = field.numeric ? Number(field.value) : String(field.value).trim()
          let message
          if (field.numeric && (!Number.isFinite(value) || value < 0 || (field.integer ? !Number.isInteger(value) : value > 100))) {
            message = field.integer ? '需要填写非负整数' : '需要填写 0–100 的数值'
          } else if (field.property.startsWith('fd') && !/^[1-6](?:[ABCabc]{2})?$/.test(value)) {
            message = '需要填写 1–6 或 4AA、3BB 等分级'
          }
          if (message) {
            groupPredictions.value.set(group.id, {message: `Day ${picture.day} ${field.label}${message}。`})
            return
          }
          fieldLabels[field.property] = `D${picture.review.stage} ${field.label.replace(/^D[1-7]\s+/, '')}`
          properties[field.property] = value
        }
        inputs.push({archive_case, well, image_id: picture.image.image_id, confirmed_stage: picture.review.stage, properties})
      }
      if (!inputs.length) return

      groupPredictions.value.set(group.id, {status: 'loading'})
      try {
        const {data} = await request.post('/image-analysis/predict-group', {images: inputs})
        if (version !== contextVersion) return
        groupPredictions.value.set(group.id, {result: data.data, fieldLabels})
        await nextTick()
        if (version !== contextVersion) return
        const section = document.getElementById(group.id + '-expectation')
        section?.scrollIntoView({behavior: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth', block: 'start'})
        section?.focus({preventScroll: true})
      } catch (error) {
        if (version !== contextVersion) return
        const detail = error.response?.data?.detail
        groupPredictions.value.set(group.id, {message: typeof detail === 'string' ? detail : '本组期望计算失败，请重新提交。'})
      }
    }
    function report(error,fallback){
      if(error.response?.status===401)return
      const detail=error.response?.data?.detail||error.response?.data?.message
      ElMessage.error(typeof detail==='string'?detail:fallback)
    }
    onMounted(loadDates)
    onBeforeUnmount(()=>{datesVersion++;dateVersion++;clearGallery()})
    return {
      dates, date, search, filteredPatients, currentPatient, current, patientInfo, patientFields, dayGroups,
      wellPreviews, selectedWell, wellReview, reviewStarted, analyzingWell, canAnalyzeWell, analyzeSelectedWell, selectWell, loadWellImages,
      changeReviewStage, changeReviewField, submitGroup,
      loadingDates, loadingPatients, loadDates, loadPatients, choosePatient, displayValue,
    }
  }
}
</script>

<style scoped>
.image-prediction{--picture-size:176px;padding:16px;color:#24354b}
.page-heading{margin-bottom:12px}.page-heading h2{margin:0;font-size:21px}
.filter-bar{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.patient-warning,.patient-identifiers{margin-bottom:8px}
.section-card{margin-bottom:12px;border-radius:10px}
.section-card :deep(.el-card__header){padding:8px 12px}
.section-card :deep(.el-card__body){padding:10px 12px}
.filter-bar .el-select{width:180px}.search{max-width:320px}
.selection-card :deep(.el-table__body tr){cursor:pointer}
.selection-card :deep(.el-empty){padding:10px 0 4px}
.selection-card :deep(.el-empty__description){margin-top:6px}
.hint{margin:6px 0;color:#738195;font-size:13px;line-height:1.5}
.image-sequence{margin-bottom:12px;padding:12px;border:1px solid #e4eaf2;border-radius:10px;background:#fff}
.image-sequence h3{margin:0 0 8px;font-size:16px}
.well-gallery-grid{display:flex;flex-wrap:nowrap;align-items:flex-start;gap:8px;max-height:min(72vh,760px);overflow:auto;scrollbar-gutter:stable;padding:2px}
.well-preview{box-sizing:border-box;flex:0 1 calc(var(--picture-size) + 14px);min-width:116px;padding:0 6px 6px;border:1px solid #e4eaf2;border-radius:8px;background:#fff}
.well-preview--selected{border-color:#5691da;box-shadow:inset 0 0 0 1px #5691da}
.well-preview-heading{position:sticky;top:0;z-index:1;display:flex;align-items:center;justify-content:space-between;gap:4px;background:#fff}
.well-preview-heading .el-checkbox{font-weight:600}
.well-preview-images{display:grid;gap:8px;justify-items:center}
.well-review{scroll-margin-top:12px}
.well-review>h3{margin:0 0 8px;font-size:17px}
.group-images{display:grid;gap:10px;container-type:inline-size}
.group-image-row{display:grid;grid-template-columns:minmax(0,var(--picture-size)) minmax(0,1fr);align-items:start;gap:10px}
.group-actions{display:flex;align-items:center;gap:8px;flex-wrap:wrap;margin-top:8px}
.group-actions .group-submit{margin-left:auto}
.group-image-result{min-width:0}
.comparison-status{margin:0}
.group-submit-status{margin:6px 0 0;color:#8a611e;font-size:14px}
.group-expectation{scroll-margin-top:12px;border-radius:10px}
@container (max-width:580px){.group-image-row{grid-template-columns:minmax(0,1fr)}}
@media(max-width:1100px){.image-prediction{padding:12px}}
</style>
