<template>
  <div id="app">
    <header class="header">
      <h1 class="main-title">
        <span class="icon">💻</span>
        Мыслить как программист
      </h1>
      <p class="subtitle">Интерактивные анимации ключевых концепций</p>
    </header>

    <nav class="navigation">
      <button
        v-for="(lesson, index) in lessons"
        :key="index"
        class="nav-btn"
        :class="{ active: currentLesson === index }"
        @click="currentLesson = index"
      >
        <span class="nav-icon">{{ lesson.icon }}</span>
        <span class="nav-text">{{ lesson.title }}</span>
      </button>
    </nav>

    <main class="content">
      <transition name="slide-fade" mode="out-in">
        <component :is="lessons[currentLesson].component" :key="currentLesson" />
      </transition>
    </main>

    <footer class="footer">
      <div class="progress">
        <div class="progress-label">
          Урок {{ currentLesson + 1 }} из {{ lessons.length }}
        </div>
        <div class="progress-bar">
          <div
            class="progress-fill"
            :style="{ width: `${((currentLesson + 1) / lessons.length) * 100}%` }"
          ></div>
        </div>
      </div>

      <div class="controls">
        <button
          class="control-btn"
          @click="previousLesson"
          :disabled="currentLesson === 0"
        >
          ← Назад
        </button>
        <button
          class="control-btn"
          @click="nextLesson"
          :disabled="currentLesson === lessons.length - 1"
        >
          Вперёд →
        </button>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ProblemDecomposition from './components/ProblemDecomposition.vue'
import AlgorithmicThinking from './components/AlgorithmicThinking.vue'
import PatternRecognition from './components/PatternRecognition.vue'
import RecursionAnimation from './components/RecursionAnimation.vue'

const currentLesson = ref(0)

const lessons = [
  {
    title: 'Декомпозиция',
    icon: '📦',
    component: ProblemDecomposition
  },
  {
    title: 'Алгоритмы',
    icon: '⚙️',
    component: AlgorithmicThinking
  },
  {
    title: 'Паттерны',
    icon: '🔍',
    component: PatternRecognition
  },
  {
    title: 'Рекурсия',
    icon: '🔄',
    component: RecursionAnimation
  }
]

const nextLesson = () => {
  if (currentLesson.value < lessons.length - 1) {
    currentLesson.value++
  }
}

const previousLesson = () => {
  if (currentLesson.value > 0) {
    currentLesson.value--
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  padding: 2rem;
  gap: 2rem;
}

.header {
  text-align: center;
  color: white;
  animation: fadeInDown 0.8s ease-out;
}

@keyframes fadeInDown {
  from {
    opacity: 0;
    transform: translateY(-30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.main-title {
  font-size: 3.5rem;
  margin-bottom: 0.5rem;
  text-shadow: 3px 3px 6px rgba(0,0,0,0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
}

.icon {
  font-size: 3.5rem;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

.subtitle {
  font-size: 1.4rem;
  opacity: 0.9;
  color: #fff;
}

.navigation {
  display: flex;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
  animation: fadeIn 1s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.nav-btn {
  background: rgba(255, 255, 255, 0.2);
  border: 2px solid rgba(255, 255, 255, 0.3);
  padding: 1rem 2rem;
  border-radius: 50px;
  color: white;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.7rem;
  backdrop-filter: blur(10px);
}

.nav-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}

.nav-btn.active {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  border-color: transparent;
  transform: scale(1.05);
  box-shadow: 0 5px 20px rgba(79, 172, 254, 0.5);
}

.nav-icon {
  font-size: 1.5rem;
}

.content {
  flex: 1;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 30px;
  padding: 2rem;
  backdrop-filter: blur(10px);
  box-shadow: 0 10px 40px rgba(0,0,0,0.3);
  overflow: hidden;
}

.slide-fade-enter-active {
  transition: all 0.5s ease-out;
}

.slide-fade-leave-active {
  transition: all 0.3s ease-in;
}

.slide-fade-enter-from {
  transform: translateX(50px);
  opacity: 0;
}

.slide-fade-leave-to {
  transform: translateX(-50px);
  opacity: 0;
}

.footer {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 1.5rem 2rem;
  backdrop-filter: blur(10px);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 2rem;
  animation: fadeInUp 0.8s ease-out;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.progress {
  flex: 1;
  color: white;
}

.progress-label {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.progress-bar {
  height: 10px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 10px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #4facfe 0%, #00f2fe 100%);
  transition: width 0.5s ease;
  border-radius: 10px;
}

.controls {
  display: flex;
  gap: 1rem;
}

.control-btn {
  padding: 0.8rem 2rem;
  font-size: 1.1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
}

.control-btn:hover:not(:disabled) {
  transform: scale(1.05);
  box-shadow: 0 6px 20px rgba(0,0,0,0.3);
}

.control-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
  transform: scale(1);
}

@media (max-width: 768px) {
  .main-title {
    font-size: 2.5rem;
  }

  .navigation {
    flex-direction: column;
  }

  .nav-btn {
    width: 100%;
    justify-content: center;
  }

  .footer {
    flex-direction: column;
  }

  .controls {
    width: 100%;
    justify-content: space-between;
  }
}
</style>
