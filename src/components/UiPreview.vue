<template>
  <div class="ui-preview">
    <h3>Превью в UI компонентах</h3>

    <div class="preview-section">
      <h4>Кнопки</h4>
      <div class="preview-buttons">
        <button
            v-for="(color, index) in colors.slice(0, 3)"
            :key="`btn-${index}`"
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
            v-for="(color, index) in colors.slice(0, 3)"
            :key="`card-${index}`"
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
        <h1 :style="{ color: getHex(colors[0]) }">Заголовок H1</h1>
        <h2 :style="{ color: getHex(colors[1]) }">Заголовок H2</h2>
        <p :style="{ color: getHex(colors[2]) }">
          Пример параграфа текста с использованием цвета из палитры
        </p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'UiPreview',
  props: {
    colors: {
      type: Array,
      required: true,
      validator: (value) => {
        return value.length > 0 && value[0].h !== undefined
      }
    }
  },
  setup(props) {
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

    return {
      getHex,
      getTextColor
    }
  }
}
</script>

<style scoped>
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
