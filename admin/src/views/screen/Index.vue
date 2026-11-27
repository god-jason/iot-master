<template>
  <div class="data-screen">
    <!-- 顶部标题栏 -->
    <header class="screen-header">
      <div class="header-side">
        <el-button text class="back-btn" @click="goBack">
          <el-icon><Back /></el-icon>
          <span>返回后台</span>
        </el-button>
      </div>
      <h1 class="screen-title">
        <span class="title-deco"></span>
        {{ oemStore.getSystemName }} · 设备数据可视化大屏
        <span class="title-deco"></span>
      </h1>
      <div class="header-side right">
        <span class="clock">{{ nowText }}</span>
      </div>
    </header>

    <main class="screen-body">
      <!-- 左侧面板 -->
      <aside class="side-panel left">
        <section class="panel">
          <div class="panel-title">设备总览</div>
          <div class="stat-grid">
            <div class="stat-item">
              <div class="stat-value blue">{{ stats.deviceTotal }}</div>
              <div class="stat-label">设备总数</div>
            </div>
            <div class="stat-item">
              <div class="stat-value green">{{ stats.online }}</div>
              <div class="stat-label">在线设备</div>
            </div>
            <div class="stat-item">
              <div class="stat-value gray">{{ stats.offline }}</div>
              <div class="stat-label">离线设备</div>
            </div>
            <div class="stat-item">
              <div class="stat-value cyan">{{ stats.modelTotal }}</div>
              <div class="stat-label">物模型</div>
            </div>
          </div>
        </section>

        <section class="panel flex-1">
          <div class="panel-title">物模型设备分布</div>
          <div ref="modelChartRef" class="chart"></div>
        </section>

        <section class="panel">
          <div class="panel-title">在线率</div>
          <div ref="rateChartRef" class="chart small"></div>
        </section>
      </aside>

      <!-- 中间地图 -->
      <section class="map-wrap">
        <div ref="mapRef" class="map"></div>
        <div v-if="mapError" class="map-fallback">
          <div class="fallback-title">地图加载失败</div>
          <div class="fallback-desc">{{ mapError }}</div>
          <div class="fallback-list">
            <div v-for="d in locatedDevices" :key="d.id" class="fallback-item">
              <span class="name">{{ d.name || d.id }}</span>
              <span class="coord">{{ d.lng.toFixed(4) }}, {{ d.lat.toFixed(4) }}</span>
            </div>
          </div>
        </div>
        <div class="map-legend">
          <span class="legend-item"><i class="dot online"></i>在线</span>
          <span class="legend-item"><i class="dot offline"></i>离线</span>
          <span class="legend-item">共 {{ locatedDevices.length }} 台设备已定位</span>
        </div>
        <div class="map-corner tl"></div>
        <div class="map-corner tr"></div>
        <div class="map-corner bl"></div>
        <div class="map-corner br"></div>
      </section>

      <!-- 右侧面板 -->
      <aside class="side-panel right">
        <section class="panel flex-1">
          <div class="panel-title">
            <span>最近异常报警</span>
            <span class="panel-extra">近 {{ events.length }} 条</span>
          </div>
          <div class="alarm-list">
            <div v-for="e in events" :key="e.id" class="alarm-item">
              <i class="alarm-dot"></i>
              <div class="alarm-main">
                <div class="alarm-msg">{{ e.message || e.code || '设备异常' }}</div>
                <div class="alarm-meta">
                  <span>{{ deviceName(e.device_id) }}</span>
                  <span>{{ formatTime(e.created) }}</span>
                </div>
              </div>
            </div>
            <div v-if="!events.length" class="alarm-empty">暂无异常报警</div>
          </div>
        </section>

        <section class="panel flex-1">
          <div class="panel-title">
            <span>设备状态明细</span>
            <span class="panel-extra">{{ devices.length }} 台</span>
          </div>
          <div class="device-list">
            <div v-for="d in devices.slice(0, 20)" :key="d.id" class="device-row">
              <i class="status-dot" :class="d.online ? 'online' : 'offline'"></i>
              <span class="device-name">{{ d.name?.trim() || '未命名设备' }}</span>
              <span class="device-model">{{ d.model_name || '未分类' }}</span>
            </div>
          </div>
        </section>
      </aside>
    </main>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, onUnmounted, nextTick } from 'vue'
