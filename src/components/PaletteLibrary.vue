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
  margin-bottom: 1.5rem;
  color: #1d1d1f;
  font-size: 1.75rem;
  font-weight: 600;
  letter-spacing: -0.02em;
}

/* Search Section */
.search-section {
  background: #ffffff;
  padding: 1.25rem 1.5rem;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  margin-bottom: 1.5rem;
}

.filter-section {
  display: flex;
  gap: 1rem;
  align-items: center;
  flex-wrap: wrap;
  margin-top: 1rem;
}

.filter-section label {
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

/* Empty State */
.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  color: #86868b;
  background: #ffffff;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}

.empty-state p {
  font-size: 0.9375rem;
}

/* Palettes Grid */
.palettes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.palette-card {
  background: #ffffff;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  overflow: hidden;
  transition: all 0.25s ease;
}

.palette-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
}

.palette-header {
  padding: 1rem 1.25rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

.palette-header h3 {
  margin: 0;
  color: #1d1d1f;
  font-size: 1rem;
  font-weight: 600;
}

.edit-name-input {
  flex: 1;
  padding: 0.5rem 0.75rem;
  border: 2px solid #007aff;
  border-radius: 8px;
  font-size: 0.9375rem;
  font-weight: 600;
  color: #1d1d1f;
  outline: none;
}

.favorite-button {
  background: none;
  border: none;
  font-size: 1.25rem;
  cursor: pointer;
  transition: transform 0.2s ease;
  padding: 0.25rem;
}

.favorite-button:hover {
  transform: scale(1.2);
}

.palette-colors {
  display: flex;
  height: 80px;
}

.color-strip {
  flex: 1;
  cursor: pointer;
  transition: flex 0.3s ease;
}

.color-strip:hover {
  flex: 1.5;
}

.palette-meta {
  padding: 0.75rem 1.25rem;
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

.meta-item {
  font-size: 0.6875rem;
  padding: 0.25rem 0.625rem;
  background: #f5f5f7;
  border-radius: 6px;
  color: #86868b;
  font-weight: 500;
  text-transform: capitalize;
}

.palette-actions {
  padding: 0.875rem 1.25rem;
  display: flex;
  gap: 0.5rem;
}

.action-button {
  flex: 1;
  padding: 0.5rem 0.75rem;
  border: none;
  border-radius: 8px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 0.75rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.25rem;
}

.action-button:hover {
  transform: translateY(-1px);
}

.action-button:active {
  transform: scale(0.98);
}

.action-button.edit {
  background: #f5f5f7;
  color: #1d1d1f;
}

.action-button.edit:hover {
  background: #ebebed;
}

.action-button.share {
  background: #007aff;
  color: #ffffff;
}

.action-button.share:hover {
  background: #0056b3;
}

.action-button.delete {
  background: #fff0f0;
  color: #ff3b30;
}

.action-button.delete:hover {
  background: #ffe5e5;
}

/* Statistics */
.statistics {
  background: #ffffff;
  padding: 1.25rem 1.5rem;
  border-radius: 14px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  text-align: center;
}

.statistics h3 {
  margin-bottom: 0.75rem;
  color: #1d1d1f;
  font-size: 1rem;
  font-weight: 600;
}

.statistics p {
  color: #86868b;
  margin: 0.375rem 0;
  font-size: 0.875rem;
}

/* Responsive */
@media (max-width: 640px) {
  .palettes-grid {
    grid-template-columns: 1fr;
  }
  
  .filter-section {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
