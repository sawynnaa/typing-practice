<script setup lang="ts">
import { ref, onMounted, computed, watch } from 'vue'
import { wordList } from './data'

// 每组词组的数量
const WORDS_PER_GROUP = 20

// 当前词组列表
const words = ref<string[]>([])
// 当前词组索引
const currentIndex = ref(0)
// 用户输入
const userInput = ref('')
// 开始时间
const startTime = ref<number | null>(null)
// 结束时间
const endTime = ref<number | null>(null)
// 是否完成
const isFinished = ref(false)
// 输入框引用
const inputRef = ref<HTMLInputElement | null>(null)
// 错误提示
const showError = ref(false)

// 当前词组
const currentWord = computed(() => words.value[currentIndex.value] || '')

// 总字数
const totalChars = computed(() => {
  return words.value.reduce((sum, word) => sum + word.length, 0)
})

// 打字速度(每分钟多少字)
const charsPerMinute = computed(() => {
  if (!startTime.value || !endTime.value) return 0
  const minutes = (endTime.value - startTime.value) / 1000 / 60
  return Math.round(totalChars.value / minutes)
})

// 打乱数组顺序
function shuffleArray<T>(array: T[]): T[] {
  const newArray = [...array]
  for (let i = newArray.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[newArray[i], newArray[j]] = [newArray[j], newArray[i]]
  }
  return newArray
}

// 初始化词组
function initWords() {
  const shuffled = shuffleArray(wordList)
  words.value = shuffled.slice(0, WORDS_PER_GROUP)
  currentIndex.value = 0
  userInput.value = ''
  startTime.value = null
  endTime.value = null
  isFinished.value = false
  showError.value = false

  // 聚焦输入框
  setTimeout(() => {
    inputRef.value?.focus()
  }, 100)
}

// 监听用户输入，自动提交
watch(userInput, (newValue) => {
  // 如果已完成，不处理
  if (isFinished.value) return

  // 记录开始时间
  if (startTime.value === null && newValue.length > 0) {
    startTime.value = Date.now()
  }

  // 检查输入是否正确
  if (newValue === currentWord.value) {
    // 输入正确，自动提交
    showError.value = false
    currentIndex.value++
    userInput.value = ''

    // 检查是否完成所有词组
    if (currentIndex.value >= words.value.length) {
      endTime.value = Date.now()
      isFinished.value = true
    }
  } else if (newValue.length > 0) {
    // 检查是否输入错误（输入的内容不是当前词组的前缀）
    if (!currentWord.value.startsWith(newValue)) {
      showError.value = true
    } else {
      showError.value = false
    }
  } else {
    showError.value = false
  }
})

// 重新开始
function restart() {
  initWords()
}

// 组件挂载时初始化
onMounted(() => {
  initWords()
})
</script>

<template>
  <div class="max-w-[1000px] mx-auto">
    <div class="text-center mb-[48px]">
      <h1 class="text-[36px] font-bold mb-[8px] color-[#0a0a0a] tracking-tight">中文打字练习</h1>
    </div>

    <div v-if="!isFinished" class="game-area">
      <!-- 进度显示 -->
      <div class="mb-[40px]">
        <div class="progress-bar">
          <div class="progress-fill" :style="{ width: `${(currentIndex / WORDS_PER_GROUP) * 100}%` }"></div>
        </div>
        <div class="text-center color-[#737373] text-[14px] font-medium">{{ currentIndex }} / {{ WORDS_PER_GROUP }}</div>
      </div>

      <!-- 词组显示区域 -->
      <div class="words-display">
        <div
          v-for="(word, index) in words"
          :key="index"
          class="word-item"
          :class="{
            'word-active': index === currentIndex,
            'word-completed': index < currentIndex,
            'word-pending': index > currentIndex
          }"
        >
          {{ word }}
        </div>
      </div>

      <!-- 输入区域 -->
      <div class="text-center">
        <div class="mb-[24px] flex flex-col gap-[8px] items-center">
          <span class="color-[#737373] text-[14px] font-medium uppercase tracking-wide">当前词组</span>
          <span class="text-[32px] font-bold color-[#0a0a0a] tracking-tight">{{ currentWord }}</span>
        </div>
        <div class="mb-[12px]">
          <input
            ref="inputRef"
            v-model="userInput"
            type="text"
            class="word-input"
            :class="{ 'input-error': showError }"
            placeholder="开始输入..."
            autocomplete="off"
          />
        </div>
        <p class="color-[#a3a3a3] text-[14px]">输入正确后会自动跳转到下一个词组</p>
      </div>
    </div>

    <!-- 完成页面 -->
    <div v-else class="flex justify-center items-center">
      <div class="result-card">
        <div class="result-icon">✓</div>
        <h2 class="text-[28px] font-bold color-[#0a0a0a] mb-[40px] tracking-tight">练习完成</h2>
        <div class="result-stats">
          <div class="flex flex-col items-center gap-[8px]">
            <div class="text-[36px] font-bold color-[#0a0a0a] leading-none tracking-tight">{{ charsPerMinute }}</div>
            <div class="text-[13px] color-[#737373] font-medium uppercase tracking-wide">字/分钟</div>
          </div>
          <div class="stat-divider"></div>
          <div class="flex flex-col items-center gap-[8px]">
            <div class="text-[36px] font-bold color-[#0a0a0a] leading-none tracking-tight">{{ totalChars }}</div>
            <div class="text-[13px] color-[#737373] font-medium uppercase tracking-wide">总字数</div>
          </div>
          <div class="stat-divider"></div>
          <div class="flex flex-col items-center gap-[8px]">
            <div class="text-[36px] font-bold color-[#0a0a0a] leading-none tracking-tight">{{ Math.round((endTime! - startTime!) / 1000) }}</div>
            <div class="text-[13px] color-[#737373] font-medium uppercase tracking-wide">用时(秒)</div>
          </div>
        </div>
        <button class="restart-btn" @click="restart">
          <span>再来一次</span>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 游戏区域卡片 */
