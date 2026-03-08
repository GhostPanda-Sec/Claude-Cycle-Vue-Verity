<template>
  <div class="app">
    <header class="header">
      <div class="header-content">
        <h1 class="title">
          《Claude's Cycles》的可视化
        </h1>
        <span class="subtitle">Cayley Digraph on Z<sub>m</sub><sup>3</sup> - Knuth (Feb 2026)</span>
      </div>
      <p class="description">
        3个有向哈密顿循环划分所有 {{ 3 * total }} 条弧，共 {{ total }} 个顶点 — 证明了所有奇数 m &gt; 2
      </p>
      <div class="tabs">
        <button 
          v-for="(tabInfo, index) in tabs" 
          :key="tabInfo.id"
          @click="activeTab = tabInfo.id"
          :class="['tab-button', { active: activeTab === tabInfo.id }]"
        >
          {{ tabInfo.label }}
        </button>
      </div>
    </header>

    <main class="main">
      <div v-if="activeTab === 'viz'" class="visualization">
        <div class="canvas-container">
          <canvas 
            ref="canvasRef"
            width="600" 
            height="500"
            :class="{ dragging }"
            @mousedown="handleMouseDown"
            @mousemove="handleMouseMove"
            @mouseup="handleMouseUp"
            @mouseleave="handleMouseLeave"
            @wheel="handleWheel"
          ></canvas>
          <div v-if="hoveredVertex" class="vertex-info">
            <div class="vertex-coords">
              ({{ vertexInfo.i }}, {{ vertexInfo.j }}, {{ vertexInfo.k }})
              <span class="vertex-s">s={{ vertexInfo.s }}</span>
            </div>
            <div 
              v-for="(dir, index) in vertexInfo.dirs" 
              :key="index"
              class="vertex-dir"
            >
              <span :class="['cycle-color', `h${index}`]">H{{ index }}</span> {{ dirNames[dir] }}
            </div>
          </div>
        </div>

        <div class="controls">
          <div class="control-panel">
            <div class="panel-title">m (odd only)</div>
            <div class="m-buttons">
              <button 
                v-for="value in mValues" 
                :key="value"
                @click="setM(value)"
                :class="['m-button', { active: m === value }]"
              >
                {{ value }}
              </button>
            </div>
            <div v-if="fullVerify" :class="['verification', { valid: fullVerify.valid }]">
              {{ fullVerify.valid ? `Verified: ${3 * total} arcs partitioned into 3 Hamiltonian cycles` : fullVerify.reason }}
            </div>
          </div>

          <div class="control-panel">
            <div class="panel-title">Cycles</div>
            <div class="cycle-controls">
              <label 
                v-for="(color, index) in cycleColors" 
                :key="index"
                class="cycle-label"
              >
                <div 
                  class="cycle-checkbox"
                  :class="{ active: visible[index] }"
                  :style="{ borderColor: color, backgroundColor: visible[index] ? color : 'transparent' }"
                  @click="toggleCycle(index)"
                ></div>
                <span :class="['cycle-color', `h${index}`]">H{{ index }}</span>
                <span :class="['cycle-length', { invalid: paths[index].length !== total }]">
                  {{ paths[index].length === total ? `${total} verts` : `${paths[index].length}/${total}` }}
                </span>
              </label>
              <label class="cycle-label">
                <div 
                  class="cycle-checkbox"
                  :class="{ active: showFibers }"
                  @click="toggleFibers"
                ></div>
                <span class="fiber-label">Fiber coloring (s = i+j+k mod m)</span>
              </label>
            </div>
          </div>

          <div class="control-panel">
            <div class="panel-title">Trace</div>
            <div class="trace-controls">
              <div class="cycle-buttons">
                <button 
                  v-for="(color, index) in cycleColors" 
                  :key="index"
                  @click="setAnimCycle(index)"
                  :class="['trace-button', { active: animCycle === index }]"
                  :style="{ color: color, borderColor: animCycle === index ? color : '#252540' }"
                >
                  H{{ index }}
                </button>
              </div>
              <button 
                @click="togglePlay"
                class="play-button"
                :class="{ active: playing }"
                :style="{ color: playing ? '#ffffff' : '#999' }"
              >
                {{ playing ? 'Stop' : 'Play Traversal' }}
              </button>
              <div v-if="playing && animStep >= 0 && paths[animCycle][animStep]" class="animation-info">
                {{ animStep }}/{{ total }} - ({{ paths[animCycle][animStep].join(',') }})
              </div>
            </div>
          </div>

          <div class="control-panel">
            <div class="panel-title">传说</div>
            <div class="legend">
          <div>实线 = 弧，虚线 = 环绕 (mod {{ m }})</div>
          <div>拖动旋转，滚动缩放</div>
          <div>悬停顶点以获取方向信息</div>
        </div>
          </div>
        </div>
      </div>

      <div v-if="activeTab === 'rules'" class="rules">
        <div class="rules-content">
          <h2 class="rules-title">基于纤维的构造</h2>
          <p class="rules-description">
            在顶点 (i, j, k) 处，计算 s = (i+j+k) mod m。每个循环根据 s 是否等于 0、m-1 或介于两者之间，并结合对 i 或 j 的边界检查来选择方向。
          </p>
          <div 
            v-for="(color, index) in cycleColors" 
            :key="index"
            class="cycle-rules"
            :style="{ backgroundColor: cycleBg[index], borderColor: color + '33' }"
          >
            <div :class="['cycle-rules-title', `h${index}`]">H{{ index }}</div>
            <div v-if="index === 0" class="rules-list">
              <div><span class="rule-condition">s = 0:</span> 如果 j = m-1 则增加 i，否则增加 k</div>
              <div><span class="rule-condition">0 &lt; s &lt; m-1:</span> 如果 i = m-1 则增加 k，否则增加 j</div>
              <div><span class="rule-condition">s = m-1:</span> 如果 i &gt; 0 则增加 j，否则增加 k</div>
            </div>
            <div v-if="index === 1" class="rules-list">
              <div><span class="rule-condition">s = 0:</span> 增加 j</div>
              <div><span class="rule-condition">0 &lt; s &lt; m-1:</span> 增加 i</div>
              <div><span class="rule-condition">s = m-1:</span> 如果 i &gt; 0 则增加 k，否则增加 j</div>
            </div>
            <div v-if="index === 2" class="rules-list">
              <div><span class="rule-condition">s = 0:</span> 如果 j &lt; m-1 则增加 i，否则增加 k</div>
              <div><span class="rule-condition">0 &lt; s &lt; m-1:</span> 如果 i &lt; m-1 则增加 k，否则增加 j</div>
              <div><span class="rule-condition">s = m-1:</span> 增加 i</div>
            </div>
          </div>
          <p class="rules-note">
            这些是根据 Knuth 的 "Claude 式" 分解：规则仅取决于 i、j、s 是否等于 0、m-1 或两者都不是。
            存在 760 种这样的有效分解。偶数 m 仍然是开放问题。
          </p>
        </div>
      </div>

      <div v-if="activeTab === 'proof'" class="proof">
        <div class="proof-content">
          <h2 class="proof-title">为什么 H0 是哈密顿的（所有奇数 m）</h2>
          <div class="proof-steps">
            <p class="proof-step">
              <b class="step-number">步骤 1:</b> 坐标 i 仅在 s = 0 且 j = m-1 时递增。
              因此，所有共享相同 i 值的 m<sup>2</sup> 个顶点以连续块的形式出现。
            </p>
            <p class="proof-step">
              <b class="step-number">步骤 2:</b> 在 i = 0 块内，从顶点 0(m-1)2 进入，
              循环在 k 每次增加 2 的位置达到 s = 0。
              由于对于奇数 m，gcd(2, m) = 1，所以所有 m 个余数都被访问。
            </p>
            <p class="proof-step">
              <b class="step-number">步骤 3:</b> 相同的论证适用于每个 i 块。"按 2 mod m 递增"
              模式覆盖所有顶点，因为 m 是奇数。
            </p>
            <p class="proof-step">
              <b class="step-number">步骤 4:</b> 对于 i = m-1，规则转向主要推进 k，
              但相同的奇偶性论证关闭了所有内容。
            </p>
            <p class="proof-note">
              关键洞察：gcd(2, m) = 1 要求 m 是奇数。这正是为什么
              偶数 m 不适用于这种构造，并且仍然是一个开放问题。
              m = 2 已被证明是不可能的（Aubert-Schneider 1982）。
            </p>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'

