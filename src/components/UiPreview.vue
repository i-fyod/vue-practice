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
  background: #ffffff;
  padding: 1.5rem;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}

.ui-preview > h3 {
  margin-bottom: 1.25rem;
  color: #1d1d1f;
  text-align: center;
  font-size: 1rem;
  font-weight: 600;
}

.preview-section {
  margin-bottom: 1.5rem;
}

.preview-section:last-child {
  margin-bottom: 0;
}

.preview-section h4 {
  margin-bottom: 0.75rem;
  color: #86868b;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.preview-buttons {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.preview-button {
  padding: 0.625rem 1.25rem;
  border: none;
  border-radius: 9999px;
  font-size: 0.8125rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.preview-button:hover {
  transform: scale(1.05);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.preview-button:active {
  transform: scale(0.98);
}

.preview-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 0.75rem;
}

.preview-card {
  background: #fafafa;
  padding: 1rem 1.25rem;
  border-radius: 12px;
  border-left: 3px solid;
  transition: all 0.2s ease;
}

.preview-card:hover {
  background: #f5f5f7;
}

.preview-card h5 {
  margin-bottom: 0.375rem;
  font-size: 0.9375rem;
  font-weight: 600;
}

.preview-card p {
  color: #86868b;
  font-size: 0.8125rem;
  line-height: 1.5;
}

.preview-typography h1 {
  margin-bottom: 0.375rem;
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.preview-typography h2 {
  margin-bottom: 0.375rem;
  font-size: 1.125rem;
  font-weight: 600;
  letter-spacing: -0.01em;
}

.preview-typography p {
  line-height: 1.6;
  font-size: 0.875rem;
}
</style>
