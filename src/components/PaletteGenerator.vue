<template>
  <div class="generator-container">
    <h2>Генератор палитр</h2>

    <div class="control-panel">
      <div class="control-group">
        <label>Тип палитры:</label>
        <select v-model="paletteType" class="select-input">
          <option value="random">Случайная</option>
          <option value="monochrome">Монохромная</option>
          <option value="analogous">Аналогичная</option>
          <option value="complementary">Комплементарная</option>
          <option value="triadic">Триада</option>
        </select>
      </div>

      <div class="control-group" v-if="paletteType !== 'random'">
        <label>Базовый цвет:</label>
        <input
            type="color"
            v-model="baseColor"
            class="color-picker"
        />
      </div>

      <div class="control-group">
        <label>Настроение:</label>
        <select v-model="mood" class="select-input">
          <option value="neutral">Нейтральное</option>
          <option value="calm">Спокойное</option>
          <option value="energetic">Энергичное</option>
          <option value="professional">Профессиональное</option>
        </select>
      </div>

      <button @click="generatePalette" class="generate-button">
        Генерировать
      </button>
    </div>

    <div v-if="colors.length > 0" class="palette-section">
      <div class="palette-grid">
        <ColorCard
            v-for="(color, index) in colors"
            :key="index"
            :color="color"
            :index="index"
            :is-locked="lockedColors[index]"
            @copy-color="copyToClipboard"
            @toggle-lock="toggleLock"
        />
      </div>

      <ColorWheel
          :colors="colors"
          :selected-color-index="selectedColorIndex"
          @select-color="selectColor"
          @color-picked="updateSelectedColor"
      />

      <AccessibilityChecker :colors="colors" />

      <UiPreview v-if="colors.length > 0" :colors="colors" />

      <div class="action-section">
        <div class="save-section">
          <input
              v-model="paletteName"
              placeholder="Название палитры..."
              class="palette-name-input"
              @keyup.enter="savePalette"
          />
          <button @click="savePalette" class="save-button">
            💾 Сохранить
          </button>
        </div>
        <button @click="openShareModal" class="share-button">
          🔗 Поделиться
        </button>
      </div>
    </div>

    <ShareModal
        :is-open="showShareModal"
        :palette="currentPaletteForShare"
        @close="closeShareModal"
    />

    <Notification v-if="notification" :message="notification" />
  </div>
</template>

<script>
import { ref, watch, onMounted } from 'vue'
import ColorCard from './ColorCard.vue'
import ColorWheel from './ColorWheel.vue'
import AccessibilityChecker from './AccessibilityChecker.vue'
import ShareModal from './ShareModal.vue'
import Notification from './Notification.vue'
import UiPreview from './UiPreview.vue'

