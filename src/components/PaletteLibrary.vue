<template>
  <div class="library-container">
    <h2>Библиотека палитр</h2>

    <div class="search-section">
      <SearchInput
          v-model="searchQuery"
          label="Поиск палитр"
          placeholder="Введите название или тип палитры..."
      />

      <div class="filter-section">
        <label>Фильтр по типу:</label>
        <select v-model="filterType" class="select-input">
          <option value="all">Все типы</option>
          <option value="random">Случайная</option>
          <option value="monochrome">Монохромная</option>
          <option value="analogous">Аналогичная</option>
          <option value="complementary">Комплементарная</option>
          <option value="triadic">Триада</option>
        </select>

        <label>Фильтр по настроению:</label>
        <select v-model="filterMood" class="select-input">
          <option value="all">Все настроения</option>
          <option value="neutral">Нейтральное</option>
          <option value="calm">Спокойное</option>
          <option value="energetic">Энергичное</option>
          <option value="professional">Профессиональное</option>
        </select>
      </div>
    </div>

    <div v-if="filteredPalettes.length === 0" class="empty-state">
      <p v-if="savedPalettes.length === 0">
        У вас пока нет сохраненных палитр. Создайте первую!
      </p>
      <p v-else>
        По вашему запросу ничего не найдено
      </p>
    </div>

    <div v-else class="palettes-grid">
      <div
          v-for="palette in filteredPalettes"
          :key="palette.id"
          class="palette-card"
      >
        <div class="palette-header">
          <h3 v-if="editingPaletteId !== palette.id">{{ palette.name }}</h3>
          <input
              v-else
              v-model="editedName"
              @keyup.enter="saveEdit(palette.id)"
              @blur="cancelEdit"
              class="edit-name-input"
              ref="editInput"
          />
          <button
              @click="toggleFavorite(palette.id)"
              class="favorite-button"
          >
            {{ isFavorite(palette.id) ? '⭐' : '☆' }}
          </button>
        </div>

        <div class="palette-colors">
          <div
              v-for="(color, index) in palette.colors"
              :key="index"
              class="color-strip"
              :style="{ background: getHex(color) }"
              :title="getHex(color)"
          ></div>
        </div>

        <div class="palette-meta">
          <span class="meta-item">{{ palette.type }}</span>
          <span class="meta-item">{{ palette.mood }}</span>
          <span class="meta-item">{{ formatDate(palette.timestamp) }}</span>
        </div>

        <div class="palette-actions">
          <button
              @click="startEdit(palette)"
              class="action-button edit"
          >
            ✏️ Изменить
          </button>
          <button
              @click="openShareModal(palette)"
              class="action-button share"
          >
            🔗 Поделиться
          </button>
          <button
              @click="deletePalette(palette.id)"
              class="action-button delete"
          >
            🗑️ Удалить
          </button>
        </div>
      </div>
    </div>

    <div v-if="savedPalettes.length > 0" class="statistics">
      <h3>Статистика</h3>
      <p>Всего палитр: {{ savedPalettes.length }}</p>
      <p>Избранных: {{ favoriteCount }}</p>
      <p>Отфильтровано: {{ filteredPalettes.length }}</p>
    </div>

    <ShareModal
        :is-open="showShareModal"
        :palette="paletteToShare"
        @close="closeShareModal"
    />
  </div>
</template>

<script>
import { ref, computed, nextTick } from 'vue'
import SearchInput from './SearchInput.vue'
import ShareModal from './ShareModal.vue'

