<template>
  <div class="export-container">
    <h2>Экспорт палитры</h2>

    <div class="palette-selector">
      <div class="selector-controls">
        <div class="filter-section">
          <label>
            <input
                type="checkbox"
                v-model="showOnlyFavorites"
                class="favorites-checkbox"
            />
            Только избранные
          </label>
        </div>
      </div>

      <label>Выберите палитру для экспорта:</label>
      <select v-model="selectedPaletteId" class="select-input">
        <option :value="null" disabled>-- Выберите палитру --</option>
        <option
            v-for="palette in filteredPalettes"
            :key="palette.id"
            :value="palette.id"
        >
          {{ palette.name }} ({{ formatDate(palette.timestamp) }})
        </option>
      </select>
    </div>

    <div v-if="!selectedPalette" class="empty-state">
      <p>Выберите палитру из списка для экспорта</p>
    </div>

    <div v-else>
      <div class="palette-preview">
        <div
            v-for="(color, index) in selectedPalette.colors"
            :key="index"
            class="color-block"
            :style="{ background: getHex(color) }"
        >
          <span class="color-label">{{ getHex(color) }}</span>
        </div>
      </div>

      <h3 class="palette-title">{{ selectedPalette.name }}</h3>

      <div class="export-formats">
        <div class="format-section">
          <h3>CSS Variables</h3>
          <pre class="code-block">{{ cssVariablesCode }}</pre>
          <button @click="copyCode(cssVariablesCode)" class="copy-button">
            📋 Копировать
          </button>
        </div>

        <div class="format-section">
          <h3>SCSS Variables</h3>
          <pre class="code-block">{{ scssVariablesCode }}</pre>
          <button @click="copyCode(scssVariablesCode)" class="copy-button">
            📋 Копировать
          </button>
        </div>

        <div class="format-section">
          <h3>Tailwind Config</h3>
          <pre class="code-block">{{ tailwindConfigCode }}</pre>
          <button @click="copyCode(tailwindConfigCode)" class="copy-button">
            📋 Копировать
          </button>
        </div>
      </div>
    </div>

    <Notification v-if="notification" :message="notification" />
  </div>
</template>

<script>
import { ref, computed } from 'vue'
import Notification from './Notification.vue'

export default {
  name: 'PaletteExport',
  components: {
    Notification
  },
  props: {
    currentPalette: {
      type: Array,
      required: true
    },
    savedPalettes: {
      type: Array,
      default: () => []
    }
  },
  setup(props) {
    const notification = ref('')
    const selectedPaletteId = ref(null)
    const showOnlyFavorites = ref(false)
    const favorites = ref([])

    const loadFavorites = () => {
      const saved = localStorage.getItem('favoritePalettes')
      if (saved) {
        favorites.value = JSON.parse(saved)
      }
    }

    const filteredPalettes = computed(() => {
      if (!showOnlyFavorites.value) {
        return props.savedPalettes
      }
      return props.savedPalettes.filter(p => favorites.value.includes(p.id))
    })

    const selectedPalette = computed(() => {
      if (!selectedPaletteId.value) return null
      return props.savedPalettes.find(p => p.id === selectedPaletteId.value)
    })

    const hslToHex = (h, s, l) => {
      s /= 100
      l /= 100
      const c = (1 - Math.abs(2 * l - 1)) * s
      const x = c * (1 - Math.abs(((h / 60) % 2) - 1))
      const m = l - c / 2
      let r = 0, g = 0, b = 0

      if (h >= 0 && h < 60) { r = c; g = x; b = 0 }
      else if (h >= 60 && h < 120) { r = x; g = c; b = 0 }
      else if (h >= 120 && h < 180) { r = 0; g = c; b = x }
      else if (h >= 180 && h < 240) { r = 0; g = x; b = c }
      else if (h >= 240 && h < 300) { r = x; g = 0; b = c }
      else if (h >= 300 && h < 360) { r = c; g = 0; b = x }

      const toHex = (n) => {
        const hex = Math.round((n + m) * 255).toString(16)
        return hex.length === 1 ? '0' + hex : hex
      }

      return `#${toHex(r)}${toHex(g)}${toHex(b)}`.toUpperCase()
    }

    const getHex = (color) => {
      return hslToHex(color.h, color.s, color.l)
    }

    const getTextColor = (color) => {
      return color.l > 50 ? '#000000' : '#FFFFFF'
    }

    const formatDate = (dateString) => {
      return new Date(dateString).toLocaleDateString('ru-RU')
    }

    loadFavorites()

    const cssVariablesCode = computed(() => {
      if (!selectedPalette.value) return ''

      let code = ':root {\n'
      selectedPalette.value.colors.forEach((color, index) => {
        code += `  --color-${index + 1}: ${getHex(color)};\n`
      })
      code += '}'
      return code
    })

    const scssVariablesCode = computed(() => {
      if (!selectedPalette.value) return ''

      let code = ''
      selectedPalette.value.colors.forEach((color, index) => {
        code += `$color-${index + 1}: ${getHex(color)};\n`
      })
      return code
    })

    const tailwindConfigCode = computed(() => {
      if (!selectedPalette.value) return ''

      let code = 'module.exports = {\n  theme: {\n    extend: {\n      colors: {\n'
      selectedPalette.value.colors.forEach((color, index) => {
        code += `        'custom-${index + 1}': '${getHex(color)}',\n`
      })
      code += '      }\n    }\n  }\n}'
      return code
    })

    const jsArrayCode = computed(() => {
      if (!selectedPalette.value) return ''

      const colors = selectedPalette.value.colors.map(color => `'${getHex(color)}'`).join(', ')
      return `const colors = [${colors}];`
    })

    const copyCode = (code) => {
      navigator.clipboard.writeText(code)
      notification.value = 'Код скопирован в буфер обмена!'
      setTimeout(() => {
        notification.value = ''
      }, 2000)
    }

    return {
      notification,
      selectedPaletteId,
      showOnlyFavorites,
      filteredPalettes,
      selectedPalette,
      getHex,
      getTextColor,
      formatDate,
      cssVariablesCode,
      scssVariablesCode,
      tailwindConfigCode,
      jsArrayCode,
      copyCode
    }
  }
}
</script>

