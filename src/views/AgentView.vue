<template>
  <div class="agent-page">
    <header class="header">
      <div class="container">
        <div class="header-content">
          <div class="logo">
            <router-link to="/"><h2>BuildEstate</h2></router-link>
          </div>
          <nav class="nav-menu desktop-nav">
            <router-link to="/" class="nav-link">Home</router-link>
            <router-link to="/about" class="nav-link">About</router-link>
            <router-link to="/agents" class="nav-link router-link-active">Agents</router-link>
            <router-link to="/sales" class="nav-link">Sales</router-link>
            <router-link to="/contact" class="nav-link">Contact</router-link>
          </nav>
          <div class="header-actions">
            <button class="btn btn-secondary desktop-only" @click="toggleCart">
              <i class="fas fa-shopping-cart"></i>
              <span v-if="cartItems.length">({{ cartItems.length }})</span>
            </button>
            <button
              class="navbar-toggler"
              @click="toggleMobileMenu"
              :class="{ active: isMobileMenuOpen }"
            >
              <span class="hamburger-line"></span>
              <span class="hamburger-line"></span>
              <span class="hamburger-line"></span>
            </button>
          </div>
        </div>

        <div class="mobile-menu" :class="{ active: isMobileMenuOpen }">
          <div class="mobile-menu-header">
            <h3>BuildEstate</h3>
            <button class="close-btn" @click="toggleMobileMenu">×</button>
          </div>
          <nav class="mobile-nav">
            <router-link to="/" class="mobile-nav-link" @click="closeMobileMenu">Home</router-link>
            <router-link to="/about" class="mobile-nav-link" @click="closeMobileMenu"
              >About</router-link
            >
            <router-link
              to="/agents"
              class="mobile-nav-link router-link-active"
              @click="closeMobileMenu"
              >Agents</router-link
            >
            <router-link to="/sales" class="mobile-nav-link" @click="closeMobileMenu"
              >Sales</router-link
            >
            <router-link to="/contact" class="mobile-nav-link" @click="closeMobileMenu"
              >Contact</router-link
            >
            <button
              class="btn btn-secondary cart-btn"
              @click="
                () => {
                  toggleCart()
                  closeMobileMenu()
                }
              "
            >
              Cart <span v-if="cartItems.length">({{ cartItems.length }})</span>
            </button>
          </nav>
        </div>
      </div>
    </header>

    <main class="content">
      <section class="hero">
        <div class="container">
          <h1 class="hero-title">Agents' Marketplace</h1>
          <p class="hero-subtitle">Browse properties and purchase instantly for your clients.</p>
        </div>
      </section>

      <section class="catalog">
        <div class="container">
          <div class="toolbar">
            <input
              v-model="search"
              type="text"
              placeholder="Search property, city, price..."
              class="input"
            />
            <select v-model="sortBy" class="input select">
              <option value="recent">Recently added</option>
              <option value="price_asc">Price: Low to High</option>
              <option value="price_desc">Price: High to Low</option>
            </select>
          </div>

          <div class="grid">
            <div v-for="p in filteredAndSorted" :key="p.id" class="card">
              <div class="image">
                <img :src="p.image" :alt="p.title" />
                <div class="badge">{{ p.tag }}</div>
                <button class="wish"><i class="fas fa-heart"></i></button>
              </div>
              <div class="card-body">
                <h3 class="title">{{ p.title }}</h3>
                <p class="location"><i class="fas fa-map-marker-alt"></i> {{ p.location }}</p>
                <div class="row">
                  <span class="price">${{ p.price }}</span>
                  <div style="display: flex; gap: 0.5rem">
                    <button class="btn btn-primary" @click="addToCart(p)">Add to Cart</button>
                    <button class="btn btn-secondary" @click="buyNow(p)">Buy Now</button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <aside class="cart" :class="{ open: isCartOpen }">
      <div class="cart-header">
        <h3>Cart</h3>
        <button class="close" @click="toggleCart">×</button>
      </div>
      <div class="cart-body" v-if="cartItems.length">
        <div class="cart-item" v-for="item in cartItems" :key="item.id">
          <img :src="item.image" :alt="item.title" />
          <div class="info">
            <h4>{{ item.title }}</h4>
            <p class="muted">{{ item.location }}</p>
            <div class="qty-row">
              <button @click="decrement(item)">-</button>
              <span>{{ item.qty }}</span>
              <button @click="increment(item)">+</button>
            </div>
          </div>
          <div class="price">${{ item.price * item.qty }}</div>
          <button class="remove" @click="removeFromCart(item.id)">Remove</button>
        </div>
        <div class="cart-footer">
          <div class="total">
            Total: <strong>${{ total }}</strong>
          </div>
          <button class="btn btn-primary w100" @click="checkout">Checkout</button>
        </div>
      </div>
      <div class="cart-empty" v-else>
        <p>Your cart is empty.</p>
      </div>
    </aside>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const isMobileMenuOpen = ref(false)
