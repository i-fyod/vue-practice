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
  background: #ffffff;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: all 0.25s ease;
  cursor: pointer;
}

.color-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}

.color-preview {
  height: 140px;
  display: flex;
  align-items: flex-start;
  justify-content: flex-end;
  position: relative;
  padding: 0.625rem;
}

.lock-button {
  background: rgba(255, 255, 255, 0.95);
  border: none;
  border-radius: 8px;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 0.875rem;
  transition: all 0.2s ease;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.lock-button:hover {
  background: #ffffff;
  transform: scale(1.1);
}

.color-info {
  padding: 0.875rem;
  text-align: center;
  background: #ffffff;
}

.color-value {
  font-size: 0.8125rem;
  font-weight: 600;
  color: #1d1d1f;
  margin-bottom: 0.125rem;
  font-family: 'SF Mono', 'Fira Code', 'Consolas', monospace;
  letter-spacing: 0.02em;
}

.color-hint {
  font-size: 0.6875rem;
  color: #aeaeb2;
  font-weight: 400;
}
</style>