import { useRouter } from 'vue-router'
import dayjs from 'dayjs'
import * as echarts from 'echarts'
import AMapLoader from '@amap/amap-jsapi-loader'
import { Back } from '@element-plus/icons-vue'
import { searchDevices, getDeviceEventList } from '@/api/device'
import { searchModels } from '@/api/model'
import { useOEMStore } from '@/store'

const router = useRouter()
const oemStore = useOEMStore()

const JSAPI_KEY = 'eb6a831c04b6dfedda190d6254febb58'
const SECURITY_CODE = '55de9923dc16159e4750b7c743117e0d'

const mapRef = ref(null)
const modelChartRef = ref(null)
const rateChartRef = ref(null)

const nowText = ref('')
const devices = ref([])
const events = ref([])
const mapError = ref('')
const stats = reactive({ deviceTotal: 0, online: 0, offline: 0, modelTotal: 0 })

let map = null
let AMap = null
let markers = []
let modelChart = null
let rateChart = null
let clockTimer = null
let refreshTimer = null

const locatedDevices = computed(() => devices.value.filter(d => d.lat && d.lng))

const deviceName = (id) => {
  const d = devices.value.find(x => x.id === id)
  return d?.name?.trim() || id || '-'
}

const formatTime = (t) => (t ? dayjs(t).format('MM-DD HH:mm:ss') : '-')

function goBack() {
  router.push('/dashboard')
}

async function loadData() {
  const [devRes, modelRes, eventRes] = await Promise.all([
    searchDevices({ page: 1, page_size: 1000 }),
    searchModels({ page: 1, page_size: 200 }),
    getDeviceEventList({ page: 1, page_size: 20 }).catch(() => ({ data: [] }))
  ])

  devices.value = devRes?.data || []
  events.value = (eventRes?.data || []).slice(0, 10)

  const total = devRes?.total ?? devices.value.length
  const online = devices.value.filter(d => d.online).length

  stats.deviceTotal = total
  stats.online = online
  stats.offline = Math.max(total - online, 0)
  stats.modelTotal = modelRes?.total ?? (modelRes?.data?.length || 0)

  renderModelChart()
  renderRateChart()
  updateMarkers()
}

function renderModelChart() {
  if (!modelChartRef.value) return
  if (!modelChart) modelChart = echarts.init(modelChartRef.value)

  const counter = {}
  for (const d of devices.value) {
    const key = d.model_name || '未分类'
    counter[key] = (counter[key] || 0) + 1
  }
  const data = Object.keys(counter).map(k => ({ name: k, value: counter[k] }))

  modelChart.setOption({
    tooltip: { trigger: 'item', formatter: '{b}: {c} 台 ({d}%)' },
    legend: {
      orient: 'vertical',
      right: 8,
      top: 'center',
      itemWidth: 8,
      itemHeight: 8,
      textStyle: { color: '#a8c4e0', fontSize: 12 }
    },
    series: [{
      type: 'pie',
      radius: ['42%', '68%'],
      center: ['38%', '52%'],
      avoidLabelOverlap: true,
      itemStyle: { borderColor: '#071A2E', borderWidth: 2 },
      label: { show: false },
      data: data.length ? data : [{ name: '暂无设备', value: 1 }],
      color: ['#00d2ff', '#2f7cff', '#00ffc8', '#7c5cff', '#ffbb33', '#ff7a45', '#38ef7d']
    }]
  }, true)
}

function renderRateChart() {
  if (!rateChartRef.value) return
  if (!rateChart) rateChart = echarts.init(rateChartRef.value)

  const total = stats.deviceTotal || 0
  const rate = total ? Math.round((stats.online / total) * 100) : 0

  rateChart.setOption({
    series: [{
      type: 'gauge',
      startAngle: 210,
      endAngle: -30,
      min: 0,
      max: 100,
      center: ['50%', '62%'],
      radius: '96%',
      progress: { show: true, width: 12, itemStyle: { color: '#00e5ff' } },
      axisLine: { lineStyle: { width: 12, color: [[1, 'rgba(0,140,255,0.18)']] } },
      axisTick: { show: false },
      splitLine: { show: false },
      axisLabel: { show: false },
      pointer: { show: false },
      detail: {
        valueAnimation: true,
        formatter: '{value}%',
        color: '#00e5ff',
        fontSize: 26,
        offsetCenter: [0, '-10%']
      },
      title: { show: false },
      data: [{ value: rate }]
    }]
  }, true)
}