const isCartOpen = ref(false)
const search = ref('')
const sortBy = ref('recent')

// Sample properties (mirrors HomeView featured list)
const properties = ref([
  {
    id: 1,
    title: 'The Grand Estate',
    location: 'Downtown District',
    price: 521,
    tag: 'Featured',
    image: 'https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=800&h=600&fit=crop',
  },
  {
    id: 2,
    title: 'Hostel Estate',
    location: 'University Area',
    price: 412,
    tag: 'New',
    image: 'https://images.unsplash.com/photo-1512917774080-9991f1c4c750?w=800&h=600&fit=crop',
  },
  {
    id: 3,
    title: 'The Great Hotel',
    location: 'Business District',
    price: 261,
    tag: 'Popular',
    image: 'https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=800&h=600&fit=crop',
  },
  {
    id: 4,
    title: 'Voxy Estate',
    location: 'Luxury Quarter',
    price: 652,
    tag: 'Premium',
    image: 'https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=800&h=600&fit=crop',
  },
])

const cartItems = ref([])

const filteredAndSorted = computed(() => {
  const term = search.value.trim().toLowerCase()
  let list = properties.value.filter(
    (p) =>
      p.title.toLowerCase().includes(term) ||
      p.location.toLowerCase().includes(term) ||
      String(p.price).includes(term),
  )
  if (sortBy.value === 'price_asc') list = list.slice().sort((a, b) => a.price - b.price)
  if (sortBy.value === 'price_desc') list = list.slice().sort((a, b) => b.price - a.price)
  return list
})

const addToCart = (p) => {
  const existing = cartItems.value.find((i) => i.id === p.id)
  if (existing) existing.qty += 1
  else cartItems.value.push({ ...p, qty: 1 })
}

const removeFromCart = (id) => {
  cartItems.value = cartItems.value.filter((i) => i.id !== id)
}

const increment = (item) => {
  item.qty += 1
}
const decrement = (item) => {
  if (item.qty > 1) item.qty -= 1
}

const total = computed(() => cartItems.value.reduce((sum, i) => sum + i.price * i.qty, 0))

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}
const toggleCart = () => {
  isCartOpen.value = !isCartOpen.value
}

async function getSwal() {
  try {
    const { default: Swal } = await import('https://cdn.skypack.dev/sweetalert2')
    return Swal
  } catch (e) {
    return null
  }
}

const buyNow = async (p) => {
  const Swal = await getSwal()
  if (Swal) {
    const res = await Swal.fire({
      title: 'Confirm purchase',
      html: `<div style="text-align:left"><strong>${p.title}</strong><br/><span style=\"color:#6b7280\">${p.location}</span><br/><strong>$${p.price}</strong></div>`,
      icon: 'question',
      showCancelButton: true,
      confirmButtonText: 'Yes, buy it',
      cancelButtonText: 'Cancel',
    })
    if (res.isConfirmed) {
      await Swal.fire({
        icon: 'success',
        title: 'Purchased!',
        text: `${p.title} bought successfully.`,
        timer: 1500,
        showConfirmButton: false,
      })
    }
    return
  }
  if (confirm(`Buy ${p.title} for $${p.price}?`)) alert('Purchased!')
}