export default {
  name: 'PaletteLibrary',
  components: {
    SearchInput,
    ShareModal
  },
  props: {
    savedPalettes: {
      type: Array,
      required: true
    }
  },
  emits: ['load-palette', 'delete-palette', 'update-palette'],
  setup(props, { emit }) {
    const searchQuery = ref('')
    const filterType = ref('all')
    const filterMood = ref('all')
    const favorites = ref([])
    const editingPaletteId = ref(null)
    const editedName = ref('')
    const editInput = ref(null)
    const showShareModal = ref(false)
    const paletteToShare = ref({ colors: [], name: '' })

    const loadFavorites = () => {
      const saved = localStorage.getItem('favoritePalettes')
      if (saved) {
        favorites.value = JSON.parse(saved)
      }
    }

    const toggleFavorite = (id) => {
      const index = favorites.value.indexOf(id)
      if (index > -1) {
        favorites.value.splice(index, 1)
      } else {
        favorites.value.push(id)
      }
      localStorage.setItem('favoritePalettes', JSON.stringify(favorites.value))
    }

    const isFavorite = (id) => {
      return favorites.value.includes(id)
    }

    const favoriteCount = computed(() => {
      return favorites.value.length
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

    const formatDate = (dateString) => {
      return new Date(dateString).toLocaleDateString('ru-RU')
    }

    const filteredPalettes = computed(() => {
      return props.savedPalettes.filter(palette => {
        const matchesSearch = palette.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
            palette.type.toLowerCase().includes(searchQuery.value.toLowerCase())
        const matchesType = filterType.value === 'all' || palette.type === filterType.value
        const matchesMood = filterMood.value === 'all' || palette.mood === filterMood.value

        return matchesSearch && matchesType && matchesMood
      })
    })

    const startEdit = (palette) => {
      editingPaletteId.value = palette.id
      editedName.value = palette.name
      nextTick(() => {
        if (editInput.value && editInput.value[0]) {
          editInput.value[0].focus()
        }
      })
    }

    const saveEdit = (id) => {
      if (editedName.value.trim()) {
        emit('update-palette', { id, name: editedName.value })
      }
      editingPaletteId.value = null
      editedName.value = ''
    }

    const cancelEdit = () => {
      setTimeout(() => {
        editingPaletteId.value = null
        editedName.value = ''
      }, 200)
    }

    const deletePalette = (id) => {
      if (confirm('Вы уверены, что хотите удалить эту палитру?')) {
        emit('delete-palette', id)
        const index = favorites.value.indexOf(id)
        if (index > -1) {
          favorites.value.splice(index, 1)
          localStorage.setItem('favoritePalettes', JSON.stringify(favorites.value))
        }
      }
    }

    const openShareModal = (palette) => {
      paletteToShare.value = palette
      showShareModal.value = true
    }

    const closeShareModal = () => {
      showShareModal.value = false
    }

    loadFavorites()

    return {
      searchQuery,
      filterType,
      filterMood,
      favorites,
      favoriteCount,
      editingPaletteId,
      editedName,
      editInput,
      showShareModal,
      paletteToShare,
      filteredPalettes,
      getHex,
      formatDate,
      toggleFavorite,
      isFavorite,
      startEdit,
      saveEdit,
      cancelEdit,
      deletePalette,
      openShareModal,
      closeShareModal
    }
  }
}
</script>

<style scoped>
.library-container {
  max-width: 1000px;
  margin: 0 auto;
}

h2 {
  text-align: center;
  margin-bottom: 2rem;
  color: #333;
}

.search-section {
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  margin-bottom: 2rem;
}

.filter-section {
  display: flex;
  gap: 1rem;
  align-items: center;
  flex-wrap: wrap;
  margin-top: 1rem;
}

.filter-section label {
  font-weight: bold;
  color: #666;
}

.select-input {
  padding: 0.5rem 1rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 1rem;
  cursor: pointer;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  color: #666;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.palettes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.palette-card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  overflow: hidden;
  transition: transform 0.2s;
}

.palette-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 6px 16px rgba(0,0,0,0.15);
}

.palette-header {
  padding: 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #eee;
}

.palette-header h3 {
  margin: 0;
  color: #333;
  font-size: 1.1rem;
}

.edit-name-input {
  flex: 1;
  padding: 0.5rem;
  border: 2px solid #667eea;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: bold;
}

.edit-name-input:focus {
  outline: none;
}

.favorite-button {
  background: none;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  transition: transform 0.2s;
}

.favorite-button:hover {
  transform: scale(1.2);
}

.palette-colors {
  display: flex;
  height: 100px;
}

.color-strip {
  flex: 1;
  cursor: pointer;
  transition: flex 0.3s;
}

.color-strip:hover {
  flex: 1.5;
}

.palette-meta {
  padding: 0.75rem 1rem;
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  border-bottom: 1px solid #eee;
}

.meta-item {
  font-size: 0.8rem;
  padding: 0.25rem 0.5rem;
  background: #f0f0f0;
  border-radius: 4px;
  color: #666;
}

.palette-actions {
  padding: 1rem;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr auto;
  gap: 0.5rem;
}

.action-button {
  padding: 0.5rem;
  border: none;
  border-radius: 6px;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s;
  font-size: 0.85rem;
}

.action-button:hover {
  transform: translateY(-2px);
}

.action-button.edit {
  background: #ffc107;
  color: #333;
}

.action-button.share {
  background: #17a2b8;
  color: white;
}

.action-button.delete {
  background: #dc3545;
  color: white;
}

.statistics {
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  text-align: center;
}

.statistics h3 {
  margin-bottom: 1rem;
  color: #333;
}

.statistics p {
  color: #666;
  margin: 0.5rem 0;
}
</style>