.game-area {
  background: white;
  border: 1px solid #e5e5e5;
  border-radius: 8px;
  padding: 48px;
  box-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
}

/* 进度条 */
.progress-bar {
  height: 6px;
  background: #f5f5f5;
  border-radius: 3px;
  overflow: hidden;
  margin-bottom: 12px;
}

.progress-fill {
  height: 100%;
  background: #0a0a0a;
  transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

/* 词组显示区域 */
.words-display {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 48px;
  padding: 24px;
  background: #fafafa;
  border: 1px solid #f5f5f5;
  border-radius: 6px;
}

.word-item {
  padding: 6px 14px;
  border-radius: 6px;
  font-size: 15px;
  font-weight: 500;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  user-select: none;
}

.word-active {
  background: #0a0a0a;
  color: white;
  transform: scale(1.05);
}

.word-completed {
  background: white;
  color: #a3a3a3;
  text-decoration: line-through;
  opacity: 0.5;
}

.word-pending {
  background: white;
  color: #404040;
  border: 1px solid #e5e5e5;
}

/* 输入框 */
.word-input {
  width: 100%;
  max-width: 480px;
  padding: 12px 16px;
  font-size: 18px;
  border: 2px solid #e5e5e5;
  border-radius: 6px;
  outline: none;
  text-align: center;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  background: white;
  color: #0a0a0a;
}

.word-input:focus {
  border-color: #0a0a0a;
  box-shadow: 0 0 0 3px rgba(0, 0, 0, 0.05);
}

.word-input.input-error {
  border-color: #ef4444;
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.1);
}

/* 结果卡片 */
.result-card {
  background: white;
  border: 1px solid #e5e5e5;
  border-radius: 8px;
  padding: 48px;
  text-align: center;
  box-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
  max-width: 600px;
  width: 100%;
}

.result-icon {
  width: 64px;
  height: 64px;
  margin: 0 auto 24px;
  background: #0a0a0a;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32px;
  font-weight: 700;
}

.result-stats {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 32px;
  margin-bottom: 40px;
  padding: 24px;
  background: #fafafa;
  border-radius: 6px;
}

.stat-divider {
  width: 1px;
  height: 40px;
  background: #e5e5e5;
}

/* 重新开始按钮 */
.restart-btn {
  padding: 12px 32px;
  font-size: 15px;
  font-weight: 600;
  color: white;
  background: #0a0a0a;
  border: 1px solid #0a0a0a;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.restart-btn:hover {
  background: #262626;
  border-color: #262626;
}

.restart-btn:active {
  transform: scale(0.98);
}

/* 响应式 */
@media (max-width: 768px) {
  .game-area {
    padding: 32px 24px;
  }

  .words-display {
    gap: 6px;
    padding: 16px;
  }

  .word-item {
    font-size: 14px;
    padding: 5px 12px;
  }

  .word-input {
    font-size: 16px;
  }

  .result-card {
    padding: 32px 24px;
  }

  .result-stats {
    flex-direction: column;
    gap: 24px;
  }

  .stat-divider {
    width: 60px;
    height: 1px;
  }
}
</style>