export default {
  name: 'PaletteGenerator',
  components: {
    ColorCard,
    ColorWheel,
    AccessibilityChecker,
    ShareModal,
    Notification,
    UiPreview
  },
  props: {
    loadedPalette: {
      type: Array,
      default: () => []
    }
  },
  emits: ['save-palette'],
  setup(props, { emit }) {
    const colors = ref([])
    const lockedColors = ref([false, false, false, false, false])
    const paletteType = ref('random')
    const baseColor = ref('#667eea')
    const mood = ref('neutral')
    const paletteName = ref('')
    const notification = ref('')
    const selectedColorIndex = ref(-1)
    const showShareModal = ref(false)
    const currentPaletteForShare = ref({ colors: [], name: '' })

    const hexToHsl = (hex) => {
      const r = parseInt(hex.slice(1, 3), 16) / 255
      const g = parseInt(hex.slice(3, 5), 16) / 255
      const b = parseInt(hex.slice(5, 7), 16) / 255

      const max = Math.max(r, g, b)
      const min = Math.min(r, g, b)
      let h, s, l = (max + min) / 2

      if (max === min) {
        h = s = 0
      } else {
        const d = max - min
        s = l > 0.5 ? d / (2 - max - min) : d / (max + min)

        switch (max) {
          case r: h = ((g - b) / d + (g < b ? 6 : 0)) / 6; break
          case g: h = ((b - r) / d + 2) / 6; break
          case b: h = ((r - g) / d + 4) / 6; break
        }
      }

      return {
        h: Math.round(h * 360),
        s: Math.round(s * 100),
        l: Math.round(l * 100)
      }
    }

    const applyMood = (hsl) => {
      const moodSettings = {
        calm: { sMin: 30, sMax: 50, lMin: 60, lMax: 80 },
        energetic: { sMin: 70, sMax: 100, lMin: 45, lMax: 65 },
        professional: { sMin: 20, sMax: 40, lMin: 30, lMax: 50 },
        neutral: { sMin: 40, sMax: 70, lMin: 45, lMax: 70 }
      }

      const settings = moodSettings[mood.value]
      return {
        h: hsl.h,
        s: Math.max(settings.sMin, Math.min(settings.sMax, hsl.s)),
        l: Math.max(settings.lMin, Math.min(settings.lMax, hsl.l))
      }
    }

    const generatePalette = () => {
      const newColors = []
      const base = hexToHsl(baseColor.value)

      if (paletteType.value === 'random') {
        for (let i = 0; i < 5; i++) {
          if (lockedColors.value[i] && colors.value[i]) {
            newColors.push(colors.value[i])
          } else {
            const hsl = {
              h: Math.floor(Math.random() * 360),
              s: Math.floor(Math.random() * 40) + 60,
              l: Math.floor(Math.random() * 30) + 50
            }
            newColors.push(applyMood(hsl))
          }
        }
      } else if (paletteType.value === 'monochrome') {
        for (let i = 0; i < 5; i++) {
          if (lockedColors.value[i] && colors.value[i]) {
            newColors.push(colors.value[i])
          } else {
            const hsl = { h: base.h, s: base.s, l: 20 + i * 15 }
            newColors.push(applyMood(hsl))
          }
        }
      } else if (paletteType.value === 'analogous') {
        const offsets = [-30, -15, 0, 15, 30]
        for (let i = 0; i < 5; i++) {
          if (lockedColors.value[i] && colors.value[i]) {
            newColors.push(colors.value[i])
          } else {
            const hsl = { h: (base.h + offsets[i] + 360) % 360, s: base.s, l: base.l }
            newColors.push(applyMood(hsl))
          }
        }
      } else if (paletteType.value === 'complementary') {
        const offsets = [0, 180, 0, 180, 0]
        const variations = [0, 0, -20, -20, 20]
        for (let i = 0; i < 5; i++) {
          if (lockedColors.value[i] && colors.value[i]) {
            newColors.push(colors.value[i])
          } else {
            const hsl = {
              h: (base.h + offsets[i] + 360) % 360,
              s: base.s,
              l: Math.max(10, Math.min(90, base.l + variations[i]))
            }
            newColors.push(applyMood(hsl))
          }
        }
      } else if (paletteType.value === 'triadic') {
        const offsets = [0, 120, 240, 60, 180]
        for (let i = 0; i < 5; i++) {
          if (lockedColors.value[i] && colors.value[i]) {
            newColors.push(colors.value[i])
          } else {
            const hsl = { h: (base.h + offsets[i]) % 360, s: base.s, l: base.l }
            newColors.push(applyMood(hsl))
          }
        }
      }

      colors.value = newColors
    }

    const toggleLock = (index) => {
      lockedColors.value[index] = !lockedColors.value[index]
    }

    const selectColor = (index) => {
      selectedColorIndex.value = index
    }

    const updateSelectedColor = (newColor) => {
      if (selectedColorIndex.value >= 0) {
        colors.value[selectedColorIndex.value] = newColor
        notification.value = `Цвет ${selectedColorIndex.value + 1} обновлен`
        setTimeout(() => {
          notification.value = ''
        }, 2000)
      }
    }

    const copyToClipboard = (color, hex) => {
      navigator.clipboard.writeText(hex)
      notification.value = `Скопировано: ${hex}`
      setTimeout(() => {
        notification.value = ''
      }, 2000)
    }

    const savePalette = () => {
      if (!paletteName.value.trim()) {
        notification.value = 'Введите название палитры!'
        setTimeout(() => {
          notification.value = ''
        }, 2000)
        return
      }

      const palette = {
        id: Date.now(),
        name: paletteName.value,
        colors: colors.value,
        type: paletteType.value,
        mood: mood.value,
        timestamp: new Date().toISOString()
      }

      emit('save-palette', palette)
      notification.value = 'Палитра сохранена!'
      paletteName.value = ''
      setTimeout(() => {
        notification.value = ''
      }, 2000)
    }

    const openShareModal = () => {
      currentPaletteForShare.value = {
        name: paletteName.value || 'Моя палитра',
        colors: colors.value,
        type: paletteType.value,
        mood: mood.value
      }
      showShareModal.value = true
    }

    const closeShareModal = () => {
      showShareModal.value = false
    }

    const loadFromUrl = () => {
      const urlParams = new URLSearchParams(window.location.search)
      const paletteData = urlParams.get('palette')

      if (paletteData) {
        try {
          const decoded = decodeURIComponent(atob(paletteData))
          const colorStrings = decoded.split('|')
          const loadedColors = colorStrings.map(str => {
            const [h, s, l] = str.split(',').map(Number)
            return { h, s, l }
          })
          colors.value = loadedColors
          notification.value = 'Палитра загружена из ссылки!'
          setTimeout(() => {
            notification.value = ''
          }, 2000)
        } catch (error) {
          console.error('Ошибка загрузки палитры:', error)
        }
      }
    }

    watch(() => props.loadedPalette, (newPalette) => {
      if (newPalette && newPalette.length > 0) {
        colors.value = newPalette
      }
    })

    onMounted(() => {
      loadFromUrl()
    })

    return {
      colors,
      lockedColors,
      paletteType,
      baseColor,
      mood,
      paletteName,
      notification,
      selectedColorIndex,
      showShareModal,
      currentPaletteForShare,
      generatePalette,
      toggleLock,
      selectColor,
      updateSelectedColor,
      copyToClipboard,
      savePalette,
      openShareModal,
      closeShareModal
    }
  }
}
</script>

