<template>
  <div class="search-container">
    <label v-if="label">{{ label }}</label>
    <div class="search-wrapper">
      <input
          :value="modelValue"
          @input="$emit('update:modelValue', $event.target.value)"
          :placeholder="placeholder"
          class="search-input"
          type="text"
      />
      <button
          v-if="modelValue"
          @click="$emit('update:modelValue', '')"
          class="clear-btn"
      >
        ×
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SearchInput',
  props: {
    modelValue: {
      type: String,
      default: ''
    },
    label: {
      type: String,
      default: ''
    },
    placeholder: {
      type: String,
      default: 'Поиск...'
    }
  },
  emits: ['update:modelValue']
}
</script>

<style scoped>
.search-container {
  margin-bottom: 1rem;
}

.search-container label {
  display: block;
  margin-bottom: 0.5rem;
  font-size: 0.8125rem;
  font-weight: 500;
  color: #1d1d1f;
}

.search-wrapper {
  position: relative;
}

.search-input {
  width: 100%;
  padding: 0.625rem 2.5rem 0.625rem 1rem;
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 10px;
  font-size: 0.875rem;
  color: #1d1d1f;
  background: #f5f5f7;
  transition: all 0.2s ease;
  outline: none;
}

.search-input::placeholder {
  color: #aeaeb2;
}

.search-input:hover {
  background: #ebebed;
}

.search-input:focus {
  border-color: #007aff;
  background: #ffffff;
  box-shadow: 0 0 0 3px rgba(0, 122, 255, 0.1);
}

.clear-btn {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  background: #ebebed;
  border: none;
  font-size: 14px;
  cursor: pointer;
  color: #86868b;
  padding: 0;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
}

.clear-btn:hover {
  background: #ddd;
  color: #1d1d1f;
}
</style>