// Constants
const cycleColors = ['#ffffff', '#aaaaaa', '#666666']
const cycleBg = ['#ffffff15', '#aaaaaa15', '#66666615']
const dirNames = ['bump i', 'bump j', 'bump k']
// 生成从3到101的所有奇数
const mValues = Array.from({length: 50}, (_, i) => 3 + i * 2).filter(n => n <= 101)
const tabs = [
  { id: 'viz', label: '可视化' },
  { id: 'rules', label: '建设' },
  { id: 'proof', label: '证明草图' }
]

// Refs
const canvasRef = ref(null)
const m = ref(3)
const visible = ref([true, false, false])
const rotY = ref(-0.55)
const rotX = ref(0.45)
const dragging = ref(false)
const lastMouse = ref(null)
const hoveredVertex = ref(null)
const animStep = ref(-1)
const animCycle = ref(0)
const playing = ref(false)
const showFibers = ref(false)
const zoom = ref(1)
const activeTab = ref('viz')
const animInterval = ref(null)

// Computed properties
const total = computed(() => m.value * m.value * m.value)

const paths = computed(() => {
  return [
    traceCycle(m.value, 0),
    traceCycle(m.value, 1),
    traceCycle(m.value, 2)
  ]
})

const fullVerify = computed(() => {
  if (m.value > 13) return null
  return verifyDecomposition(m.value)
})

