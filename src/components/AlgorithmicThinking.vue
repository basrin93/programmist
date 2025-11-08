<template>
  <div class="algorithmic">
    <h2>Алгоритмическое мышление</h2>
    <p class="description">Пошаговое решение задач с помощью алгоритмов</p>

    <div class="animation-container">
      <div class="flowchart">
        <div
          v-for="(step, index) in steps"
          :key="step.id"
          class="step"
          :class="[step.type, { active: currentStep === index, passed: currentStep > index }]"
        >
          <div class="step-icon">{{ step.icon }}</div>
          <div class="step-text">{{ step.text }}</div>
          <div v-if="index < steps.length - 1" class="arrow">⬇</div>
        </div>
      </div>

      <div class="code-display">
        <div class="code-header">
          <span class="dot red"></span>
          <span class="dot yellow"></span>
          <span class="dot green"></span>
          <span class="title">algorithm.js</span>
        </div>
        <pre class="code-content"><code><span v-for="(line, index) in codeLines" :key="index"
              class="code-line"
              :class="{ highlight: index === currentCodeLine }">{{ line }}</span></code></pre>
      </div>

      <button class="action-btn" @click="runAlgorithm">
        {{ isRunning ? 'Выполняется...' : 'Запустить алгоритм' }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const currentStep = ref(-1)
const currentCodeLine = ref(-1)
const isRunning = ref(false)

const steps = [
  { id: 1, type: 'start', icon: '▶️', text: 'Начало' },
  { id: 2, type: 'process', icon: '📥', text: 'Получить данные' },
  { id: 3, type: 'condition', icon: '❓', text: 'Проверить условие' },
  { id: 4, type: 'process', icon: '⚙️', text: 'Обработать данные' },
  { id: 5, type: 'output', icon: '📤', text: 'Вернуть результат' },
  { id: 6, type: 'end', icon: '⏹️', text: 'Конец' }
]

const codeLines = [
  'function processData(arr) {',
  '  // Получаем данные',
  '  let result = [];',
  '  // Проверяем условие',
  '  for (let item of arr) {',
  '    // Обрабатываем данные',
  '    if (item > 0) {',
  '      result.push(item * 2);',
  '    }',
  '  }',
  '  // Возвращаем результат',
  '  return result;',
  '}'
]

const codeLinesMap = [0, 1, 2, 3, 4, 6, 7, 10, 11, 12]

const runAlgorithm = async () => {
  if (isRunning.value) return

  isRunning.value = true
  currentStep.value = -1
  currentCodeLine.value = -1

  for (let i = 0; i < steps.length; i++) {
    await new Promise(resolve => setTimeout(resolve, 800))
    currentStep.value = i
    currentCodeLine.value = codeLinesMap[i] || -1
  }

  await new Promise(resolve => setTimeout(resolve, 1000))
  currentStep.value = -1
  currentCodeLine.value = -1
  isRunning.value = false
}
</script>

<style scoped>
.algorithmic {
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
  position: relative;
}

.flowchart {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 2rem;
  backdrop-filter: blur(10px);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.step {
  background: rgba(255, 255, 255, 0.2);
  padding: 1rem 2rem;
  border-radius: 12px;
  min-width: 250px;
  transition: all 0.3s ease;
  position: relative;
}

.step.start, .step.end {
  border-radius: 50px;
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
}

.step.condition {
  transform: rotate(45deg);
  padding: 1.5rem;
}

.step.condition .step-icon,
.step.condition .step-text {
  transform: rotate(-45deg);
}

.step.active {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  transform: scale(1.1);
  box-shadow: 0 0 30px rgba(79, 172, 254, 0.6);
}

.step.passed {
  opacity: 0.5;
}

.step-icon {
  font-size: 2rem;
  margin-bottom: 0.5rem;
}

.step-text {
  font-weight: 600;
  font-size: 1rem;
}

.arrow {
  position: absolute;
  bottom: -2rem;
  left: 50%;
  transform: translateX(-50%);
  font-size: 2rem;
  animation: bounce 1s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(5px); }
}

.code-display {
  background: #1e1e1e;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0,0,0,0.5);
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
  line-height: 1.6;
  margin: 0;
  overflow-x: auto;
}

.code-line {
  display: block;
  transition: all 0.3s ease;
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
}

.code-line.highlight {
  background: rgba(79, 172, 254, 0.3);
  border-left: 3px solid #4facfe;
  transform: translateX(5px);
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

.action-btn:hover {
  transform: scale(1.05);
  box-shadow: 0 7px 20px rgba(0,0,0,0.4);
}

.action-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
