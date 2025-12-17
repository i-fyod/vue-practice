<template>
  <div v-if="isOpen" class="modal-overlay" @click="closeModal">
    <div class="modal-content" @click.stop>
      <div class="modal-header">
        <h3>Поделиться палитрой</h3>
        <button @click="closeModal" class="close-button">×</button>
      </div>

      <div class="modal-body">
        <div class="palette-preview">
          <div
              v-for="(color, index) in palette.colors"
              :key="index"
              class="color-strip"
              :style="{ background: getHex(color) }"
          ></div>
        </div>

        <p class="palette-name">{{ palette.name }}</p>

        <div class="share-link-section">
          <label>Ссылка для шаринга:</label>
          <div class="link-input-group">
            <input
                :value="shareUrl"
                readonly
                class="share-input"
                ref="linkInput"
            />
            <button @click="copyLink" class="copy-link-button">
              {{ linkCopied ? '✓ Скопировано' : '📋 Копировать' }}
            </button>
          </div>
        </div>
      </div>

      <Notification v-if="notification" :message="notification" />
    </div>
  </div>
</template>

<script>
import { ref, computed, watch } from 'vue'
import Notification from './Notification.vue'

export default {
  name: 'ShareModal',
  components: {
    Notification
  },
  props: {
    isOpen: {
      type: Boolean,
      required: true
    },
    palette: {
      type: Object,
      required: true
    }
  },
  emits: ['close'],
  setup(props, { emit }) {
    const linkCopied = ref(false)
    const notification = ref('')
    const linkInput = ref(null)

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

    const encodePalette = (palette) => {
      const colors = palette.colors.map(c => `${c.h},${c.s},${c.l}`).join('|')
      return btoa(encodeURIComponent(colors))
    }

    const shareUrl = computed(() => {
      if (!props.palette || !props.palette.colors) return ''
      const encoded = encodePalette(props.palette)
      return `${window.location.origin}${window.location.pathname}?palette=${encoded}`
    })

    const copyLink = () => {
      navigator.clipboard.writeText(shareUrl.value)
      linkCopied.value = true
      notification.value = 'Ссылка скопирована!'

      setTimeout(() => {
        linkCopied.value = false
        notification.value = ''
      }, 2000)
    }

    const closeModal = () => {
      emit('close')
      linkCopied.value = false
    }

    watch(() => props.isOpen, (newVal) => {
      if (!newVal) {
        linkCopied.value = false
      }
    })

    return {
      linkCopied,
      notification,
      linkInput,
      shareUrl,
      getHex,
      copyLink,
      closeModal
    }
  }
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal-content {
  background: white;
  border-radius: 12px;
  max-width: 500px;
  width: 90%;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 8px 32px rgba(0,0,0,0.2);
  animation: slideUp 0.3s ease;
}

@keyframes slideUp {
  from {
    transform: translateY(50px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  border-bottom: 1px solid #eee;
}

.modal-header h3 {
  margin: 0;
  color: #333;
}

.close-button {
  background: none;
  border: none;
  font-size: 2rem;
  cursor: pointer;
  color: #999;
  transition: color 0.2s;
}

.close-button:hover {
  color: #333;
}

.modal-body {
  padding: 1.5rem;
}

.palette-preview {
  display: flex;
  height: 80px;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 1rem;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.color-strip {
  flex: 1;
}

.palette-name {
  text-align: center;
  font-weight: bold;
  color: #333;
  margin-bottom: 1.5rem;
  font-size: 1.1rem;
}

.share-link-section {
  margin-bottom: 1.5rem;
}

.share-link-section label {
  display: block;
  font-weight: bold;
  color: #666;
  margin-bottom: 0.5rem;
}

.link-input-group {
  display: flex;
  gap: 0.5rem;
}

.share-input {
  flex: 1;
  padding: 0.75rem;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 0.9rem;
  font-family: monospace;
}

.copy-link-button {
  padding: 0.75rem 1rem;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
  white-space: nowrap;
  transition: background 0.2s;
}

.copy-link-button:hover {
  background: #5568d3;
}

.social-share p {
  font-weight: bold;
  color: #666;
  margin-bottom: 0.75rem;
}
</style>
