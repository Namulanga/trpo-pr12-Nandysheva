<template>
  <div class="filter-panel">
    <button
      v-for="filter in filters"
      :key="filter.id"
      type="button"
      class="filter-btn"
      :class="{ active: activeFilter === filter.id }"
      @click="selectFilter(filter.id)"
    >
      {{ filter.title }}
    </button>
  </div>
</template>

<script>
export default {
  name: 'FilterPanel',
  props: {
    filters: {
      type: Array,
      required: true
    },
    activeFilter: {
      type: String,
      required: true
    }
  },
  emits: ['change-filter'],
  methods: {
    selectFilter(filterId) {
      this.$emit('change-filter', filterId);
    }
  }
};
</script>