<template>
  <div id="app">
    <header class="app-header">
      <h1>🎨 Генератор цветовых палитр</h1>
      <p>Продвинутый инструмент для работы с цветом</p>
    </header>

    <nav class="navigation">
      <button
          @click="currentView = 'generator'"
          :class="{ active: currentView === 'generator' }"
          class="nav-button"
      >
        Генератор
      </button>
      <button
          @click="currentView = 'library'"
          :class="{ active: currentView === 'library' }"
          class="nav-button"
      >
        Библиотека
      </button>
      <button
          @click="currentView = 'export'"
          :class="{ active: currentView === 'export' }"
          class="nav-button"
      >
        Экспорт
      </button>
    </nav>

    <main class="main-content">
      <PaletteGenerator
          v-if="currentView === 'generator'"
          @save-palette="savePalette"
          :loaded-palette="currentPalette"
      />
      <PaletteLibrary
          v-else-if="currentView === 'library'"
          :saved-palettes="savedPalettes"
          @load-palette="loadPalette"
          @delete-palette="deletePalette"
          @update-palette="updatePalette"
      />
      <PaletteExport
          v-else-if="currentView === 'export'"
          :current-palette="currentPalette"
          :saved-palettes="savedPalettes"
      />
    </main>

    <footer class="app-footer">
      <p>Vue 3 + Vite • Генератор цветовых палитр</p>
    </footer>
  </div>
</template>

<script>
import { ref, onMounted } from 'vue'
import PaletteGenerator from './components/PaletteGenerator.vue'
import PaletteLibrary from './components/PaletteLibrary.vue'
import PaletteExport from './components/PaletteExport.vue'

export default {
  name: 'App',
  components: {
    PaletteGenerator,
    PaletteLibrary,
    PaletteExport
  },
  setup() {
    const currentView = ref('generator')
    const currentPalette = ref([])
    const savedPalettes = ref([])

    const loadSavedPalettes = () => {
      const saved = localStorage.getItem('savedPalettes')
      if (saved) {
        savedPalettes.value = JSON.parse(saved)
      }
    }

    const savePalette = (palette) => {
      currentPalette.value = palette.colors
      savedPalettes.value.push(palette)
      localStorage.setItem('savedPalettes', JSON.stringify(savedPalettes.value))
    }

    const loadPalette = (palette) => {
      currentPalette.value = palette.colors
      currentView.value = 'generator'
    }

    const deletePalette = (id) => {
      savedPalettes.value = savedPalettes.value.filter(p => p.id !== id)
      localStorage.setItem('savedPalettes', JSON.stringify(savedPalettes.value))
    }

    const updatePalette = (data) => {
      const palette = savedPalettes.value.find(p => p.id === data.id)
      if (palette) {
        palette.name = data.name
        localStorage.setItem('savedPalettes', JSON.stringify(savedPalettes.value))
      }
    }

    onMounted(() => {
      loadSavedPalettes()
    })

    return {
      currentView,
      currentPalette,
      savedPalettes,
      savePalette,
      loadPalette,
      deletePalette,
      updatePalette
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
  background-color: #fafbfc;
  color: #24292e;
  line-height: 1.6;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-header {
  background: #0d9488;
  color: white;
  padding: 2rem;
  text-align: center;
  border-bottom: 3px solid #0f766e;
}

.app-header h1 {
  margin-bottom: 0.5rem;
  font-size: 2.5rem;
  font-weight: 600;
}

.app-header p {
  opacity: 0.9;
  font-size: 1.1rem;
  font-weight: 300;
}

.navigation {
  display: flex;
  justify-content: center;
  gap: 1rem;
  padding: 1.5rem;
  background-color: white;
  border-bottom: 1px solid #e1e4e8;
  flex-wrap: wrap;
}

.nav-button {
  padding: 0.75rem 1.5rem;
  border: 2px solid #0d9488;
  background-color: transparent;
  color: #0d9488;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 500;
  transition: all 0.2s ease;
}

.nav-button:hover {
  background-color: #0d9488;
  color: white;
}

.nav-button.active {
  background-color: #0d9488;
  color: white;
}

.main-content {
  flex: 1;
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.app-footer {
  background-color: #24292e;
  color: #959da5;
  text-align: center;
  padding: 1rem;
  margin-top: auto;
  font-size: 0.9rem;
}
</style>
