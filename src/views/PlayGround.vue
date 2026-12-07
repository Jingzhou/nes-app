<template>
    <div class="playGround">
        <header class="topBar">
            <button class="iconBtn" aria-label="返回" @click="goBack">
                <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M15 5l-7 7 7 7" />
                </svg>
            </button>
            <div class="title">
                <span class="titleName">{{ romCode }}</span>
                <span class="titleSub">NES · FC</span>
            </div>
            <div class="barActions">
                <button
                    class="iconBtn"
                    :class="{ on: !muted }"
                    :aria-pressed="muted"
                    :aria-label="muted ? '取消静音' : '静音'"
                    @click="setGain"
                >
                    <svg viewBox="0 0 24 24" aria-hidden="true">
                        <path d="M4 9v6h4l5 4V5L8 9H4z" />
                        <template v-if="!muted">
                            <path d="M16.5 8.5a5 5 0 010 7" />
                            <path d="M19 6a8.5 8.5 0 010 12" />
                        </template>
                        <path v-else d="M16 9l5 6M21 9l-5 6" />
                    </svg>
                </button>
                <button class="iconBtn" aria-label="设置" @click="showAction">
                    <svg viewBox="0 0 24 24" aria-hidden="true">
                        <path d="M4 7h10M18 7h2M4 17h4M12 17h8" />
                        <circle cx="16" cy="7" r="2" />
                        <circle cx="10" cy="17" r="2" />
                    </svg>
                </button>
            </div>
        </header>

        <main class="stage">
            <div class="console">
                <div class="bezel">
                    <div class="screen">
                        <nes-vue
                            label="点击开始游戏"
                            ref="nesRef"
                            :gain="gain"
                            width="100%"
                            class="nesWrap"
                            height="100%"
                            :url="`${config.serverUrl}/romStatic/rom/${romCode}.nes`"
                        />
                    </div>
                    <span class="scanlines" aria-hidden="true"></span>
                </div>
                <div class="systemRow">
                    <button
                        class="sysBtn"
                        :class="{ pressed: keyActive.START }"
                        v-gamepad:touch="'START'"
                        @touchstart="tapStart('START')"
                        @touchend="tapEnd('START')"
                        @touchcancel="tapEnd('START')"
                    >
                        START
                    </button>
                    <button
                        class="sysBtn"
                        :class="{ pressed: keyActive.SELECT }"
                        v-gamepad:touch="'SELECT'"
                        @touchstart="tapStart('SELECT')"
                        @touchend="tapEnd('SELECT')"
                        @touchcancel="tapEnd('SELECT')"
                    >
                        SELECT
                    </button>
                </div>
            </div>
        </main>

        <footer class="controls">
            <div class="padZone" @touchstart="padStart" @touchmove="padMove" @touchend="padEnd" @touchcancel="padEnd">
                <div ref="padEl" class="pad" :class="{ active: pressed.length }">
                    <div class="crossH"></div>
                    <div class="crossV"></div>
                    <div class="knob" :style="{ transform: `translate(${knob.x}%, ${knob.y}%)` }"></div>
                </div>
            </div>
            <div class="btnZone">
                <button
                    class="comboBtn"
                    :class="{ pressed: keyActive.AB }"
                    v-gamepad:touch="['A', 'B']"
                    @touchstart="tapStart('AB')"
                    @touchend="tapEnd('AB')"
                    @touchcancel="tapEnd('AB')"
                >
                    A + B
                </button>
                <div class="abRow">
                    <button
                        class="roundBtn b"
                        :class="{ pressed: keyActive.B }"
                        v-gamepad:touch="'B'"
                        @touchstart="tapStart('B')"
                        @touchend="tapEnd('B')"
                        @touchcancel="tapEnd('B')"
                    >
                        B
                    </button>
                    <button
                        class="roundBtn a"
                        :class="{ pressed: keyActive.A }"
                        v-gamepad:touch="'A'"
                        @touchstart="tapStart('A')"
                        @touchend="tapEnd('A')"
                        @touchcancel="tapEnd('A')"
                    >
                        A
                    </button>
                </div>
            </div>
        </footer>

        <van-action-sheet
            v-model:show="show"
            cancel-text="取消"
            :actions="actions"
            @select="onSelect"
            @close="onClose"
        />
    </div>
</template>

<script setup>
import { NesVue, nes, vGamepad } from 'nes-vue'
import { showNotify } from 'vant'
import 'vant/es/notify/style'
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import config from '../config/index'

