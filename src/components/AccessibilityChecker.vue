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
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  margin-bottom: 2rem;
}

h3 {
  margin-bottom: 1rem;
  color: #333;
  font-size: 1.2rem;
}

.no-data {
  text-align: center;
  color: #666;
  padding: 2rem;
}

.contrast-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
}

.contrast-item {
  border: 1px solid #eee;
  border-radius: 8px;
  padding: 1rem;
  background: #f9f9f9;
}

.color-pair {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

.color-box {
  flex: 1;
  height: 40px;
  border-radius: 6px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.contrast-info {
  text-align: center;
}

.contrast-ratio {
  font-weight: bold;
  color: #333;
  margin-bottom: 0.25rem;
}

.wcag-level {
  font-size: 0.9rem;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  display: inline-block;
}

.wcag-level.aaa {
  background: #28a745;
  color: white;
}

.wcag-level.aa {
  background: #17a2b8;
  color: white;
}

.wcag-level.a {
  background: #ffc107;
  color: #333;
}

.wcag-level.fail {
  background: #dc3545;
  color: white;
}
</style>