<style scoped>
.generator-container {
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

/* Control Panel */
.control-panel {
  background: #ffffff;
  padding: 1.25rem 1.5rem;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  display: flex;
  flex-wrap: wrap;
  gap: 1.25rem;
  align-items: center;
  justify-content: center;
  margin-bottom: 2rem;
}

.control-group {
  display: flex;
  align-items: center;
  gap: 0.625rem;
}

.control-group label {
  font-size: 0.8125rem;
  font-weight: 500;
  color: #86868b;
}

.select-input {
  padding: 0.5rem 1rem;
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 8px;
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
}

.color-picker {
  width: 48px;
  height: 36px;
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 8px;
  cursor: pointer;
  padding: 2px;
  background: #ffffff;
}

.color-picker::-webkit-color-swatch-wrapper {
  padding: 0;
}

.color-picker::-webkit-color-swatch {
  border: none;
  border-radius: 6px;
}

.generate-button {
  padding: 0.625rem 1.5rem;
  background: #1d1d1f;
  color: #ffffff;
  border: none;
  border-radius: 9999px;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.generate-button:hover {
  background: #424245;
  transform: scale(1.02);
}

.generate-button:active {
  transform: scale(0.98);
}

/* Palette Section */
.palette-section {
  margin-top: 2rem;
}

.palette-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 0.75rem;
  margin-bottom: 2rem;
}

/* Action Section */
.action-section {
  display: flex;
  gap: 0.75rem;
  justify-content: center;
  align-items: center;
  margin-top: 2rem;
  flex-wrap: wrap;
}

.save-section {
  display: flex;
  gap: 0.5rem;
  flex: 1;
  max-width: 400px;
}

.palette-name-input {
  flex: 1;
  padding: 0.625rem 1rem;
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 10px;
  font-size: 0.875rem;
  color: #1d1d1f;
  background: #ffffff;
  transition: all 0.2s ease;
}

.palette-name-input::placeholder {
  color: #aeaeb2;
}

.palette-name-input:focus {
  outline: none;
  border-color: #007aff;
  box-shadow: 0 0 0 3px rgba(0, 122, 255, 0.1);
}

.save-button,
.share-button {
  padding: 0.625rem 1.25rem;
  border: none;
  border-radius: 10px;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
  white-space: nowrap;
  display: flex;
  align-items: center;
  gap: 0.375rem;
}

.save-button {
  background: #007aff;
  color: #ffffff;
}

.save-button:hover {
  background: #0056b3;
}

.share-button {
  background: #f5f5f7;
  color: #1d1d1f;
  border: 1px solid rgba(0, 0, 0, 0.1);
}

.share-button:hover {
  background: #ebebed;
}

.save-button:active,
.share-button:active {
  transform: scale(0.98);
}

/* Responsive */
@media (max-width: 768px) {
  .palette-grid {
    grid-template-columns: repeat(3, 1fr);
  }
  
  .control-panel {
    padding: 1rem;
    gap: 1rem;
  }
  
  .control-group {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.375rem;
  }
}

@media (max-width: 480px) {
  .palette-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .action-section {
    flex-direction: column;
  }
  
  .save-section {
    width: 100%;
    max-width: none;
  }
}
</style>