async function initMap() {
  try {
    window._AMapSecurityConfig = { securityJsCode: SECURITY_CODE }
    if (!AMap) {
      AMap = await AMapLoader.load({
        key: JSAPI_KEY,
        version: '2.0',
        plugins: ['AMap.InfoWindow']
      })
    }

    map = new AMap.Map(mapRef.value, {
      center: [104.195397, 35.86166],
      zoom: 5,
      viewMode: '2D',
      mapStyle: 'amap://styles/darkblue',
      features: ['bg', 'road', 'building', 'point']
    })

    updateMarkers()
  } catch (e) {
    console.error('地图加载失败:', e)
    mapError.value = '高德地图 JS API 初始化失败，请确认 Key 已配置域名白名单'
  }
}

function updateMarkers() {
  if (!map || !AMap) return
  markers.forEach(m => m.setMap(null))
  markers = []

  const infoWindow = new AMap.InfoWindow({ offset: new AMap.Pixel(0, -12), isCustom: false })

  for (const d of locatedDevices.value) {
    const marker = new AMap.Marker({
      position: [d.lng, d.lat],
      content: `<div class="screen-dot ${d.online ? 'online' : 'offline'}"></div>`,
      offset: new AMap.Pixel(-6, -6),
      title: d.name || d.id
    })
    marker.on('click', () => {
      infoWindow.setContent(`
        <div class="screen-info">
          <div class="info-name">${escapeHtml(d.name || d.id)}</div>
          <div class="info-line">物模型：${escapeHtml(d.model_name || '未分类')}</div>
          <div class="info-line">状态：<span class="${d.online ? 'on' : 'off'}">${d.online ? '在线' : '离线'}</span></div>
          <div class="info-line">坐标：${d.lng.toFixed(4)}, ${d.lat.toFixed(4)}</div>
        </div>
      `)
      infoWindow.open(map, [d.lng, d.lat])
    })
    markers.push(marker)
  }

  if (markers.length) {
    map.add(markers)
    map.setFitView(markers, false, [80, 80, 80, 80], 10)
  }
}

function escapeHtml(str) {
  return String(str).replace(/[&<>"']/g, c => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
  }[c]))
}

function handleResize() {
  modelChart?.resize()
  rateChart?.resize()
  map?.resize?.()
}

onMounted(async () => {
  nowText.value = dayjs().format('YYYY-MM-DD HH:mm:ss')
  clockTimer = setInterval(() => {
    nowText.value = dayjs().format('YYYY-MM-DD HH:mm:ss')
  }, 1000)

  await nextTick()
  renderModelChart()
  renderRateChart()

  await loadData()
  await initMap()

  refreshTimer = setInterval(loadData, 30000)
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  if (clockTimer) clearInterval(clockTimer)
  if (refreshTimer) clearInterval(refreshTimer)
  window.removeEventListener('resize', handleResize)
  markers.forEach(m => m.setMap(null))
  markers = []
  if (map) { map.destroy(); map = null }
  modelChart?.dispose()
  rateChart?.dispose()
  modelChart = null
  rateChart = null
})
</script>

<style lang="scss" scoped>
.data-screen {
  position: fixed;
  inset: 0;
  display: flex;
  flex-direction: column;
  padding: 12px 20px 18px;
  background:
    radial-gradient(ellipse at 50% 0%, rgba(0, 102, 255, 0.22), transparent 60%),
    linear-gradient(180deg, #04101f 0%, #061626 55%, #04101f 100%);
  color: #d7ecff;
  overflow: hidden;

  &::before {
    content: '';
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(0, 150, 255, 0.05) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0, 150, 255, 0.05) 1px, transparent 1px);
    background-size: 48px 48px;
    pointer-events: none;
  }
}

