<template>
  <div class="color-card">
    <div
        @click="handleCopy"
        class="color-preview"
        :style="{ background: hexValue }"
    >
      <button
          @click.stop="$emit('toggle-lock', index)"
          class="lock-button"
      >
        {{ isLocked ? '🔒' : '🔓' }}
      </button>
    </div>
    <div class="color-info">
      <p class="color-value">{{ hexValue }}</p>
      <p class="color-hint">Клик - копировать</p>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'ColorCard',
  props: {
    color: {
      type: Object,
      required: true,
      validator: (value) => {
        return value.h !== undefined && value.s !== undefined && value.l !== undefined
      }
    },
    index: {
      type: Number,
      required: true
    },
    isLocked: {
      type: Boolean,
      default: false
    }
  },
  emits: ['copy-color', 'toggle-lock'],
  setup(props, { emit }) {
    const hexValue = computed(() => {
      const { h, s, l } = props.color
      const sl = s / 100
      const ll = l / 100
      const c = (1 - Math.abs(2 * ll - 1)) * sl
      const x = c * (1 - Math.abs(((h / 60) % 2) - 1))
      const m = ll - c / 2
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
    })

    const handleCopy = () => {
      emit('copy-color', props.color, hexValue.value)
    }

    return {
      hexValue,
      handleCopy
    }
  }
}
</script>

<style scoped>
.color-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  transition: transform 0.2s;
  cursor: pointer;
}

.color-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 6px 16px rgba(0,0,0,0.15);
}

.color-preview {
  height: 150px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.lock-button {
  position: absolute;
  top: 10px;
  right: 10px;
  background: rgba(255,255,255,0.9);
  border: none;
  border-radius: 6px;
  padding: 0.5rem;
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.2s;
}

.lock-button:hover {
  background: rgba(255,255,255,1);
  transform: scale(1.1);
}

.color-info {
  padding: 1rem;
  text-align: center;
}

.color-value {
  font-size: 0.85rem;
  font-weight: bold;
  color: #333;
  margin-bottom: 0.25rem;
  font-family: monospace;
}

.color-hint {
  font-size: 0.7rem;
  color: #666;
}
</style>
