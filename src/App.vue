<template>
  <div id="app">
    <header class="app-header">
      <div class="header-content">
        <div class="logo">
          <span class="logo-icon">
            <svg width="32" height="32" viewBox="0 0 32 32" fill="none">
              <circle cx="10" cy="16" r="6" fill="#FF6B6B"/>
              <circle cx="16" cy="10" r="6" fill="#4ECDC4"/>
              <circle cx="22" cy="16" r="6" fill="#45B7D1"/>
              <circle cx="16" cy="22" r="6" fill="#96CEB4"/>
            </svg>
          </span>
          <span class="logo-text">Chromatic</span>
        </div>
        <p class="tagline">Create beautiful color palettes</p>
      </div>
    </header>

    <nav class="navigation">
      <div class="nav-pills">
        <button
            @click="currentView = 'generator'"
            :class="{ active: currentView === 'generator' }"
            class="nav-pill"
        >
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
          </svg>
          Generate
        </button>
        <button
            @click="currentView = 'library'"
            :class="{ active: currentView === 'library' }"
            class="nav-pill"
        >
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z"/>
          </svg>
          Library
        </button>
        <button
            @click="currentView = 'export'"
            :class="{ active: currentView === 'export' }"
            class="nav-pill"
        >
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4M17 8l-5-5-5 5M12 3v12"/>
          </svg>
          Export
        </button>
      </div>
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
      <p>Made with Vue 3 + Vite</p>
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
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background-color: #f5f5f7;
  color: #1d1d1f;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Header */
.app-header {
  background: #ffffff;
  padding: 1.5rem 2rem;
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.logo-icon {
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-text {
  font-size: 1.5rem;
  font-weight: 700;
  color: #1d1d1f;
  letter-spacing: -0.02em;
}

.tagline {
  font-size: 0.875rem;
  color: #86868b;
  font-weight: 400;
}

/* Navigation */
.navigation {
  background: #ffffff;
  padding: 0.75rem 2rem;
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
  position: sticky;
  top: 0;
  z-index: 100;
}

.nav-pills {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: center;
  gap: 0.5rem;
  background: #f5f5f7;
  padding: 0.25rem;
  border-radius: 12px;
  width: fit-content;
}

.nav-pill {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.625rem 1.25rem;
  border: none;
  background: transparent;
  color: #86868b;
  border-radius: 10px;
  cursor: pointer;
  font-size: 0.875rem;
  font-weight: 500;
  transition: all 0.2s ease;
}

.nav-pill:hover {
  color: #1d1d1f;
  background: rgba(0, 0, 0, 0.04);
}

.nav-pill.active {
  background: #ffffff;
  color: #1d1d1f;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

.nav-pill svg {
  opacity: 0.7;
  transition: opacity 0.2s ease;
}

.nav-pill:hover svg,
.nav-pill.active svg {
  opacity: 1;
}

/* Main Content */
.main-content {
  flex: 1;
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

/* Footer */
.app-footer {
  background: #ffffff;
  border-top: 1px solid rgba(0, 0, 0, 0.06);
  text-align: center;
  padding: 1.5rem;
  margin-top: auto;
}

.app-footer p {
  font-size: 0.8125rem;
  color: #86868b;
  font-weight: 400;
}

/* Responsive */
@media (max-width: 640px) {
  .header-content {
    flex-direction: column;
    gap: 0.5rem;
    text-align: center;
  }
  
  .nav-pills {
    width: 100%;
    justify-content: center;
  }
  
  .nav-pill {
    padding: 0.5rem 1rem;
    font-size: 0.8125rem;
  }
  
  .main-content {
    padding: 1rem;
  }
}
</style>