<style scoped>
.export-container {
  max-width: 1000px;
  margin: 0 auto;
}

h2 {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #1d1d1f;
  font-size: 1.75rem;
  font-weight: 600;
  letter-spacing: -0.02em;
}

/* Palette Selector */
.palette-selector {
  background: #ffffff;
  padding: 1.25rem 1.5rem;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  margin-bottom: 1.5rem;
}

.selector-controls {
  margin-bottom: 1rem;
}

.filter-section {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.filter-section label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.8125rem;
  font-weight: 500;
  color: #86868b;
  cursor: pointer;
  transition: color 0.2s ease;
}

.filter-section label:hover {
  color: #1d1d1f;
}

.favorites-checkbox {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #007aff;
  border-radius: 4px;
}

.palette-selector > label {
  display: block;
  font-size: 0.8125rem;
  font-weight: 500;
  color: #1d1d1f;
  margin-bottom: 0.625rem;
}

.select-input {
  width: 100%;
  padding: 0.625rem 1rem;
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 10px;
  font-size: 0.875rem;
  color: #1d1d1f;
  background: #f5f5f7;
  cursor: pointer;
  transition: all 0.2s ease;
  outline: none;
}

.select-input:hover {
  background: #ebebed;
}

.select-input:focus {
  border-color: #007aff;
  background: #ffffff;
  box-shadow: 0 0 0 3px rgba(0, 122, 255, 0.1);
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  color: #86868b;
  background: #ffffff;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}

.empty-state p {
  font-size: 0.9375rem;
}

/* Palette Preview */
.palette-preview {
  display: flex;
  height: 100px;
  border-radius: 14px;
  overflow: hidden;
  margin-bottom: 1rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.color-block {
  flex: 1;
  display: flex;
  align-items: flex-end;
  justify-content: center;
  padding: 0.75rem;
  position: relative;
}

.color-label {
  font-size: 0.6875rem;
  font-weight: 600;
  background: rgba(255, 255, 255, 0.95);
  padding: 0.25rem 0.5rem;
  border-radius: 6px;
  font-family: 'SF Mono', 'Fira Code', 'Consolas', monospace;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.1);
}

.palette-title {
  text-align: center;
  color: #1d1d1f;
  margin-bottom: 1.5rem;
  font-size: 1.25rem;
  font-weight: 600;
}

/* Export Formats */
.export-formats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.format-section {
  background: #ffffff;
  padding: 1.25rem;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}

.format-section h3 {
  margin-bottom: 0.875rem;
  color: #1d1d1f;
  font-size: 0.9375rem;
  font-weight: 600;
}

.code-block {
  background: #f5f5f7;
  padding: 1rem;
  border-radius: 10px;
  font-family: 'SF Mono', 'Fira Code', 'Consolas', monospace;
  font-size: 0.75rem;
  overflow-x: auto;
  margin-bottom: 0.875rem;
  color: #1d1d1f;
  white-space: pre-wrap;
  word-wrap: break-word;
  line-height: 1.6;
  border: 1px solid rgba(0, 0, 0, 0.04);
}

.copy-button {
  width: 100%;
  padding: 0.625rem;
  background: #1d1d1f;
  color: #ffffff;
  border: none;
  border-radius: 10px;
  font-size: 0.8125rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.375rem;
}

.copy-button:hover {
  background: #424245;
}

.copy-button:active {
  transform: scale(0.98);
}

/* Responsive */
@media (max-width: 640px) {
  .export-formats {
    grid-template-columns: 1fr;
  }
  
  .palette-preview {
    height: 80px;
  }
  
  .color-label {
    font-size: 0.5625rem;
    padding: 0.125rem 0.375rem;
  }
}
</style>
