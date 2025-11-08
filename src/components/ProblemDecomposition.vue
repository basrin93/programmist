<template>
  <div class="decomposition">
    <h2>Декомпозиция задачи</h2>
    <p class="description">Большие задачи разбиваются на маленькие подзадачи</p>

    <div class="animation-container">
      <div
        class="big-task"
        :class="{ splitting: isAnimating }"
        @click="startAnimation"
      >
        <div class="task-content">
          <span class="icon">📦</span>
          <span class="text">Большая задача</span>
        </div>
      </div>

      <transition-group name="subtask" tag="div" class="subtasks">
        <div
          v-for="(subtask, index) in visibleSubtasks"
          :key="subtask.id"
          class="subtask"
          :style="{
            animationDelay: `${index * 0.2}s`,
            left: `${subtask.x}%`,
            top: `${subtask.y}%`
          }"
        >
          <span class="icon">{{ subtask.icon }}</span>
          <span class="text">{{ subtask.name }}</span>
        </div>
      </transition-group>

      <button
        v-if="!isAnimating"
        class="reset-btn"
        @click="startAnimation"
      >
        {{ visibleSubtasks.length > 0 ? 'Повторить' : 'Начать' }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const isAnimating = ref(false)
const visibleSubtasks = ref([])

const subtasks = [
  { id: 1, name: 'Анализ требований', icon: '🔍', x: 10, y: 60 },
  { id: 2, name: 'Проектирование', icon: '📐', x: 30, y: 60 },
  { id: 3, name: 'Разработка', icon: '💻', x: 50, y: 60 },
  { id: 4, name: 'Тестирование', icon: '🧪', x: 70, y: 60 }
]

const startAnimation = () => {
  visibleSubtasks.value = []
  isAnimating.value = true

  setTimeout(() => {
    subtasks.forEach((task, index) => {
      setTimeout(() => {
        visibleSubtasks.value.push(task)
      }, index * 300)
    })
  }, 800)

  setTimeout(() => {
    isAnimating.value = false
  }, 800 + subtasks.length * 300)
}
</script>

<style scoped>
.decomposition {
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
  position: relative;
  height: 500px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 2rem;
  backdrop-filter: blur(10px);
}

.big-task {
  position: absolute;
  top: 20%;
  left: 50%;
  transform: translateX(-50%);
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  padding: 2rem 3rem;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.5s ease;
  box-shadow: 0 10px 30px rgba(0,0,0,0.3);
}

.big-task:hover {
  transform: translateX(-50%) scale(1.05);
}

.big-task.splitting {
  animation: split 0.8s ease-in-out;
  opacity: 0.3;
}

@keyframes split {
  0% { transform: translateX(-50%) scale(1); }
  50% { transform: translateX(-50%) scale(1.2) rotate(5deg); }
  100% { transform: translateX(-50%) scale(0.8); opacity: 0.3; }
}

.task-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.icon {
  font-size: 3rem;
}

.text {
  font-size: 1.3rem;
  font-weight: bold;
}

.subtasks {
  position: relative;
  height: 100%;
}

.subtask {
  position: absolute;
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  padding: 1rem 1.5rem;
  border-radius: 10px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.3rem;
  animation: slideIn 0.5s ease-out forwards;
  opacity: 0;
}

.subtask .icon {
  font-size: 2rem;
}

.subtask .text {
  font-size: 0.9rem;
  font-weight: 600;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-50px) scale(0.5);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.subtask-enter-active {
  animation: slideIn 0.5s ease-out;
}

.reset-btn {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  padding: 1rem 2rem;
  font-size: 1.1rem;
  background: white;
  color: #667eea;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  font-weight: bold;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
  transition: all 0.3s ease;
}

.reset-btn:hover {
  transform: translateX(-50%) scale(1.1);
  box-shadow: 0 7px 20px rgba(0,0,0,0.3);
}
</style>
