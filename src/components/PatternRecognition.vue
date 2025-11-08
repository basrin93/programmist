<template>
  <div class="pattern-recognition">
    <h2>Поиск паттернов</h2>
    <p class="description">Распознавание повторяющихся структур в коде</p>

    <div class="animation-container">
      <div class="patterns-grid">
        <div
          v-for="(item, index) in gridItems"
          :key="index"
          class="grid-item"
          :class="{
            pattern: item.isPattern,
            highlighted: highlightedItems.includes(index),
            found: foundPatterns.includes(index)
          }"
        >
          {{ item.value }}
        </div>
      </div>

      <div class="pattern-info">
        <h3>Найденные паттерны:</h3>
        <div class="pattern-list">
          <div
            v-for="(pattern, index) in detectedPatterns"
            :key="index"
            class="pattern-item"
            :style="{ animationDelay: `${index * 0.2}s` }"
          >
            <span class="pattern-icon">🔍</span>
            <span class="pattern-text">{{ pattern }}</span>
          </div>
        </div>
      </div>

      <button class="action-btn" @click="findPatterns" :disabled="isScanning">
        {{ isScanning ? 'Сканирование...' : 'Найти паттерны' }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const isScanning = ref(false)
const highlightedItems = ref([])
const foundPatterns = ref([])
const detectedPatterns = ref([])

const gridItems = [
  { value: '📦', isPattern: false },
  { value: '🔄', isPattern: true },
  { value: '📦', isPattern: false },
  { value: '🔄', isPattern: true },
  { value: '✨', isPattern: false },
  { value: '🔄', isPattern: true },
  { value: '📦', isPattern: false },
  { value: '🔄', isPattern: true },
  { value: '🎯', isPattern: false },
  { value: '🔄', isPattern: true },
  { value: '✨', isPattern: false },
  { value: '🔄', isPattern: true },
  { value: '🎯', isPattern: false },
  { value: '✨', isPattern: false },
  { value: '🔄', isPattern: true },
  { value: '📦', isPattern: false }
]

const patternDescriptions = [
  'Повторяющийся цикл 🔄',
  'Условные операторы',
  'DRY принцип',
  'Функциональная композиция'
]

const findPatterns = async () => {
  if (isScanning.value) return

  isScanning.value = true
  highlightedItems.value = []
  foundPatterns.value = []
  detectedPatterns.value = []

  // Сканируем каждый элемент
  for (let i = 0; i < gridItems.length; i++) {
    await new Promise(resolve => setTimeout(resolve, 150))
    highlightedItems.value = [i]

    if (gridItems[i].isPattern) {
      foundPatterns.value.push(i)
    }
  }

  // Показываем найденные паттерны
  await new Promise(resolve => setTimeout(resolve, 500))
  highlightedItems.value = []

  for (let i = 0; i < patternDescriptions.length; i++) {
    await new Promise(resolve => setTimeout(resolve, 400))
    detectedPatterns.value.push(patternDescriptions[i])
  }

  isScanning.value = false
}
</script>

<style scoped>
.pattern-recognition {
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
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 2rem;
  backdrop-filter: blur(10px);
}

.patterns-grid {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 1rem;
  margin-bottom: 2rem;
}

.grid-item {
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2.5rem;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  transition: all 0.3s ease;
  cursor: pointer;
}

.grid-item:hover {
  transform: scale(1.1);
}

.grid-item.highlighted {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  transform: scale(1.15);
  box-shadow: 0 0 20px rgba(240, 147, 251, 0.6);
}

.grid-item.found {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  animation: pulse 1s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}

.pattern-info {
  background: rgba(0, 0, 0, 0.3);
  border-radius: 15px;
  padding: 1.5rem;
  margin-bottom: 2rem;
  min-height: 150px;
}

.pattern-info h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: #4facfe;
}

.pattern-list {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  align-items: center;
}

.pattern-item {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 0.8rem 1.5rem;
  border-radius: 50px;
  display: flex;
  align-items: center;
  gap: 0.8rem;
  animation: slideInRight 0.5s ease-out;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.pattern-icon {
  font-size: 1.5rem;
}

.pattern-text {
  font-size: 1.1rem;
  font-weight: 600;
}

.action-btn {
  width: 100%;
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