const vertexInfo = computed(() => {
  if (!hoveredVertex.value) return null
  const [i, j, k] = hoveredVertex.value.split(',').map(Number)
  return {
    i, j, k,
    s: (i + j + k) % m.value,
    dirs: [0, 1, 2].map(c => getDirection(i, j, k, m.value, c))
  }
})

// Methods
function getDirection(i, j, k, m, cycleIdx) {
  const s = (i + j + k) % m
  if (cycleIdx === 0) {
    if (s === 0) return j === m - 1 ? 0 : 2
    if (s === m - 1) return i > 0 ? 1 : 2
    return i === m - 1 ? 2 : 1
  }
  if (cycleIdx === 1) {
    if (s === 0) return 1
    if (s === m - 1) return i > 0 ? 2 : 1
    return 0
  }
  if (s === 0) return j < m - 1 ? 0 : 2
  if (s === m - 1) return 0
  return i < m - 1 ? 2 : 1
}

function traceCycle(m, cycleIdx) {
  const path = []
  const visited = new Set()
  let ci = 0, cj = cycleIdx === 0 ? m - 1 : 0, ck = cycleIdx === 0 ? 2 % m : 0
  const total = m * m * m
  for (let t = 0; t < total; t++) {
    const key = `${ci},${cj},${ck}`
    if (visited.has(key)) break
    visited.add(key)
    path.push([ci, cj, ck])
    const dir = getDirection(ci, cj, ck, m, cycleIdx)
    if (dir === 0) ci = (ci + 1) % m
    else if (dir === 1) cj = (cj + 1) % m
    else ck = (ck + 1) % m
  }
  return path
}

function verifyDecomposition(m) {
  const arcSet = new Set()
  let totalArcs = 0
  for (let c = 0; c < 3; c++) {
    const path = traceCycle(m, c)
    if (path.length !== m * m * m) return { valid: false, reason: `H${c}: ${path.length}/${m * m * m}` }
    for (let t = 0; t < path.length; t++) {
      const [i, j, k] = path[t]
      const dir = getDirection(i, j, k, m, c)
      const ni = dir === 0 ? (i + 1) % m : i
      const nj = dir === 1 ? (j + 1) % m : j
      const nk = dir === 2 ? (k + 1) % m : k
      const arcKey = `${i}${j}${k}-${ni}${nj}${nk}`
      if (arcSet.has(arcKey)) return { valid: false, reason: `Dup arc ${arcKey}` }
      arcSet.add(arcKey)
      totalArcs++
    }
  }
  const expected = 3 * m * m * m
  return { valid: totalArcs === expected, reason: totalArcs === expected ? 'All arcs partitioned' : `${totalArcs}/${expected}` }
}

function fiberColor(i, j, k) {
  const s = (i + j + k) % m.value
  const lightness = 30 + (s / m.value) * 40
  return `hsl(0, 0%, ${lightness}%)`
}

