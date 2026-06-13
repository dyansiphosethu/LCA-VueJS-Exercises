<template>
  <li class="cart-item">
    <div class="cart-item__info">
      <p class="cart-item__title">{{ item.title }}</p>
      <p class="cart-item__unit">R{{ item.price.toLocaleString() }} each</p>
    </div>

    <div class="cart-item__controls">
      <!-- Quantity stepper -->
      <div class="stepper">
        <button
          class="stepper__btn"
          aria-label="Decrease quantity"
          @click="change(-1)"
        >−</button>
        <span class="stepper__value">{{ item.quantity }}</span>
        <button
          class="stepper__btn"
          aria-label="Increase quantity"
          @click="change(1)"
        >+</button>
      </div>

      <!-- Line total -->
      <span class="cart-item__line-total">
        R{{ lineTotal.toLocaleString() }}
      </span>

      <!-- Remove -->
      <button
        class="cart-item__remove"
        aria-label="Remove item"
        @click="$emit('remove-item', item.id)"
      >✕</button>
    </div>
  </li>
</template>

<script>
export default {
  name: 'CartItem',
  props: {
    item: {
      type: Object,
      required: true,
    },
  },
  emits: ['update-quantity', 'remove-item'],

  computed: {
    lineTotal() {
      return this.item.price * this.item.quantity
    },
  },

  methods: {
    change(delta) {
      const newQty = this.item.quantity + delta
      this.$emit('update-quantity', { id: this.item.id, quantity: newQty })
    },
  },
}
</script>

<style scoped>
.cart-item {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  padding: 0.75rem 0;
  border-bottom: 1px solid var(--border);
  gap: 0.75rem;
}
.cart-item:last-child { border-bottom: none; }

.cart-item__info { flex: 1; min-width: 0; }
.cart-item__title {
  font-size: 0.88rem;
  font-weight: 600;
  line-height: 1.3;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.cart-item__unit {
  font-size: 0.75rem;
  color: var(--text-muted);
  margin-top: 0.15rem;
}

.cart-item__controls {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  flex-shrink: 0;
}

/* Stepper */
.stepper {
  display: flex;
  align-items: center;
  border: 1px solid var(--border);
  border-radius: 6px;
  overflow: hidden;
}
.stepper__btn {
  width: 28px;
  height: 28px;
  background: var(--bg);
  border: none;
  font-size: 1rem;
  line-height: 1;
  color: var(--text);
  transition: background 0.12s;
}
.stepper__btn:hover { background: var(--border); }
.stepper__value {
  width: 28px;
  text-align: center;
  font-size: 0.85rem;
  font-weight: 600;
}

/* Line total */
.cart-item__line-total {
  font-size: 0.88rem;
  font-weight: 700;
  min-width: 56px;
  text-align: right;
}

/* Remove */
.cart-item__remove {
  background: none;
  border: none;
  color: #C8B8A8;
  font-size: 0.75rem;
  padding: 0.2rem;
  line-height: 1;
  transition: color 0.12s;
}
.cart-item__remove:hover { color: var(--danger); }
</style>
