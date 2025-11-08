<template>
  <div class="recursion">
    <h2>Рекурсия</h2>
    <p class="description">Функция, вызывающая саму себя</p>

    <div class="animation-container">
      <div class="recursion-tree">
        <div class="function-call root" :class="{ active: activeCall === 0 }">
          <div class="call-info">
            <span class="call-name">factorial({{ initialValue }})</span>
            <span v-if="results[0] !== null" class="result">= {{ results[0] }}</span>
          </div>
        </div>

        <div class="branches">
          <div
            v-for="(level, index) in visibleLevels"
            :key="index"
            class="level"
            :style="{ animationDelay: `${index * 0.3}s` }"
          >
            <div class="function-call" :class="{ active: activeCall === index + 1 }">
              <div class="call-info">
                <span class="call-name">factorial({{ initialValue - index - 1 }})</span>
                <span v-if="results[index + 1] !== null" class="result">= {{ results[index + 1] }}</span>
              </div>
            </div>
            <div class="connector"></div>
          </div>
        </div>

        <div v-if="showBaseCase" class="base-case">
          <div class="function-call base">
            <div class="call-info">
              <span class="call-name">factorial(0)</span>
              <span class="result">= 1</span>
            </div>
          </div>
          <div class="base-label">Базовый случай</div>
        </div>
      </div>

      <div class="code-panel">
        <div class="code-header">
          <span class="dot red"></span>
          <span class="dot yellow"></span>
          <span class="dot green"></span>
          <span class="title">recursion.js</span>
        </div>
        <pre class="code-content"><code>function factorial(n) {
  // Базовый случай
  if (n === 0) {
    return 1;
  }

  // Рекурсивный случай
  return n * factorial(n - 1);
}

factorial({{ initialValue }}) // {{ finalResult !== null ? finalResult : '?' }}</code></pre>
      </div>

      <button class="action-btn" @click="runRecursion" :disabled="isRunning">
        {{ isRunning ? 'Вычисление...' : 'Запустить рекурсию' }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const isRunning = ref(false)
const activeCall = ref(-1)
const visibleLevels = ref([])
const showBaseCase = ref(false)
const results = ref([])
const finalResult = ref(null)
const initialValue = 4

const runRecursion = async () => {
  if (isRunning.value) return

  isRunning.value = true
  activeCall.value = -1
  visibleLevels.value = []
  showBaseCase.value = false
  results.value = Array(initialValue + 1).fill(null)
  finalResult.value = null

  // Начинаем с корня
  await new Promise(resolve => setTimeout(resolve, 500))
  activeCall.value = 0

  // Показываем рекурсивные вызовы
  for (let i = 0; i < initialValue; i++) {
    await new Promise(resolve => setTimeout(resolve, 600))
    activeCall.value = i + 1
    visibleLevels.value.push(i)
  }

  // Показываем базовый случай
  await new Promise(resolve => setTimeout(resolve, 600))
  showBaseCase.value = true
  activeCall.value = -1

  // Возвращаемся назад, вычисляя результаты
  await new Promise(resolve => setTimeout(resolve, 800))
  results.value[initialValue] = 1

  for (let i = initialValue - 1; i >= 0; i--) {
    await new Promise(resolve => setTimeout(resolve, 500))
    results.value[i] = (initialValue - i) * (results.value[i + 1] || 1)
  }

  finalResult.value = results.value[0]
  await new Promise(resolve => setTimeout(resolve, 500))
  isRunning.value = false
}
</script>

<style scoped>
.recursion {
  padding: 2rem;
  color: white;
  text-align: center;
}

h2 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
}

.description {
  font-size: 1.2rem;
  margin-bottom: 3rem;
  opacity: 0.9;
}

.animation-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

.recursion-tree {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 2rem;
  backdrop-filter: blur(10px);
  display: flex;
  flex-direction: column;
  align-items: center;
}

.function-call {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 1rem 1.5rem;
  border-radius: 12px;
  margin: 0.5rem 0;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
  transition: all 0.3s ease;
}

.function-call.root {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  font-size: 1.1rem;
  padding: 1.2rem 2rem;
}

.function-call.base {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
}

.function-call.active {
  transform: scale(1.15);
  box-shadow: 0 0 30px rgba(79, 172, 254, 0.8);
  animation: glow 0.5s ease-in-out;
}

@keyframes glow {
  0%, 100% { box-shadow: 0 0 20px rgba(79, 172, 254, 0.8); }
  50% { box-shadow: 0 0 40px rgba(79, 172, 254, 1); }
}

.call-info {
  display: flex;
  gap: 1rem;
  align-items: center;
  font-family: 'Consolas', 'Monaco', monospace;
  font-weight: 600;
}

.call-name {
  font-size: 1rem;
}

.result {
  color: #4facfe;
  font-weight: bold;
  animation: fadeIn 0.5s ease-in;
}

@keyframes fadeIn {
  from { opacity: 0; transform: scale(0.8); }
  to { opacity: 1; transform: scale(1); }
}

.branches {
  margin-left: 3rem;
  position: relative;
}

.level {
  position: relative;
  animation: slideDown 0.5s ease-out;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.connector {
  position: absolute;
  left: -2rem;
  top: 50%;
  width: 2rem;
  height: 2px;
  background: rgba(255, 255, 255, 0.3);
}

.connector::before {
  content: '';
  position: absolute;
  left: 0;
  top: -1.5rem;
  width: 2px;
  height: 3rem;
  background: rgba(255, 255, 255, 0.3);
}

.base-case {
  margin-top: 1rem;
  animation: bounceIn 0.6s ease-out;
}

@keyframes bounceIn {
  0% {
    opacity: 0;
    transform: scale(0.3);
  }
  50% {
    transform: scale(1.05);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

.base-label {
  margin-top: 0.5rem;
  color: #4facfe;
  font-weight: bold;
  font-size: 0.9rem;
}

.code-panel {
  background: #1e1e1e;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0,0,0,0.5);
  height: fit-content;
}

.code-header {
  background: #323233;
  padding: 0.8rem 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.dot.red { background: #ff5f56; }
.dot.yellow { background: #ffbd2e; }
.dot.green { background: #27c93f; }

.title {
  margin-left: 1rem;
  color: #999;
  font-size: 0.9rem;
}

.code-content {
  padding: 1.5rem;
  text-align: left;
  color: #d4d4d4;
  font-family: 'Consolas', 'Monaco', monospace;
  font-size: 0.95rem;
  line-height: 1.8;
  margin: 0;
}

.action-btn {
  grid-column: 1 / -1;
  padding: 1rem 3rem;
  font-size: 1.2rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  font-weight: bold;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
  transition: all 0.3s ease;
  margin-top: 1rem;
}

.action-btn:hover:not(:disabled) {
  transform: scale(1.05);
  box-shadow: 0 7px 20px rgba(0,0,0,0.4);
}

.action-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