function project(i, j, k) {
  const spacing = m.value <= 5 ? 88 * zoom.value : m.value <= 7 ? 52 * zoom.value : m.value <= 9 ? 36 * zoom.value : 26 * zoom.value
  const center = (m.value - 1) / 2
  let x3 = (i - center) * spacing, y3 = (j - center) * spacing, z3 = (k - center) * spacing
  const cosY = Math.cos(rotY.value), sinY = Math.sin(rotY.value)
  let rx = x3 * cosY + z3 * sinY, rz = -x3 * sinY + z3 * cosY
  x3 = rx; z3 = rz
  const cosX = Math.cos(rotX.value), sinX = Math.sin(rotX.value)
  let ry = y3 * cosX - z3 * sinX, rz2 = y3 * sinX + z3 * cosX
  y3 = ry; z3 = rz2
  const p = 800, scale = p / (p + z3)
  return { x: x3 * scale, y: -y3 * scale, z: z3, scale }
}

function draw() {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  const W = canvas.width, H = canvas.height
  ctx.clearRect(0, 0, W, H)
  ctx.save()
  ctx.translate(W / 2, H / 2)

  const verts = []
  for (let i = 0; i < m.value; i++)
    for (let j = 0; j < m.value; j++)
      for (let k = 0; k < m.value; k++) {
        const p = project(i, j, k)
        verts.push({ i, j, k, ...p, key: `${i},${j},${k}` })
      }
  verts.sort((a, b) => a.z - b.z)

  for (let c = 0; c < 3; c++) {
    if (!visible.value[c]) continue
    const color = cycleColors[c]
    const path = paths.value[c]
    const isAnim = playing.value && c === animCycle.value
    const limit = isAnim ? Math.min(animStep.value, path.length) : path.length

    for (let t = 0; t < limit; t++) {
      const [fi, fj, fk] = path[t]
      const dir = getDirection(fi, fj, fk, m.value, c)
      const ni = dir === 0 ? (fi + 1) % m.value : fi
      const nj = dir === 1 ? (fj + 1) % m.value : fj
      const nk = dir === 2 ? (fk + 1) % m.value : fk
      const f = project(fi, fj, fk), t2 = project(ni, nj, nk)
      const off = [{ dx: -2.5, dy: -2.5 }, { dx: 2.5, dy: 0 }, { dx: 0, dy: 2.5 }][c]
      const fx = f.x + off.dx, fy = f.y + off.dy, tx = t2.x + off.dx, ty = t2.y + off.dy
      const isWrap = (dir === 0 && ni === 0 && fi === m.value - 1) || (dir === 1 && nj === 0 && fj === m.value - 1) || (dir === 2 && nk === 0 && fk === m.value - 1)

      ctx.beginPath()
      ctx.strokeStyle = color
      ctx.lineWidth = m.value <= 5 ? 1.8 : 1
      ctx.globalAlpha = isAnim ? 0.9 : 0.5
      if (isWrap) {
        ctx.setLineDash([3, 3])
        const mx = (fx + tx) / 2, my = (fy + ty) / 2
        ctx.moveTo(fx, fy); ctx.lineTo(mx, my); ctx.stroke()
        ctx.beginPath(); ctx.moveTo(mx, my); ctx.lineTo(tx, ty); ctx.stroke()
      } else {
        ctx.setLineDash([])
        ctx.moveTo(fx, fy); ctx.lineTo(tx, ty); ctx.stroke()
        if (m.value <= 5) {
          const angle = Math.atan2(ty - fy, tx - fx)
          const hl = 6, hx = tx - (tx - fx) * 0.28, hy = ty - (ty - fy) * 0.28
          ctx.beginPath()
          ctx.moveTo(hx, hy); ctx.lineTo(hx - hl * Math.cos(angle - 0.3), hy - hl * Math.sin(angle - 0.3))
          ctx.moveTo(hx, hy); ctx.lineTo(hx - hl * Math.cos(angle + 0.3), hy - hl * Math.sin(angle + 0.3))
          ctx.stroke()
        }
      }
      ctx.setLineDash([])
      ctx.globalAlpha = 1
    }
  }

  const nodeR = m.value <= 3 ? 5.5 : m.value <= 5 ? 4 : m.value <= 7 ? 2.8 : 2
  for (const v of verts) {
    const r = nodeR * v.scale * zoom.value
    const isH = hoveredVertex.value === v.key
    ctx.beginPath()
    ctx.arc(v.x, v.y, r, 0, Math.PI * 2)
    ctx.fillStyle = showFibers.value ? fiberColor(v.i, v.j, v.k) : (isH ? '#FFF' : '#14142e')
    ctx.fill()
    ctx.strokeStyle = isH ? '#E85D50' : (showFibers.value ? fiberColor(v.i, v.j, v.k) : '#3a3a5a')
    ctx.lineWidth = isH ? 2 : 1
    ctx.stroke()
    if (m.value <= 5) {
      ctx.fillStyle = isH ? '#FFF' : '#888'
      ctx.font = `${Math.max(8, 10 * v.scale * zoom.value)}px monospace`
      ctx.textAlign = 'center'
      ctx.textBaseline = 'bottom'
      ctx.fillText(`${v.i}${v.j}${v.k}`, v.x, v.y - r - 1)
    }
  }

  if (playing.value && animStep.value >= 0 && animStep.value < total.value && paths.value[animCycle.value][animStep.value]) {
    const cur = paths.value[animCycle.value][animStep.value]
    const p = project(cur[0], cur[1], cur[2])
    ctx.beginPath()
    ctx.arc(p.x, p.y, (nodeR + 4) * zoom.value, 0, Math.PI * 2)
    ctx.strokeStyle = cycleColors[animCycle.value]
    ctx.lineWidth = 2.5
    ctx.stroke()
  }
  ctx.restore()
}

