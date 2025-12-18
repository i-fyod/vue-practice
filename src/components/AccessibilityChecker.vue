<template>
  <div class="accessibility-section">
    <h3>Анализ доступности (WCAG)</h3>
    <div v-if="contrastPairs.length === 0" class="no-data">
      <p>Недостаточно цветов для анализа</p>
    </div>
    <div v-else class="contrast-grid">
      <div
          v-for="(pair, index) in contrastPairs"
          :key="index"
          class="contrast-item"
      >
        <div class="color-pair">
          <div class="color-box" :style="{ background: pair.color1 }"></div>
          <div class="color-box" :style="{ background: pair.color2 }"></div>
        </div>
        <div class="contrast-info">
          <p class="contrast-ratio">Контраст: {{ pair.ratio }}:1</p>
          <p :class="['wcag-level', pair.level]">{{ pair.levelText }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'AccessibilityChecker',
  props: {
    colors: {
      type: Array,
      required: true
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

    const getLuminance = (hex) => {
      const r = parseInt(hex.slice(1, 3), 16) / 255
      const g = parseInt(hex.slice(3, 5), 16) / 255
      const b = parseInt(hex.slice(5, 7), 16) / 255

      const rsRGB = r <= 0.03928 ? r / 12.92 : Math.pow((r + 0.055) / 1.055, 2.4)
      const gsRGB = g <= 0.03928 ? g / 12.92 : Math.pow((g + 0.055) / 1.055, 2.4)
      const bsRGB = b <= 0.03928 ? b / 12.92 : Math.pow((b + 0.055) / 1.055, 2.4)

      return 0.2126 * rsRGB + 0.7152 * gsRGB + 0.0722 * bsRGB
    }

    const getContrastRatio = (hex1, hex2) => {
      const lum1 = getLuminance(hex1)
      const lum2 = getLuminance(hex2)
      const lighter = Math.max(lum1, lum2)
      const darker = Math.min(lum1, lum2)
      return ((lighter + 0.05) / (darker + 0.05)).toFixed(2)
    }

    const getWCAGLevel = (ratio) => {
      if (ratio >= 7) return { level: 'aaa', text: 'AAA ✓✓✓' }
      if (ratio >= 4.5) return { level: 'aa', text: 'AA ✓✓' }
      if (ratio >= 3) return { level: 'a', text: 'A ✓' }
      return { level: 'fail', text: 'Недостаточно ✗' }
    }

    const contrastPairs = computed(() => {
      if (props.colors.length < 2) return []

      const pairs = []
      for (let i = 0; i < Math.min(3, props.colors.length - 1); i++) {
        const hex1 = hslToHex(props.colors[i].h, props.colors[i].s, props.colors[i].l)
        const hex2 = hslToHex(props.colors[i + 1].h, props.colors[i + 1].s, props.colors[i + 1].l)
        const ratio = getContrastRatio(hex1, hex2)
        const wcag = getWCAGLevel(parseFloat(ratio))

        pairs.push({
          color1: hex1,
          color2: hex2,
          ratio: ratio,
          level: wcag.level,
          levelText: wcag.text
        })
      }

      return pairs
    })

    return {
      contrastPairs
    }
  }
}
</script>

<style scoped>
.accessibility-section {
  background: #ffffff;
  padding: 1.5rem;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  margin-bottom: 1.5rem;
}

h3 {
  margin-bottom: 1rem;
  color: #1d1d1f;
  font-size: 1rem;
  font-weight: 600;
}

.no-data {
  text-align: center;
  color: #86868b;
  padding: 2rem;
  font-size: 0.875rem;
}

.contrast-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 0.75rem;
}

.contrast-item {
  border: 1px solid rgba(0, 0, 0, 0.06);
  border-radius: 12px;
  padding: 1rem;
  background: #fafafa;
  transition: all 0.2s ease;
}

.contrast-item:hover {
  background: #f5f5f7;
}

.color-pair {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
}

.color-box {
  flex: 1;
  height: 36px;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.contrast-info {
  text-align: center;
}

.contrast-ratio {
  font-weight: 600;
  color: #1d1d1f;
  margin-bottom: 0.375rem;
  font-size: 0.8125rem;
}

.wcag-level {
  font-size: 0.6875rem;
  padding: 0.25rem 0.625rem;
  border-radius: 6px;
  display: inline-block;
  font-weight: 600;
  letter-spacing: 0.02em;
}

.wcag-level.aaa {
  background: #e8f8ef;
  color: #1a7f4b;
}

.wcag-level.aa {
  background: #e5f4ff;
  color: #0066cc;
}

.wcag-level.a {
  background: #fff8e5;
  color: #996600;
}

.wcag-level.fail {
  background: #fff0f0;
  color: #cc3333;
}
</style>
