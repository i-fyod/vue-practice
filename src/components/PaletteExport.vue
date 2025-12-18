<template>
  <div class="export-container">
    <h2>Экспорт палитры</h2>

    <div class="palette-selector">
      <label>Выберите палитру для экспорта:</label>
      <select v-model="selectedPaletteId" class="select-input">
        <option :value="null" disabled>-- Выберите палитру --</option>
        <option
            v-for="palette in savedPalettes"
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

      <div class="ui-preview">
        <h3>Превью в UI компонентах</h3>

        <div class="preview-section">
          <h4>Кнопки</h4>
          <div class="preview-buttons">
            <button
                v-for="(color, index) in selectedPalette.colors.slice(0, 3)"
                :key="index"
                class="preview-button"
                :style="{ background: getHex(color), color: getTextColor(color) }"
            >
              Кнопка {{ index + 1 }}
            </button>
          </div>
        </div>

        <div class="preview-section">
          <h4>Карточки</h4>
          <div class="preview-cards">
            <div
                v-for="(color, index) in selectedPalette.colors.slice(0, 3)"
                :key="index"
                class="preview-card"
                :style="{ borderLeftColor: getHex(color) }"
            >
              <h5 :style="{ color: getHex(color) }">Карточка {{ index + 1 }}</h5>
              <p>Пример текста в карточке с акцентным цветом</p>
            </div>
          </div>
        </div>

        <div class="preview-section">
          <h4>Типографика</h4>
          <div class="preview-typography">
            <h1 :style="{ color: getHex(selectedPalette.colors[0]) }">Заголовок H1</h1>
            <h2 :style="{ color: getHex(selectedPalette.colors[1]) }">Заголовок H2</h2>
            <p :style="{ color: getHex(selectedPalette.colors[2]) }">
              Пример параграфа текста с использованием цвета из палитры
            </p>
          </div>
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
  margin-bottom: 2rem;
  color: #333;
}

.palette-selector {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  margin-bottom: 2rem;
}

.palette-selector label {
  display: block;
  font-weight: bold;
  color: #333;
  margin-bottom: 0.75rem;
}

.select-input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: border-color 0.3s;
}

.select-input:focus {
  outline: none;
  border-color: #0d9488;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  color: #666;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}

.palette-preview {
  display: flex;
  height: 120px;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 1rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}

.color-block {
  flex: 1;
  display: flex;
  align-items: flex-end;
  justify-content: center;
  padding: 1rem;
  position: relative;
}

.color-label {
  font-size: 0.85rem;
  font-weight: bold;
  background: rgba(255,255,255,0.9);
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-family: monospace;
}

.palette-title {
  text-align: center;
  color: #333;
  margin-bottom: 2rem;
  font-size: 1.5rem;
}

.export-formats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.format-section {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}

.format-section h3 {
  margin-bottom: 1rem;
  color: #333;
}

.code-block {
  background: #f5f5f5;
  padding: 1rem;
  border-radius: 8px;
  font-family: monospace;
  font-size: 0.85rem;
  overflow-x: auto;
  margin-bottom: 1rem;
  color: #333;
  white-space: pre-wrap;
  word-wrap: break-word;
}

.copy-button {
  width: 100%;
  padding: 0.75rem;
  background: #0d9488;
  color: white;
  border: none;
  border-radius: 6px;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s, background 0.2s;
}

.copy-button:hover {
  transform: translateY(-2px);
  background: #0f766e;
}

.ui-preview {
  background: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}

.ui-preview > h3 {
  margin-bottom: 1.5rem;
  color: #333;
  text-align: center;
}

.preview-section {
  margin-bottom: 2rem;
}

.preview-section h4 {
  margin-bottom: 1rem;
  color: #666;
}

.preview-buttons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.preview-button {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 6px;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s;
}

.preview-button:hover {
  transform: translateY(-2px);
}

.preview-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
}

.preview-card {
  background: #f9f9f9;
  padding: 1.5rem;
  border-radius: 8px;
  border-left: 4px solid;
}

.preview-card h5 {
  margin-bottom: 0.5rem;
}

.preview-card p {
  color: #666;
  font-size: 0.9rem;
}

.preview-typography h1 {
  margin-bottom: 0.5rem;
}

.preview-typography h2 {
  margin-bottom: 0.5rem;
}

.preview-typography p {
  line-height: 1.6;
}
</style>