function handleMouseDown(e) {
  dragging.value = true
  lastMouse.value = { x: e.clientX, y: e.clientY }
}

function handleMouseMove(e) {
  if (dragging.value && lastMouse.value) {
    rotY.value += (e.clientX - lastMouse.value.x) * 0.008
    rotX.value = Math.max(-1.2, Math.min(1.2, rotX.value - (e.clientY - lastMouse.value.y) * 0.008))
    lastMouse.value = { x: e.clientX, y: e.clientY }
  }
  const canvas = canvasRef.value
  if (!canvas) return
  const rect = canvas.getBoundingClientRect()
  const mx = e.clientX - rect.left - canvas.width / 2, my = e.clientY - rect.top - canvas.height / 2
  let closest = null, minDist = m.value <= 5 ? 18 : 10
  for (let i = 0; i < m.value; i++)
    for (let j = 0; j < m.value; j++)
      for (let k = 0; k < m.value; k++) {
        const p = project(i, j, k)
        const d = Math.hypot(p.x - mx, p.y - my)
        if (d < minDist) { minDist = d; closest = `${i},${j},${k}` }
      }
  hoveredVertex.value = closest
}

function handleMouseUp() {
  dragging.value = false
  lastMouse.value = null
}

function handleMouseLeave() {
  handleMouseUp()
  hoveredVertex.value = null
}

function handleWheel(e) {
  e.preventDefault()
  zoom.value = Math.max(0.3, Math.min(2.5, zoom.value - e.deltaY * 0.001))
}

function setM(value) {
  m.value = value
  playing.value = false
  animStep.value = -1
  visible.value = [true, false, false]
  zoom.value = 1
}

function toggleCycle(index) {
  visible.value = [...visible.value]
  visible.value[index] = !visible.value[index]
}

function toggleFibers() {
  showFibers.value = !showFibers.value
}

function setAnimCycle(index) {
  animCycle.value = index
  playing.value = false
  animStep.value = -1
}

function togglePlay() {
  if (playing.value) {
    playing.value = false
    animStep.value = -1
    visible.value = [true, true, true]
  } else {
    visible.value = [animCycle.value === 0, animCycle.value === 1, animCycle.value === 2]
    playing.value = true
    animStep.value = 0
  }
}

// Watchers
watch([m, visible, hoveredVertex, animStep, animCycle, playing, zoom, showFibers], () => {
  draw()
}, { deep: true })