const checkout = async () => {
  if (!cartItems.value.length) return
  const Swal = await getSwal()
  const summary = cartItems.value
    .map((i) => `${i.title} x${i.qty} - $${i.price * i.qty}`)
    .join('<br/>')
  if (Swal) {
    const res = await Swal.fire({
      title: 'Confirm checkout',
      html: `<div style="text-align:left">${summary}<hr/><strong>Total: $${total.value}</strong></div>`,
      icon: 'question',
      showCancelButton: true,
      confirmButtonText: 'Pay now',
      cancelButtonText: 'Cancel',
    })
    if (!res.isConfirmed) return
    await Swal.fire({
      icon: 'success',
      title: 'Payment successful',
      text: `Total paid: $${total.value}`,
      timer: 1600,
      showConfirmButton: false,
    })
  } else {
    if (!confirm(`Confirm checkout for total $${total.value}?`)) return
    alert('Payment successful')
  }
  cartItems.value = []
  isCartOpen.value = false
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.agent-page {
  font-family:
    'Inter',
    -apple-system,
    BlinkMacSystemFont,
    'Segoe UI',
    Roboto,
    sans-serif;
  color: #333;
  overflow-x: hidden;
}
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Header */
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid #e1e5e9;
  z-index: 1000;
}
.header-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 0;
}
.logo a {
  text-decoration: none;
}
.logo h2 {
  font-size: 1.6rem;
  font-weight: 700;
  background: linear-gradient(135deg, #667eea, #764ba2);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
.desktop-nav {
  display: flex;
  gap: 1.5rem;
}
.nav-link {
  text-decoration: none;
  color: #333;
  font-weight: 600;
}
.nav-link:hover,
.router-link-active {
  color: #667eea;
}
.header-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}
.btn {
  padding: 0.6rem 1rem;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}
.btn-primary {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: #fff;
}
.btn-secondary {
  background: #fff;
  color: #667eea;
  border: 2px solid #667eea;
}
.btn-primary:hover,
.btn-secondary:hover {
  transform: translateY(-2px);
}
.navbar-toggler {
  display: none;
  flex-direction: column;
  width: 36px;
  height: 36px;
  background: #fff;
  border: 2px solid #e1e5e9;
  border-radius: 8px;
  justify-content: center;
  align-items: center;
}
.hamburger-line {
  width: 18px;
  height: 2px;
  background: #333;
  margin: 2px 0;
  border-radius: 2px;
}

/* Mobile menu */
.mobile-menu {
  position: fixed;
  top: 0;
  right: -100%;
  width: 300px;
  height: 100vh;
  background: #fff;
  box-shadow: -5px 0 15px rgba(0, 0, 0, 0.1);
  transition: right 0.3s ease;
  z-index: 999;
  display: flex;
  flex-direction: column;
}
.mobile-menu.active {
  right: 0;
}
.mobile-menu-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.25rem;
  border-bottom: 1px solid #e1e5e9;
}
.mobile-menu-header h3 {
  margin: 0;
  background: linear-gradient(135deg, #667eea, #764ba2);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
.close-btn {
  background: #f8fafc;
  border: none;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  font-size: 1.2rem;
  cursor: pointer;
}
.mobile-nav {
  padding: 0.5rem 0;
}
.mobile-nav-link {
  display: block;
  padding: 0.9rem 1.25rem;
  color: #333;
  text-decoration: none;
}
.mobile-nav-link:hover,
.mobile-nav .router-link-active {
  background: #f5f7fb;
  color: #667eea;
}
.cart-btn {
  width: calc(100% - 2.5rem);
  margin: 1rem 1.25rem;
}

/* Hero */
.hero {
  padding: 110px 0 50px;
  background: linear-gradient(135deg, #f5f7fa, #c3cfe2);
  text-align: center;
}
.hero-title {
  font-size: 2.2rem;
  font-weight: 800;
}
.hero-subtitle {
  color: #666;
  margin-top: 0.5rem;
}

/* Toolbar */
.toolbar {
  display: flex;
  gap: 1rem;
  margin: 1.5rem 0;
  flex-wrap: wrap;
}
.input {
  flex: 1;
  min-width: 230px;
  padding: 0.9rem 1rem;
  border: 2px solid #e1e5e9;
  border-radius: 10px;
  font-size: 0.95rem;
}
.select {
  max-width: 220px;
}

/* Grid */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.25rem;
}
.card {
  background: #fff;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  transition: transform 0.2s;
}
.card:hover {
  transform: translateY(-6px);
}
.image {
  position: relative;
  height: 200px;
  overflow: hidden;
}
.image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}
.card:hover .image img {
  transform: scale(1.06);
}
.badge {
  position: absolute;
  top: 12px;
  right: 12px;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: #fff;
  padding: 0.3rem 0.6rem;
  border-radius: 14px;
  font-size: 0.75rem;
  font-weight: 700;
}
.wish {
  position: absolute;
  left: 12px;
  top: 12px;
  background: rgba(255, 255, 255, 0.9);
  border: none;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  cursor: pointer;
}
.card-body {
  padding: 1rem;
}
.title {
  font-size: 1.05rem;
  font-weight: 700;
  margin-bottom: 0.25rem;
}
.location {
  color: #666;
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
}
.row {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.price {
  font-size: 1.2rem;
  font-weight: 800;
  color: #667eea;
}

/* Cart */
.cart {
  position: fixed;
  top: 0;
  right: -100%;
  width: 360px;
  max-width: 90vw;
  height: 100vh;
  background: #fff;
  box-shadow: -8px 0 24px rgba(0, 0, 0, 0.12);
  transition: right 0.3s ease;
  z-index: 1001;
  display: flex;
  flex-direction: column;
}
.cart.open {
  right: 0;
}
.cart-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 1.25rem;
  border-bottom: 1px solid #e1e5e9;
}
.cart-header h3 {
  margin: 0;
}
.cart-header .close {
  background: #f8fafc;
  border: none;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  font-size: 1.2rem;
  cursor: pointer;
}
.cart-body {
  padding: 1rem;
  overflow: auto;
}
.cart-item {
  display: grid;
  grid-template-columns: 64px 1fr auto auto;
  gap: 0.75rem;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid #f1f5f9;
}
.cart-item img {
  width: 64px;
  height: 64px;
  object-fit: cover;
  border-radius: 8px;
}
.cart-item .info h4 {
  margin: 0 0 0.25rem 0;
  font-size: 0.95rem;
}
.cart-item .muted {
  color: #6b7280;
  font-size: 0.85rem;
}
.qty-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 0.25rem;
}
.qty-row button {
  width: 28px;
  height: 28px;
  border: 1px solid #e1e5e9;
  background: #fff;
  border-radius: 6px;
  cursor: pointer;
}
.cart-item .price {
  font-weight: 700;
  color: #111827;
  padding: 0 0.5rem;
}
.remove {
  background: transparent;
  color: #ef4444;
  border: none;
  cursor: pointer;
}
.cart-footer {
  padding-top: 1rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.w100 {
  width: 100%;
  margin-left: 1rem;
}

/* Responsive */
@media (max-width: 768px) {
  .desktop-only {
    display: none;
  }
  .desktop-nav {
    display: none;
  }
  .navbar-toggler {
    display: flex;
  }
  .hero-title {
    font-size: 1.8rem;
  }
}
</style>