.screen-header {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 58px;
  flex: 0 0 auto;
  z-index: 2;

  .header-side {
    width: 220px;
    display: flex;
    align-items: center;

    &.right { justify-content: flex-end; }
  }

  .back-btn {
    color: #7fb6e6;

    &:hover { color: #00e5ff; }
  }

  .clock {
    font-family: 'DIN Alternate', 'Consolas', monospace;
    font-size: 15px;
    color: #8fd0ff;
    letter-spacing: 1px;
  }

  .screen-title {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 16px;
    margin: 0;
    font-size: 24px;
    font-weight: 700;
    letter-spacing: 4px;
    color: #eaf6ff;
    text-shadow: 0 0 18px rgba(0, 200, 255, 0.65);

    .title-deco {
      width: 90px;
      height: 2px;
      background: linear-gradient(90deg, transparent, rgba(0, 220, 255, 0.85));
      position: relative;

      &:last-child {
        background: linear-gradient(90deg, rgba(0, 220, 255, 0.85), transparent);
      }
    }
  }
}

.screen-body {
  position: relative;
  z-index: 2;
  flex: 1;
  display: flex;
  gap: 14px;
  min-height: 0;
}

.side-panel {
  width: 330px;
  flex: 0 0 330px;
  display: flex;
  flex-direction: column;
  gap: 14px;
  min-height: 0;
}

.panel {
  position: relative;
  display: flex;
  flex-direction: column;
  padding: 12px 14px 10px;
  background: linear-gradient(180deg, rgba(8, 40, 74, 0.72), rgba(5, 24, 45, 0.66));
  border: 1px solid rgba(0, 160, 255, 0.28);
  border-radius: 6px;
  box-shadow: inset 0 0 24px rgba(0, 130, 255, 0.12);
  overflow: hidden;

  &.flex-1 { flex: 1; min-height: 0; }

  &::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 46px; height: 2px;
    background: linear-gradient(90deg, #00e5ff, transparent);
  }

  &::after {
    content: '';
    position: absolute;
    bottom: 0; right: 0;
    width: 46px; height: 2px;
    background: linear-gradient(270deg, #00e5ff, transparent);
  }
}

.panel-title {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex: 0 0 auto;
  margin-bottom: 10px;
  padding-left: 10px;
  font-size: 15px;
  font-weight: 600;
  color: #d8efff;
  letter-spacing: 1px;

  &::before {
    content: '';
    position: absolute;
    margin-left: -10px;
    width: 3px;
    height: 14px;
    background: #00e5ff;
    box-shadow: 0 0 8px #00e5ff;
  }

  .panel-extra {
    font-size: 12px;
    font-weight: 400;
    color: #6f9bc4;
  }
}

.stat-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;

  .stat-item {
    padding: 8px 10px;
    background: rgba(0, 90, 180, 0.14);
    border: 1px solid rgba(0, 160, 255, 0.16);
    border-radius: 4px;
    text-align: center;
  }

  .stat-value {
    font-family: 'DIN Alternate', 'Consolas', monospace;
    font-size: 26px;
    font-weight: 700;
    line-height: 1.15;

    &.blue { color: #35b7ff; }
    &.green { color: #2ff5b4; }
    &.gray { color: #93a8bd; }
    &.cyan { color: #00e5ff; }
  }

  .stat-label {
    margin-top: 2px;
    font-size: 12px;
    color: #7ea6c9;
  }
}

.chart {
  flex: 1;
  min-height: 0;
  width: 100%;

  &.small { height: 130px; flex: 0 0 130px; }
}

.map-wrap {
  position: relative;
  flex: 1;
  min-width: 0;
  border: 1px solid rgba(0, 160, 255, 0.32);
  border-radius: 6px;
  overflow: hidden;
  box-shadow: 0 0 30px rgba(0, 120, 255, 0.18) inset;

  .map {
    width: 100%;
    height: 100%;
    background: #04101f;
  }
}

.map-legend {
  position: absolute;
  left: 16px;
  bottom: 14px;
  display: flex;
  gap: 18px;
  padding: 8px 14px;
  font-size: 13px;
  color: #a9cbe8;
  background: rgba(4, 20, 36, 0.72);
  border: 1px solid rgba(0, 160, 255, 0.25);
  border-radius: 4px;

  .legend-item { display: flex; align-items: center; gap: 6px; }

  .dot {
    width: 9px;
    height: 9px;
    border-radius: 50%;
    display: inline-block;

    &.online { background: #2ff5b4; box-shadow: 0 0 8px #2ff5b4; }
    &.offline { background: #7d94aa; }
  }
}

.map-fallback {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 24px;
  background: rgba(4, 16, 31, 0.94);

  .fallback-title { font-size: 18px; color: #ff9f6b; }
  .fallback-desc { font-size: 13px; color: #7ea6c9; }

  .fallback-list {
    margin-top: 10px;
    max-height: 50%;
    overflow-y: auto;
    width: 70%;

    .fallback-item {
      display: flex;
      justify-content: space-between;
      padding: 6px 10px;
      font-size: 13px;
      border-bottom: 1px dashed rgba(0, 160, 255, 0.15);

      .coord { color: #6f9bc4; font-family: monospace; }
    }
  }
}

.map-corner {
  position: absolute;
  width: 16px;
  height: 16px;
  border: 2px solid #00d2ff;
  pointer-events: none;

  &.tl { top: 0; left: 0; border-right: none; border-bottom: none; }
  &.tr { top: 0; right: 0; border-left: none; border-bottom: none; }
  &.bl { bottom: 0; left: 0; border-right: none; border-top: none; }
  &.br { bottom: 0; right: 0; border-left: none; border-top: none; }
}

.alarm-list, .device-list {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding-right: 4px;

  &::-webkit-scrollbar { width: 4px; }
  &::-webkit-scrollbar-thumb { background: rgba(0, 180, 255, 0.35); border-radius: 2px; }
}

.alarm-item {
  display: flex;
  gap: 10px;
  padding: 8px 6px;
  border-bottom: 1px dashed rgba(0, 160, 255, 0.14);

  .alarm-dot {
    flex: 0 0 auto;
    width: 7px;
    height: 7px;
    margin-top: 6px;
    border-radius: 50%;
    background: #ff5c5c;
    box-shadow: 0 0 8px #ff5c5c;
  }

  .alarm-main { min-width: 0; flex: 1; }

  .alarm-msg {
    font-size: 13px;
    color: #ffd7cf;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .alarm-meta {
    display: flex;
    justify-content: space-between;
    margin-top: 3px;
    font-size: 11px;
    color: #6f9bc4;
  }
}

.alarm-empty {
  padding: 26px 0;
  text-align: center;
  font-size: 13px;
  color: #5f7d99;
}

.device-row {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 7px 6px;
  font-size: 13px;
  border-bottom: 1px dashed rgba(0, 160, 255, 0.12);

  .status-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    flex: 0 0 auto;

    &.online { background: #2ff5b4; box-shadow: 0 0 7px #2ff5b4; }
    &.offline { background: #6b7f94; }
  }

  .device-name {
    flex: 1;
    min-width: 0;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
    color: #cde6fb;
  }

  .device-model {
    flex: 0 0 auto;
    font-size: 11px;
    color: #6f9bc4;
  }
}
</style>

<!-- 地图 marker / 信息窗体注入到 AMap DOM，不能用 scoped -->
<style lang="scss">
.screen-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  cursor: pointer;

  &.online {
    background: #2ff5b4;
    box-shadow: 0 0 10px #2ff5b4;
    animation: screen-pulse 1.8s infinite;
  }

  &.offline {
    background: #7d94aa;
    box-shadow: 0 0 6px rgba(125, 148, 170, 0.7);
  }
}

@keyframes screen-pulse {
  0% { box-shadow: 0 0 0 0 rgba(47, 245, 180, 0.7); }
  70% { box-shadow: 0 0 0 10px rgba(47, 245, 180, 0); }
  100% { box-shadow: 0 0 0 0 rgba(47, 245, 180, 0); }
}

.screen-info {
  min-width: 180px;
  padding: 8px 10px;
  background: rgba(6, 26, 46, 0.95);
  border: 1px solid rgba(0, 180, 255, 0.4);
  border-radius: 4px;
  color: #cde6fb;
  font-size: 13px;
  line-height: 1.7;

  .info-name {
    margin-bottom: 4px;
    font-size: 14px;
    font-weight: 600;
    color: #00e5ff;
  }

  .info-line { color: #9dc2e0; }

  .on { color: #2ff5b4; }
  .off { color: #9aa8b6; }
}
</style>
