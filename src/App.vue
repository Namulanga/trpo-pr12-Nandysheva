<template>
  <div class="page">
    <header class="topbar">
      <div class="topbar-inner">
        <span class="topbar-title">Практическая работа 12</span>
        <span class="topbar-tag">ТРПО</span>
      </div>
    </header>

    <main class="container">
      <!-- Главная карточка (Hero) -->
      <section class="card hero-card">
        <span class="pill-badge">менеджер задач · Options API</span>
        <h1>Vue 3. Options API. Компоненты, состояние и проверка корректности</h1>
        <p class="muted">
          Данные загружаются из dataset (items.json, filters.json, ui_states.json).
        </p>

        <!-- Переключатель состояний UI из ui_states.json -->
        <div class="state-bar">
          <span class="state-label">Состояние UI:</span>
          <button
            v-for="st in uiStates"
            :key="st.state"
            type="button"
            class="chip-btn"
            :class="{ active: currentUiState === st.state }"
            @click="applyUiState(st)"
          >
            {{ st.state }}
          </button>
        </div>
      </section>

      <!-- 3 карточки сводки как на макете -->
      <section class="summary-grid">
        <div class="card summary-card">
          <h2>Всего задач</h2>
          <p class="accent-value">{{ totalCount }} в dataset</p>
        </div>

        <div class="card summary-card">
          <h2>Фильтр</h2>
          <p class="accent-value">{{ activeFilterTitle }} ({{ filteredCount }})</p>
        </div>

        <div class="card summary-card">
          <h2>Выбрано</h2>
          <p class="accent-value">
            {{ selectedId !== null ? `Задача #${selectedId}` : 'не выбрана' }}
          </p>
        </div>
      </section>

      <!-- Форма добавления и фильтры -->
      <section class="card">
        <div class="controls-header">
          <FilterPanel
            :filters="filters"
            :active-filter="currentFilter"
            @change-filter="setFilter"
          />
        </div>

        <form class="task-form" @submit.prevent="addItem" novalidate>
          <div class="form-group">
            <input
              v-model="newTitle"
              type="text"
              placeholder="Название новой задачи..."
              :class="{ 'input-error': formError }"
            />
            <span v-if="formError" class="error-text">{{ formError }}</span>
          </div>

          <select v-model="newStatus">
            <option value="new">Новая</option>
            <option value="doing">В работе</option>
            <option value="done">Готово</option>
          </select>

          <select v-model.number="newPriority">
            <option :value="1">Приоритет 1</option>
            <option :value="2">Приоритет 2</option>
            <option :value="3">Приоритет 3</option>
          </select>

          <button type="submit" class="btn-primary">Добавить задачу</button>
        </form>
      </section>

      <!-- Нижний блок со списком / состояниями -->
      <section class="card">
        <div v-if="isLoading" class="state-box">
          Загрузка данных из dataset...
        </div>

        <div v-else-if="errorMessage" class="state-box state-error">
          Ошибка: {{ errorMessage }}
        </div>

        <div v-else-if="filteredItems.length === 0" class="state-box">
          Нет задач для отображения.
        </div>

        <ItemList
          v-else
          :items="filteredItems"
          :selected-id="selectedId"
          @select="selectItem"
          @remove="removeItem"
        />
      </section>
    </main>
  </div>
</template>

<script>
import FilterPanel from './components/FilterPanel.vue';
import ItemList from './components/ItemList.vue';

import rawItems from './data/items.json';
import rawFilters from './data/filters.json';
import rawUiStates from './data/ui_states.json';

export default {
  name: 'App',
  components: {
    FilterPanel,
    ItemList
  },
  data() {
    return {
      items: [],
      filters: [],
      uiStates: [],
      currentFilter: 'all',
      currentUiState: 'loading',
      isLoading: true,
      errorMessage: '',
      selectedId: null,
      newTitle: '',
      newStatus: 'new',
      newPriority: 1,
      formError: ''
    };
  },
  computed: {
    filteredItems() {
      if (this.currentFilter === 'all') {
        return this.items;
      }
      return this.items.filter((item) => item.status === this.currentFilter);
    },
    totalCount() {
      return this.items.length;
    },
    filteredCount() {
      return this.filteredItems.length;
    },
    activeFilterTitle() {
      const found = this.filters.find((f) => f.id === this.currentFilter);
      return found ? found.title : 'Все';
    }
  },
  mounted() {
    this.initData();
  },
  methods: {
    initData() {
      this.isLoading = true;
      this.errorMessage = '';
      this.uiStates = rawUiStates;
      this.filters = rawFilters;

      setTimeout(() => {
        this.items = [...rawItems];
        this.isLoading = false;
        this.currentUiState = 'success';
      }, 250);
    },
    setFilter(filterId) {
      this.currentFilter = filterId;
    },
    selectItem(id) {
      this.selectedId = this.selectedId === id ? null : id;
    },
    removeItem(id) {
      this.items = this.items.filter((item) => item.id !== id);
      if (this.selectedId === id) {
        this.selectedId = null;
      }
    },
    addItem() {
      const cleanTitle = this.newTitle.trim();
      if (!cleanTitle) {
        this.formError = 'Введите название задачи';
        return;
      }

      this.formError = '';
      const nextId = this.items.length > 0
        ? Math.max(...this.items.map((i) => i.id)) + 1
        : 1;

      this.items.unshift({
        id: nextId,
        title: cleanTitle,
        status: this.newStatus,
        priority: this.newPriority
      });

      this.newTitle = '';
      this.newStatus = 'new';
      this.newPriority = 1;
      this.errorMessage = '';
      this.isLoading = false;
      this.currentUiState = 'success';
    },
    applyUiState(stateObj) {
      this.currentUiState = stateObj.state;

      if (stateObj.state === 'loading') {
        this.isLoading = true;
        this.errorMessage = '';
      } else if (stateObj.state === 'error') {
        this.isLoading = false;
        this.errorMessage = stateObj.message || 'Test error';
      } else if (stateObj.state === 'empty') {
        this.isLoading = false;
        this.errorMessage = '';
        this.items = [];
      } else if (stateObj.state === 'success') {
        this.isLoading = false;
        this.errorMessage = '';
        this.items = [...rawItems];
      }
    }
  }
};
</script>