const query = useRoute().query
const router = useRouter()
const romCode = ref(query.code)
const nesRef = ref(null)
const show = ref(false)
const gain = ref('50')
const muted = computed(() => gain.value === '0')
// 只用于按键视觉反馈（实际按键由 v-gamepad 指令下发）
const keyActive = reactive({})
const tapStart = name => {
    keyActive[name] = true
}
const tapEnd = name => {
    keyActive[name] = false
}
const goBack = () => {
    nesRef.value && nesRef.value.stop()
    router.back()
}

// 左侧摇杆：整块半屏可触摸，横纵轴各自过死区就按下该方向（向右下= RIGHT+DOWN 同时触发），摇杆帽跟手
const DPAD_INDEX = { UP: 4, DOWN: 5, LEFT: 6, RIGHT: 7 }
// 摇杆帽尺寸，位移上限 = 摇杆盘半径 - 帽半径，帽不越出盘面
const KNOB_SIZE = 64
const padEl = ref(null)
const pressed = ref([])
const knob = reactive({ x: 0, y: 0 })
const pad = { x: 0, y: 0, radius: 72, dead: 26, axis: 15 }
let padTouch = null

const padButton = (name, down) => {
    if (down) {
        nes.buttonDown(1, DPAD_INDEX[name])
    } else {
        nes.buttonUp(1, DPAD_INDEX[name])
    }
}

const moveTo = cur => {
    const prev = pressed.value
    if (prev.length === cur.length && prev.every(name => cur.includes(name))) {
        return
    }
    prev.forEach(name => {
        if (!cur.includes(name)) {
            padButton(name, false)
        }
    })
    cur.forEach(name => {
        if (!prev.includes(name)) {
            padButton(name, true)
        }
    })
    pressed.value = cur
}

const measurePad = () => {
    const el = padEl.value
    if (!el) {
        return
    }
    const rect = el.getBoundingClientRect()
    pad.x = rect.left + rect.width / 2
    pad.y = rect.top + rect.height / 2
    pad.radius = rect.width / 2
    pad.dead = rect.width * 0.18 // 小于此半径不响应
    pad.axis = rect.width * 0.1 // 单轴超过此位移才算该方向，够小才能斜着推也同时触发两向
}

const moveKnob = (x, y) => {
    const dx = x - pad.x
    const dy = y - pad.y
    const len = Math.hypot(dx, dy)
    const limit = pad.radius - KNOB_SIZE / 2
    const scale = len > limit ? limit / len : 1
    knob.x = ((dx * scale) / KNOB_SIZE) * 100
    knob.y = ((dy * scale) / KNOB_SIZE) * 100
}

const dirsAt = (x, y) => {
    const dx = x - pad.x
    const dy = y - pad.y
    if (Math.hypot(dx, dy) < pad.dead) {
        return []
    }
    const dirs = []
    if (Math.abs(dx) > pad.axis) {
        dirs.push(dx > 0 ? 'RIGHT' : 'LEFT')
    }
    if (Math.abs(dy) > pad.axis) {
        dirs.push(dy > 0 ? 'DOWN' : 'UP')
    }
    return dirs
}

const padStart = event => {
    if (padTouch !== null) {
        return
    }
    const touch = event.changedTouches[0]
    if (!touch) {
        return
    }
    measurePad()
    padTouch = touch.identifier
    moveKnob(touch.clientX, touch.clientY)
    moveTo(dirsAt(touch.clientX, touch.clientY))
}

const padMove = event => {
    if (padTouch === null) {
        return
    }
    const touch = Array.from(event.touches).find(item => item.identifier === padTouch)
    if (!touch) {
        return
    }
    moveKnob(touch.clientX, touch.clientY)
    moveTo(dirsAt(touch.clientX, touch.clientY))
}

