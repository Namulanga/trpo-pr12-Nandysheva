<template>
  <div class="container">
    <header class="app-header">
      <h1>Менеджер задач (Vue 3 Options API)</h1>
      <p class="subtitle">Практическая работа №12 — ТРПО</p>
    </header>

    <!-- Панель воспроизведения состояний из ui_states.json -->
    <section class="panel state-tester">
      <span class="label">Тест состояний UI (ui_states.json):</span>
      <div class="btn-group">
        <button
          v-for="st in uiStates"
          :key="st.state"
          type="button"
          class="state-btn"
          :class="{ active: currentUiState === st.state }"
          @click="applyUiState(st)"
        >
          {{ st.state }}
        </button>
      </div>
    </section>

    <!-- Форма создания новой задачи с проверкой обязательного поля -->
    <section class="panel">
      <h2>Новая задача</h2>
      <form class="task-form" @submit.prevent="addItem" novalidate>
        <div class="form-group">
          <input
            v-model="newTitle"
            type="text"
            placeholder="Введите название задачи..."
            :class="{ 'input-error': formError }"
          />
          <span v-if="formError" class="error-text">{{ formError }}</span>
        </div>

        <select v-model="newStatus">
          <option value="new">Новая (new)</option>
          <option value="doing">В работе (doing)</option>
          <option value="done">Готово (done)</option>
        </select>

        <select v-model.number="newPriority">
          <option :value="1">Приоритет 1</option>
          <option :value="2">Приоритет 2</option>
          <option :value="3">Приоритет 3</option>
        </select>

        <button type="submit" class="btn-primary">Добавить</button>
      </form>
    </section>

    <!-- Панель фильтров и счётчики -->
    <section class="panel toolbar">
      <FilterPanel
        :filters="filters"
        :active-filter="currentFilter"
        @change-filter="setFilter"
      />
      <div class="counters">
        Показано: <strong>{{ filteredCount }}</strong> из <strong>{{ totalCount }}</strong>
        <span v-if="selectedId !== null"> | Выбрана ID: <strong>{{ selectedId }}</strong></span>
      </div>
    </section>

    <!-- Вывод интерфейсных состояний через v-if -->
    <main class="content-area">
      <div v-if="isLoading" class="state-box state-loading">
        Загрузка данных из dataset...
      </div>

      <div v-else-if="errorMessage" class="state-box state-error">
        <strong>Ошибка:</strong> {{ errorMessage }}
      </div>

      <div v-else-if="filteredItems.length === 0" class="state-box state-empty">
        Список задач пуст. Измените фильтр или добавьте новую задачу.
      </div>

      <ItemList
        v-else
        :items="filteredItems"
        :selected-id="selectedId"
        @select="selectItem"
        @remove="removeItem"
      />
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
        this.formError = 'Поле названия обязательно для заполнения';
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
        this.errorMessage = stateObj.message || 'Неизвестная ошибка';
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