watch(playing, (newValue) => {
  if (!newValue) {
    if (animInterval.value) {
      clearInterval(animInterval.value)
      animInterval.value = null
    }
    return
  }
  animStep.value = 0
  const speed = m.value <= 3 ? 280 : m.value <= 5 ? 60 : 15
  animInterval.value = setInterval(() => {
    if (animStep.value >= total.value) {
      playing.value = false
      animStep.value = -1
      if (animInterval.value) {
        clearInterval(animInterval.value)
        animInterval.value = null
      }
      return
    }
    animStep.value++
  }, speed)
})

// Lifecycle hooks
onMounted(() => {
  draw()
})

onUnmounted(() => {
  if (animInterval.value) {
    clearInterval(animInterval.value)
  }
})
</script>

<style scoped>
.app {
  background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 50%, #2a2a2a 100%);
  color: #d0d0e0;
  min-height: 100vh;
  font-family: 'SF Mono', 'Fira Code', 'Consolas', monospace;
  font-size: 13px;
}

.header {
  padding: 20px 24px 0;
  max-width: 1000px;
  margin: 0 auto;
}

.header-content {
  display: flex;
  align-items: baseline;
  gap: 12px;
  flex-wrap: wrap;
}

.title {
  font-size: 20px;
  font-weight: 700;
  color: #fff;
  margin: 0;
}

.subtitle {
  font-size: 11px;
  color: #444;
}

.description {
  font-size: 12px;
  color: #444;
  margin: 4px 0 14px;
}

.tabs {
  display: flex;
  gap: 2;
  margin-bottom: 14px;
  border-bottom: 1px solid #1a1a2e;
  padding-bottom: 0;
}

.tab-button {
  padding: 7px 14px;
  border: none;
  border-bottom: 2px solid transparent;
  background: transparent;
  color: #555;
  cursor: pointer;
  font-size: 12px;
  font-family: inherit;
}

.tab-button.active {
  color: #fff;
  border-bottom: 2px solid #ccc;
}

.main {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 24px 40px;
}

.visualization {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}

.canvas-container {
  position: relative;
}

canvas {
  background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 100%);
  border: 1px solid #333333;
  border-radius: 6px;
  cursor: grab;
  display: block;
  box-shadow: 0 0 20px rgba(255, 255, 255, 0.1);
}

canvas.dragging {
  cursor: grabbing;
}

.vertex-info {
  position: absolute;
  top: 10px;
  right: 10px;
  background: #101028ee;
  border: 1px solid #28284a;
  border-radius: 5;
  padding: 10px 14px;
  font-size: 12px;
  line-height: 1.9;
}

.vertex-coords {
  font-weight: 700;
  font-size: 14px;
  color: #fff;
  margin-bottom: 2px;
}

.vertex-s {
  font-weight: 400;
  font-size: 11px;
  color: #555;
  margin-left: 8px;
}

.vertex-dir {
  display: flex;
  align-items: center;
}

.controls {
  flex: 1;
  min-width: 250px;
}