const padEnd = event => {
    if (padTouch === null) {
        return
    }
    const touch = event.changedTouches[0]
    if (touch && touch.identifier !== padTouch) {
        return
    }
    padTouch = null
    knob.x = 0
    knob.y = 0
    moveTo([])
}
const showAction = () => {
    nesRef.value.pause()
    show.value = true
}
// 存档
const save = () => {
    nesRef.value.save(romCode.value)
    showNotify({ type: 'success', message: '存档成功' })
    nesRef.value.play()
}
// 读档
const load = () => {
    const request = window.indexedDB.open('nes-vue', 1) // 打开数据库
    // 打开成功
    request.onsuccess = function (event) {
        const db = event.target.result
        const objectStoreName = 'save_data'
        // 通过事务从指定的对象仓库中获取所有记录
        const transaction = db.transaction([objectStoreName], 'readonly')
        const store = transaction.objectStore(objectStoreName)
        const getAllRequest = store.getAll()

        getAllRequest.onsuccess = function (event) {
            const data = event.target.result // 获取返回结果
            const item = data.find(i => i.id === romCode.value)
            if (item) {
                // 有存档
                nesRef.value.load(romCode.value)
                showNotify({ type: 'success', message: '读档成功' })
            } else {
                // 无存档
                showNotify({ type: 'success', message: '暂无存档' })
            }
            nesRef.value.play()
        }
    }
}
// 重启游戏
const reset = () => {
    showNotify({ type: 'success', message: '游戏已重启' })
    nesRef.value.reset()
}
// 静音开关
const setGain = () => {
    if (gain.value === '0') {
        gain.value = '50'
        showNotify({ type: 'success', message: '静音-关' })
    } else {
        gain.value = '0'
        showNotify({ type: 'success', message: '静音-开' })
    }
    nesRef.value.play()
}

const actions = [
    { name: '存档', callback: save },
    { name: '读档', callback: load },
    { name: '重启游戏', callback: reset },
    { name: '静音(开/关)', callback: setGain },
]
const onSelect = () => {
    show.value = false
}
const onClose = () => {
    nesRef.value.play()
}

// 处理双击长按后出现放大镜的逻辑
let lastTouch = 0
let doubleTapTimer = 0

const handleTouchStart = event => {
    // 如果是长按，阻止默认行为
    if (event.touches.length > 1 || (doubleTapTimer && new Date() - lastTouch < 200)) {
        event.preventDefault()
    }
}

const handleTouchEnd = () => {
    // 记录每次触摸结束的时间
    lastTouch = new Date()
    // 如果两次触摸结束的时间间隔小于200ms，认为是双击
    if (doubleTapTimer) {
        clearTimeout(doubleTapTimer)
        // 执行自定义的双击事件处理逻辑
    } else {
        // 设置双击计时器
        doubleTapTimer = setTimeout(function () {
            // 执行自定义的单击事件处理逻辑
            doubleTapTimer = 0
        }, 200)
    }
}
onMounted(() => {
    // 添加事件监听器
    document.addEventListener('touchstart', handleTouchStart, { passive: false })
    document.addEventListener('touchend', handleTouchEnd, { passive: false })
})

onBeforeUnmount(() => {
    // 移除事件监听器
    document.removeEventListener('touchstart', handleTouchStart, { passive: false })
    document.removeEventListener('touchend', handleTouchEnd, { passive: false })
})
</script>

