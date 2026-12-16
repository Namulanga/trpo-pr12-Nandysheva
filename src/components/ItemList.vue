<template>
  <article
    class="item-card"
    :class="{ selected: isSelected }"
    @click="onSelect"
  >
    <div class="item-header">
      <span class="item-id">#{{ item.id }}</span>
      <span class="badge" :class="`status-${item.status}`">
        {{ statusLabel }}
      </span>
    </div>

    <h3 class="item-title">{{ item.title }}</h3>

    <div class="item-footer">
      <span class="item-priority">Приоритет: {{ item.priority }}</span>
      <button
        type="button"
        class="btn-delete"
        @click.stop="onRemove"
      >
        Удалить
      </button>
    </div>
  </article>
</template>

<script>
export default {
  name: 'ItemCard',
  props: {
    item: {
      type: Object,
      required: true
    },
    isSelected: {
      type: Boolean,
      default: false
    }
  },
  emits: ['select', 'remove'],
  computed: {
    statusLabel() {
      const map = {
        new: 'Новая',
        doing: 'В работе',
        done: 'Готово'
      };
      return map[this.item.status] || this.item.status;
    }
  },
  methods: {
    onSelect() {
      this.$emit('select', this.item.id);
    },
    onRemove() {
      this.$emit('remove', this.item.id);
    }
  }
};
</script>