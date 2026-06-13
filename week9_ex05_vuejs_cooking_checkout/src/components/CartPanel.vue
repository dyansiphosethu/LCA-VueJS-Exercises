<template>
  <div class="cart">
    <!-- Empty state -->
    <div v-if="cart.length === 0" class="cart__empty">
      <span class="cart__empty-icon">🛒</span>
      <p>Your cart is empty.</p>
      <p class="cart__empty-hint">Add a class from the catalogue to get started.</p>
    </div>

    <!-- Cart items -->
    <template v-else>
      <ul class="cart__list">
        <CartItem
          v-for="item in cart"
          :key="item.id"
          :item="item"
          @update-quantity="$emit('update-quantity', $event)"
          @remove-item="$emit('remove-item', $event)"
        />
      </ul>

      <!-- Price Summary -->
      <div class="summary">
        <div class="summary__row">
          <span>Subtotal</span>
          <span>R{{ subtotal.toLocaleString('en-ZA', { minimumFractionDigits: 2 }) }}</span>
        </div>
        <div class="summary__row">
          <span>VAT (15%)</span>
          <span>R{{ tax.toLocaleString('en-ZA', { minimumFractionDigits: 2 }) }}</span>
        </div>
        <div class="summary__row summary__row--total">
          <span>Grand Total</span>
          <span>R{{ grandTotal.toLocaleString('en-ZA', { minimumFractionDigits: 2 }) }}</span>
        </div>
      </div>

      <!-- Checkout & Clear -->
      <button class="btn-checkout">Proceed to Checkout</button>
      <button class="btn-clear" @click="$emit('clear-cart')">Clear Cart</button>
    </template>
  </div>
</template>

<script>
import CartItem from './CartItem.vue'

const TAX_RATE = 0.15

export default {
  name: 'CartPanel',
  components: { CartItem },

  props: {
    cart: {
      type: Array,
      required: true,
    },
  },

  emits: ['update-quantity', 'remove-item', 'clear-cart'],

  computed: {
    subtotal() {
      return this.cart.reduce((sum, item) => sum + item.price * item.quantity, 0)
    },
    tax() {
      return this.subtotal * TAX_RATE
    },
    grandTotal() {
      return this.subtotal + this.tax
    },
  },
}
</script>

<style scoped>
.cart {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: 1.25rem;
  position: sticky;
  top: 1.5rem;
}

/* Empty state */
.cart__empty {
  text-align: center;
  padding: 2.5rem 1rem;
  color: var(--text-muted);
}
.cart__empty-icon { font-size: 2.5rem; display: block; margin-bottom: 0.75rem; }
.cart__empty p    { font-size: 0.95rem; font-weight: 500; }
.cart__empty-hint { font-size: 0.8rem; margin-top: 0.3rem; color: #AAA39B; }

/* List */
.cart__list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
  margin-bottom: 1rem;
}

/* Price Summary */
.summary {
  border-top: 1px solid var(--border);
  padding-top: 0.9rem;
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
  margin-bottom: 1rem;
}
.summary__row {
  display: flex;
  justify-content: space-between;
  font-size: 0.88rem;
  color: var(--text-muted);
}
.summary__row--total {
  font-size: 1rem;
  font-weight: 700;
  color: var(--text);
  border-top: 1px solid var(--border);
  padding-top: 0.6rem;
  margin-top: 0.15rem;
}

/* Buttons */
.btn-checkout {
  width: 100%;
  padding: 0.75rem;
  background: var(--text);
  color: #fff;
  border: none;
  border-radius: var(--radius);
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 0.03em;
  margin-bottom: 0.6rem;
  transition: background 0.15s;
}
.btn-checkout:hover { background: #333; }

.btn-clear {
  width: 100%;
  padding: 0.6rem;
  background: transparent;
  color: var(--danger);
  border: 1px solid var(--danger);
  border-radius: var(--radius);
  font-size: 0.82rem;
  font-weight: 500;
  transition: background 0.15s, color 0.15s;
}
.btn-clear:hover {
  background: var(--danger);
  color: #fff;
}
</style>