<style lang="less">
.playGround {
    --bg: #0a0f1c;
    --panel: #131a2b;
    --panel-2: #1a2338;
    --line: rgba(255, 255, 255, 0.14);
    --text: #e9eef9;
    --muted: #8a96ae;
    --red: #e54545;
    --red-deep: #a32020;
    --blue: #3d8bfd;
    --blue-deep: #1f5fbf;

    display: flex;
    flex-direction: column;
    box-sizing: border-box;
    height: 100vh;
    height: 100dvh;
    overflow: hidden;
    color: var(--text);
    background: radial-gradient(1200px 500px at 50% -10%, rgba(61, 139, 253, 0.16), transparent 70%),
        linear-gradient(180deg, #0b1120 0%, #070b15 100%);
    font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Microsoft YaHei', sans-serif;
    text-align: center;
    -webkit-tap-highlight-color: transparent;
    user-select: none;

    .topBar {
        flex: 0 0 auto;
        display: flex;
        align-items: center;
        gap: 8px;
        height: 52px;
        padding: 0 10px;
        padding-top: env(safe-area-inset-top);
        box-sizing: content-box;
        background: rgba(10, 15, 28, 0.82);
        border-bottom: 1px solid var(--line);
        backdrop-filter: blur(12px);
    }

    .iconBtn {
        display: grid;
        place-items: center;
        width: 44px;
        height: 44px;
        padding: 0;
        color: var(--text);
        background: transparent;
        border: 0;
        border-radius: 10px;
        cursor: pointer;
        transition: background 0.15s ease, transform 0.1s ease;

        svg {
            width: 22px;
            height: 22px;
            fill: none;
            stroke: currentColor;
            stroke-width: 2;
            stroke-linecap: round;
            stroke-linejoin: round;
        }

        &:active {
            background: rgba(255, 255, 255, 0.1);
            transform: scale(0.96);
        }

        &.on {
            color: var(--blue);
        }
    }

    .barActions {
        flex: 0 0 auto;
        display: flex;
        align-items: center;
        gap: 2px;
    }

    .title {
        flex: 1 1 auto;
        min-width: 0;
        display: flex;
        flex-direction: column;
        align-items: flex-start;
        line-height: 1.25;
    }

    .titleName {
        max-width: 100%;
        overflow: hidden;
        font-size: 15px;
        font-weight: 600;
        white-space: nowrap;
        text-overflow: ellipsis;
    }

    .titleSub {
        font-family: 'Press Start 2P', monospace;
        font-size: 7px;
        letter-spacing: 2px;
        color: var(--muted);
    }

    .stage {
        flex: 1 1 auto;
        min-height: 0;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 8px 10px 2px;
    }

    .console {
        width: 100%;
        max-width: 520px;
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 12px;
    }

    .bezel {
        position: relative;
        box-sizing: border-box;
        width: 100%;
        max-width: 520px;
        padding: 8px;
        background: #05070d;
        border: 1px solid var(--line);
        border-radius: 14px;
        box-shadow: 0 18px 40px rgba(0, 0, 0, 0.55), inset 0 0 0 1px rgba(255, 255, 255, 0.04);
    }

    .screen {
        position: relative;
        width: 100%;
        aspect-ratio: 16 / 15;
        max-height: 100%;
        overflow: hidden;
        background: #000;
        border-radius: 8px;

        .nesWrap {
            border-radius: 8px;
        }

        /* nes-vue 自带的等比缩放公式有 bug（宽 = 高 + 比例），
           这里强制画布铺满 16:15 屏幕区，像素按整数放大更清晰 */
        canvas {
            display: block;
            width: 100% !important;
            height: 100% !important;
            image-rendering: pixelated;
        }
    }

    .scanlines {
        position: absolute;
        inset: 8px;
        border-radius: 8px;
        pointer-events: none;
        background: repeating-linear-gradient(
            180deg,
            rgba(0, 0, 0, 0.16) 0px,
            rgba(0, 0, 0, 0.16) 1px,
            transparent 1px,
            transparent 3px
        );
        opacity: 0.55;
    }

    .systemRow {
        flex: 0 0 auto;
        display: flex;
        justify-content: center;
        gap: 14px;
        padding: 0 0 4px;
    }

    .sysBtn,
    .comboBtn,
    .roundBtn {
        font-family: 'Press Start 2P', monospace;
        color: var(--text);
        border: 1px solid var(--line);
        cursor: pointer;
        transition: transform 0.08s ease, box-shadow 0.12s ease, filter 0.12s ease;
        -webkit-tap-highlight-color: transparent;
    }

    .sysBtn {
        min-width: 108px;
        height: 44px;
        font-size: 9px;
        letter-spacing: 1px;
        background: linear-gradient(180deg, var(--panel-2), #121a2b);
        border-radius: 10px;
        box-shadow: 0 3px 0 #05070d;

        &:active,
        &.pressed {
            background: linear-gradient(180deg, #202b44, #161e30);
            box-shadow: 0 1px 0 #05070d, inset 0 2px 6px rgba(0, 0, 0, 0.5);
            transform: translateY(2px);
        }
    }

    .controls {
        flex: 0 0 auto;
        display: flex;
        align-items: center;
        height: 196px;
        padding: 0 6px calc(10px + env(safe-area-inset-bottom));
        box-sizing: content-box;
        border-top: 1px solid var(--line);
        background: linear-gradient(180deg, rgba(19, 26, 43, 0.6), rgba(7, 11, 21, 0.9));
    }

    .padZone {
        flex: 1 1 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        height: 100%;
        touch-action: none;
    }

    .pad {
        position: relative;
        box-sizing: border-box;
        width: 152px;
        height: 152px;
        background: radial-gradient(circle at 50% 40%, #182238 0%, #0d1424 70%);
        border: 1px solid var(--line);
        border-radius: 50%;
        box-shadow: 0 10px 24px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.06);
        transition: box-shadow 0.15s ease;

        &.active {
            box-shadow: 0 10px 24px rgba(0, 0, 0, 0.55), inset 0 0 24px rgba(61, 139, 253, 0.18);
        }

        .crossH,
        .crossV {
            position: absolute;
            background: rgba(255, 255, 255, 0.06);
            border-radius: 2px;
        }

        .crossH {
            top: 50%;
            left: 12%;
            right: 12%;
            height: 2px;
            margin-top: -1px;
        }

        .crossV {
            top: 12%;
            bottom: 12%;
            left: 50%;
            width: 2px;
            margin-left: -1px;
        }

        .knob {
            position: absolute;
            top: 50%;
            left: 50%;
            box-sizing: border-box;
            width: 64px;
            height: 64px;
            margin: -32px 0 0 -32px;
            background: radial-gradient(circle at 34% 28%, #8cc4ff 0%, var(--blue) 48%, var(--blue-deep) 100%);
            border: 1px solid rgba(255, 255, 255, 0.35);
            border-radius: 50%;
            box-shadow: 0 6px 14px rgba(0, 0, 0, 0.5), inset 0 1px 2px rgba(255, 255, 255, 0.5);
            will-change: transform;
        }
    }

    .btnZone {
        flex: 1 1 50%;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        gap: 18px;
        height: 100%;
    }

    .comboBtn {
        min-width: 124px;
        height: 42px;
        padding: 0 18px;
        font-size: 9px;
        letter-spacing: 1px;
        background: linear-gradient(180deg, var(--panel-2), #121a2b);
        border-radius: 21px;
        box-shadow: 0 3px 0 #05070d;

        &:active,
        &.pressed {
            box-shadow: 0 1px 0 #05070d, inset 0 2px 6px rgba(0, 0, 0, 0.5);
            transform: translateY(2px);
        }
    }

    .abRow {
        display: flex;
        gap: 20px;
        align-items: center;
    }

    .roundBtn {
        display: grid;
        place-items: center;
        width: 68px;
        height: 68px;
        padding: 0;
        font-size: 12px;
        border-radius: 50%;
        box-shadow: 0 5px 0 var(--red-deep), 0 8px 18px rgba(0, 0, 0, 0.5);

        &.a {
            background: radial-gradient(circle at 34% 28%, #ff9a8f 0%, var(--red) 46%, var(--red-deep) 100%);
            transform: translateY(-12px);
        }

        &.b {
            background: radial-gradient(circle at 34% 28%, #9ec6ff 0%, var(--blue) 46%, var(--blue-deep) 100%);
            box-shadow: 0 5px 0 var(--blue-deep), 0 8px 18px rgba(0, 0, 0, 0.5);
        }

        &:active,
        &.pressed {
            box-shadow: 0 1px 0 rgba(0, 0, 0, 0.6), inset 0 2px 8px rgba(0, 0, 0, 0.35);
            transform: translateY(3px) scale(0.97);

            &.a {
                transform: translateY(-9px) scale(0.97);
            }
        }
    }
}

@media (max-height: 700px) {
    .playGround {
        .controls {
            height: 188px;
        }

        .pad {
            width: 132px;
            height: 132px;
        }

        .roundBtn {
            width: 60px;
            height: 60px;
        }
    }
}

/* Vant ActionSheet 会 teleport 到 body，这个 style 块是全局的，正好覆盖它 */
.van-overlay {
    background: rgba(3, 6, 14, 0.72);
}

.van-action-sheet {
    background: #131a2b;
    color: #e9eef9;
    border-top-left-radius: 16px;
    border-top-right-radius: 16px;
}

.van-action-sheet__item,
.van-action-sheet__cancel {
    height: 54px;
    font-size: 16px;
    background: #131a2b;
    color: #e9eef9;
    line-height: 54px;
}

.van-action-sheet__item:active,
.van-action-sheet__cancel:active {
    background: #1a2338;
}

.van-action-sheet__cancel {
    color: #8a96ae;
}

.van-action-sheet__gap {
    height: 8px;
    background: #070b15;
}

.van-action-sheet__header {
    color: #e9eef9;
    font-size: 12px;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    padding: 14px 0;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.van-action-sheet__item:not(:last-child)::after {
    border-color: rgba(255, 255, 255, 0.06);
}

@media (prefers-reduced-motion: reduce) {
    .playGround {
        .sysBtn,
        .comboBtn,
        .roundBtn,
        .iconBtn,
        .pad {
            transition: none;
        }
    }
}
</style>