.control-panel {
  background: linear-gradient(135deg, #1a1a1a 0%, #2a2a2a 100%);
  border: 1px solid #333333;
  border-radius: 6px;
  padding: 14px;
  margin-bottom: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
  transition: all 0.3s ease;
}

.panel-title {
  font-size: 10px;
  color: #444;
  text-transform: uppercase;
  letter-spacing: 1.2px;
  margin-bottom: 8px;
}

.m-buttons {
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
  max-height: 120px;
  overflow-y: auto;
  padding-right: 4px;
}

.m-buttons::-webkit-scrollbar {
  width: 6px;
}

.m-buttons::-webkit-scrollbar-track {
  background: #1a1a1a;
  border-radius: 3px;
}

.m-buttons::-webkit-scrollbar-thumb {
  background: #444444;
  border-radius: 3px;
}

.m-buttons::-webkit-scrollbar-thumb:hover {
  background: #555555;
}

.m-button {
  padding: 5px 12px;
  border: 1px solid #333333;
  background: linear-gradient(135deg, #1a1a1a 0%, #2a2a2a 100%);
  color: #aaaaaa;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  font-family: monospace;
  font-weight: 400;
  transition: all 0.2s ease;
}

.m-button:hover {
  border: 1px solid #555555;
  background: linear-gradient(135deg, #2a2a2a 0%, #3a3a3a 100%);
  color: #ffffff;
}

.m-button.active {
  border: 1px solid #ffffff;
  background: linear-gradient(135deg, #3a3a3a 0%, #4a4a4a 100%);
  color: #ffffff;
  font-weight: 700;
  box-shadow: 0 0 10px rgba(255, 255, 255, 0.2);
}

.verification {
  margin-top: 8px;
  font-size: 11px;
  color: #aaaaaa;
}

.verification.valid {
  color: #ffffff;
}

.cycle-controls {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.cycle-label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
}

.cycle-checkbox {
  width: 14px;
  height: 14px;
  border-radius: 3px;
  border: 2px solid #666;
  background: transparent;
}

.cycle-checkbox.active {
  background: #666;
}

.cycle-color {
  font-weight: 600;
}

.cycle-color.h0 {
  color: #ffffff;
}

.cycle-color.h1 {
  color: #aaaaaa;
}

.cycle-color.h2 {
  color: #666666;
}

.cycle-length {
  color: #444;
  font-size: 11px;
}

.cycle-length.invalid {
  color: #D94040;
}

.fiber-label {
  color: #666;
}

.trace-controls {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.cycle-buttons {
  display: flex;
  gap: 4px;
}

.trace-button {
  padding: 5px 12px;
  border: 1px solid #333333;
  background: linear-gradient(135deg, #1a1a1a 0%, #2a2a2a 100%);
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  font-family: monospace;
  font-weight: 400;
  transition: all 0.2s ease;
}

.trace-button:hover {
  border: 1px solid #555555;
  background: linear-gradient(135deg, #2a2a2a 0%, #3a3a3a 100%);
}

.trace-button.active {
  font-weight: 700;
  box-shadow: 0 0 10px rgba(255, 255, 255, 0.2);
}

.play-button {
  padding: 5px 12px;
  border: 1px solid #333333;
  background: linear-gradient(135deg, #1a1a1a 0%, #2a2a2a 100%);
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  font-family: monospace;
  font-weight: 400;
  width: 100%;
  transition: all 0.2s ease;
}

.play-button:hover {
  border: 1px solid #555555;
  background: linear-gradient(135deg, #2a2a2a 0%, #3a3a3a 100%);
}

.play-button.active {
  border: 1px solid #ffffff;
  background: linear-gradient(135deg, #3a3a3a 0%, #4a4a4a 100%);
  font-weight: 700;
  box-shadow: 0 0 10px rgba(255, 255, 255, 0.2);
}

.animation-info {
  font-size: 11px;
  color: #555;
  text-align: center;
  margin-top: 6px;
}

.legend {
  font-size: 11px;
  color: #555;
  line-height: 1.8;
}

.rules {
  max-width: 620px;
}

.rules-content {
  background: linear-gradient(135deg, #1a1a1a 0%, #2a2a2a 100%);
  border: 1px solid #333333;
  border-radius: 6px;
  padding: 20px;
  margin-bottom: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

.rules-title {
  font-size: 14px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 10px;
}

.rules-description {
  color: #888;
  line-height: 1.7;
  margin: 0 0 14px;
  font-size: 12px;
}

.cycle-rules {
  margin-bottom: 14px;
  padding: 14px;
  border-radius: 5;
}

.cycle-rules-title {
  font-weight: 700;
  margin-bottom: 6px;
}

.cycle-rules-title.h0 {
  color: #D94040;
}

.cycle-rules-title.h1 {
  color: #3B7DD8;
}

.cycle-rules-title.h2 {
  color: #2EA852;
}

.rules-list {
  color: #bbb;
  line-height: 2;
  font-size: 12px;
}

.rule-condition {
  color: #666;
}

.rules-note {
  color: #555;
  font-size: 11px;
  margin: 10px 0 0;
  line-height: 1.6;
}

.proof {
  max-width: 620px;
}

.proof-content {
  background: linear-gradient(135deg, #1a1a1a 0%, #2a2a2a 100%);
  border: 1px solid #333333;
  border-radius: 6px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

.proof-title {
  font-size: 14px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 10px;
}

.proof-steps {
  color: #999;
  line-height: 1.8;
  font-size: 12px;
}

.proof-step {
  margin: 0 0 12px;
}

.step-number {
  color: #ccc;
}

.proof-note {
  margin: 0 0 0;
  color: #666;
  border-top: 1px solid #1a1a2e;
  padding-top: 12px;
}
</style>