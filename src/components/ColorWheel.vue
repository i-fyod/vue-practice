<template>
  <div class="color-wheel-container">
    <h3>Цветовой круг</h3>
    <div class="wheel-wrapper">
      <svg
          :width="size"
          :height="size"
          class="color-wheel"
      >
        <g v-for="i in segments" :key="i">
          <path
              :d="createSegmentPath(i)"
              :fill="getSegmentColor(i)"
              class="wheel-segment"
          />
        </g>
      </svg>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'ColorWheel',
  props: {
    colors: {
      type: Array,
      required: true
    },
    size: {
      type: Number,
      default: 250
    }
  },
  setup(props) {
    const segments = 360
    const center = computed(() => props.size / 2)
    const radius = computed(() => props.size / 2 - 10)

    const createSegmentPath = (index) => {
      const angle1 = (index - 1) * (360 / segments) * Math.PI / 180
      const angle2 = index * (360 / segments) * Math.PI / 180

      const x1 = center.value
      const y1 = center.value
      const x2 = center.value + radius.value * Math.cos(angle1)
      const y2 = center.value + radius.value * Math.sin(angle1)
      const x3 = center.value + radius.value * Math.cos(angle2)
      const y3 = center.value + radius.value * Math.sin(angle2)

      return `M ${x1} ${y1} L ${x2} ${y2} A ${radius.value} ${radius.value} 0 0 1 ${x3} ${y3} Z`
    }

    const getSegmentColor = (index) => {
      const hue = (index - 1) * (360 / segments)
      return `hsl(${hue}, 70%, 50%)`
    }

    const getColorPosition = (color) => {
      const angle = (color.h - 90) * Math.PI / 180
      const distance = radius.value * 0.7

      return {
        x: center.value + distance * Math.cos(angle),
        y: center.value + distance * Math.sin(angle)
      }
    }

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

    return {
      segments,
      center,
      radius,
      createSegmentPath,
      getSegmentColor,
      getColorPosition,
      getHex
    }
  }
}
</script>

<style scoped>
.color-wheel-container {
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  margin-bottom: 2rem;
}

h3 {
  margin-bottom: 1rem;
  color: #333;
  text-align: center;
}

.wheel-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.color-wheel {
  filter: drop-shadow(0 2px 8px rgba(0,0,0,0.1));
}

.wheel-segment {
  pointer-events: none;
}

.wheel-legend p {
  color: #666;
  font-size: 0.85rem;
  margin: 0.25rem 0;
}
</style>
