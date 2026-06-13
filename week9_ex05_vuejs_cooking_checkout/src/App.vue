<template>
  <div class="app">
    <!-- ── Header ── -->
    <header class="site-header">
      <div class="header-inner">
        <div class="logo">
          <span class="logo-mark">🍳</span>
          <span class="logo-text">Cooking <em>Masterclass</em></span>
        </div>
        <p class="header-tagline">Elevate your kitchen craft</p>
      </div>
    </header>

    <!-- ── Main Layout ── -->
    <main class="layout">
      <!-- Catalogue -->
      <section class="catalogue-panel">
        <h2 class="panel-title">Available Classes</h2>
        <div class="course-grid">
          <CourseCard
            v-for="course in courses"
            :key="course.id"
            :course="course"
            @add-to-cart="addToCart"
          />
        </div>
      </section>

      <!-- Cart -->
      <aside class="cart-panel">
        <h2 class="panel-title">Your Cart</h2>
        <CartPanel
          :cart="cart"
          @update-quantity="updateQuantity"
          @remove-item="removeItem"
          @clear-cart="clearCart"
        />
      </aside>
    </main>
  </div>
</template>

<script>
import CourseCard from './components/CourseCard.vue'
import CartPanel  from './components/CartPanel.vue'

const COURSES = [
  {
    id: 1,
    title: 'French Knife Skills',
    chef: 'Chef Marie Dubois',
    description: 'Master the fundamental cuts every cook needs — julienne, brunoise, chiffonade, and more.',
    price: 349,
    duration: '3 hours',
    level: 'Beginner',
    soldOut: false,
  },
  {
    id: 2,
    title: 'Pasta from Scratch',
    chef: 'Chef Lorenzo Bianchi',
    description: 'Hand-roll silky fresh pasta doughs and craft three classic sauces from market ingredients.',
    price: 425,
    duration: '4 hours',
    level: 'Beginner',
    soldOut: false,
  },
  {
    id: 3,
    title: 'The Art of Sourdough',
    chef: 'Chef Amara Osei',
    description: 'Understand fermentation, hydration ratios, and scoring to bake an open-crumb country loaf.',
    price: 390,
    duration: '5 hours',
    level: 'Intermediate',
    soldOut: true,
  },
  {
    id: 4,
    title: 'Japanese Ramen Lab',
    chef: 'Chef Yuki Tanaka',
    description: 'Build tonkotsu, shoyu, and miso broths from bones up, and hand-pull your own noodles.',
    price: 510,
    duration: '6 hours',
    level: 'Intermediate',
    soldOut: false,
  },
  {
    id: 5,
    title: 'Classic French Sauces',
    chef: 'Chef Pierre Lefèvre',
    description: 'The five mother sauces and their derivatives — the backbone of Western culinary technique.',
    price: 460,
    duration: '4 hours',
    level: 'Advanced',
    soldOut: false,
  },
  {
    id: 6,
    title: 'Sushi Fundamentals',
    chef: 'Chef Hana Mori',
    description: 'Rice seasoning, fish selection, nigiri shaping, and maki rolling taught with precision.',
    price: 550,
    duration: '5 hours',
    level: 'Advanced',
    soldOut: true,
  },
]

const STORAGE_KEY = 'cm_cart'

export default {
  name: 'App',
  components: { CourseCard, CartPanel },

  data() {
    return {
      courses: COURSES,
      cart: this.loadCart(),
    }
  },

  methods: {
    loadCart() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY)
        return saved ? JSON.parse(saved) : []
      } catch {
        return []
      }
    },

    saveCart() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(this.cart))
      } catch {
        // storage unavailable — silently continue
      }
    },

    addToCart(course) {
      const existing = this.cart.find(item => item.id === course.id)
      if (existing) {
        existing.quantity += 1
      } else {
        this.cart.push({ ...course, quantity: 1 })
      }
      this.saveCart()
    },

    updateQuantity({ id, quantity }) {
      const item = this.cart.find(i => i.id === id)
      if (!item) return
      if (quantity < 1) {
        this.removeItem(id)
      } else {
        item.quantity = quantity
        this.saveCart()
      }
    },

    removeItem(id) {
      this.cart = this.cart.filter(i => i.id !== id)
      this.saveCart()
    },

    clearCart() {
      this.cart = []
      this.saveCart()
    },
  },
}
</script>

<style scoped>
/* ── Header ── */
.site-header {
  background: var(--text);
  color: #fff;
  padding: 1.25rem 2rem;
}
.header-inner {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 2rem;
}
.logo {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-family: var(--font-display);
  font-size: 1.4rem;
  letter-spacing: -0.01em;
}
.logo-mark { font-size: 1.6rem; }
.logo em { color: var(--accent); font-style: normal; }
.header-tagline {
  font-size: 0.8rem;
  color: rgba(255,255,255,0.5);
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

/* ── Layout ── */
.layout {
  max-width: 1200px;
  margin: 2rem auto;
  padding: 0 1.5rem 4rem;
  display: grid;
  grid-template-columns: 1fr 380px;
  gap: 2rem;
  align-items: start;
}

.panel-title {
  font-family: var(--font-display);
  font-size: 1.4rem;
  font-weight: 700;
  margin-bottom: 1.25rem;
  padding-bottom: 0.6rem;
  border-bottom: 2px solid var(--accent);
  display: inline-block;
}

.course-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.25rem;
}

/* ── Responsive ── */
@media (max-width: 900px) {
  .layout {
    grid-template-columns: 1fr;
  }
  .cart-panel {
    order: -1;
  }
}
</style>
