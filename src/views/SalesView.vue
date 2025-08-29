<template>
  <div class="sales-page">
    <header class="header">
      <div class="container">
        <div class="header-content">
          <div class="logo">
            <router-link to="/"><h2>BuildEstate</h2></router-link>
          </div>
          <nav class="nav-menu desktop-nav">
            <router-link to="/" class="nav-link">Home</router-link>
            <router-link to="/about" class="nav-link">About</router-link>
            <router-link to="/agents" class="nav-link">Agents</router-link>
            <router-link to="/sales" class="nav-link router-link-active">Sales</router-link>
            <router-link to="/contact" class="nav-link">Contact</router-link>
          </nav>
          <div class="header-actions">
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
            <router-link to="/agents" class="mobile-nav-link" @click="closeMobileMenu"
              >Agents</router-link
            >
            <router-link
              to="/sales"
              class="mobile-nav-link router-link-active"
              @click="closeMobileMenu"
              >Sales</router-link
            >
            <router-link to="/contact" class="mobile-nav-link" @click="closeMobileMenu"
              >Contact</router-link
            >
          </nav>
        </div>
      </div>
    </header>

    <main class="content">
      <section class="hero">
        <div class="container">
          <h1 class="hero-title">List & Manage Properties for Sale</h1>
          <p class="hero-subtitle">
            Create new listings, track status, and mark properties as sold.
          </p>
        </div>
      </section>

      <section class="form-section">
        <div class="container">
          <div class="form-card">
            <h2>Create a New Listing</h2>
            <form @submit.prevent="createListing" class="listing-form">
              <div class="row">
                <div class="group">
                  <label for="title">Title *</label>
                  <input id="title" v-model="draft.title" type="text" class="input" required />
                </div>
                <div class="group">
                  <label for="price">Price (USD) *</label>
                  <input
                    id="price"
                    v-model.number="draft.price"
                    type="number"
                    min="1"
                    class="input"
                    required
                  />
                </div>
              </div>
              <div class="row">
                <div class="group">
                  <label for="location">Location *</label>
                  <input
                    id="location"
                    v-model="draft.location"
                    type="text"
                    class="input"
                    required
                  />
                </div>
                <div class="group">
                  <label for="tag">Tag</label>
                  <select id="tag" v-model="draft.tag" class="input">
                    <option value="Featured">Featured</option>
                    <option value="New">New</option>
                    <option value="Popular">Popular</option>
                    <option value="Premium">Premium</option>
                  </select>
                </div>
              </div>
              <div class="group">
                <label for="image">Image URL *</label>
                <input
                  id="image"
                  v-model="draft.image"
                  type="url"
                  class="input"
                  required
                  placeholder="https://..."
                />
              </div>
              <div class="actions">
                <button type="submit" class="btn btn-primary">Add Listing</button>
                <button type="button" class="btn btn-secondary" @click="resetDraft">Reset</button>
              </div>
            </form>
          </div>
        </div>
      </section>

      <section class="list-section">
        <div class="container">
          <div class="toolbar">
            <input
              v-model="search"
              class="input search"
              type="text"
              placeholder="Search listings..."
            />
            <select v-model="filterStatus" class="input select">
              <option value="all">All</option>
              <option value="active">Active</option>
              <option value="sold">Sold</option>
            </select>
            <select v-model="sortBy" class="input select">
              <option value="recent">Recently added</option>
              <option value="price_asc">Price: Low to High</option>
              <option value="price_desc">Price: High to Low</option>
            </select>
          </div>

          <div class="table">
            <div class="thead">
              <div>Property</div>
              <div>Location</div>
              <div>Tag</div>
              <div>Price</div>
              <div>Status</div>
              <div>Actions</div>
            </div>
            <div class="row" v-for="item in filtered" :key="item.id">
              <div class="prop">
                <img :src="item.image" :alt="item.title" />
                <div>
                  <div class="title">{{ item.title }}</div>
                  <div class="muted">#{{ item.id }}</div>
                </div>
              </div>
              <div>{{ item.location }}</div>
              <div>
                <span class="badge">{{ item.tag }}</span>
              </div>
              <div class="price">${{ item.price }}</div>
              <div>
                <span :class="['status', item.status]">{{ item.status }}</span>
              </div>
              <div class="actions">
                <button
                  class="btn btn-secondary"
                  @click="markSold(item)"
                  :disabled="item.status === 'sold'"
                >
                  Mark Sold
                </button>
                <button class="btn danger" @click="remove(item.id)">Remove</button>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

// Seed with same demo items as Home/Agents
let idSeq = 4
const listings = ref([
  {
    id: 1,
    title: 'The Grand Estate',
    location: 'Downtown District',
    price: 521,
    tag: 'Featured',
    image: 'https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=800&h=600&fit=crop',
    status: 'active',
  },
  {
    id: 2,
    title: 'Hostel Estate',
    location: 'University Area',
    price: 412,
    tag: 'New',
    image: 'https://images.unsplash.com/photo-1512917774080-9991f1c4c750?w=800&h=600&fit=crop',
    status: 'active',
  },
  {
    id: 3,
    title: 'The Great Hotel',
    location: 'Business District',
    price: 261,
    tag: 'Popular',
    image: 'https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=800&h=600&fit=crop',
    status: 'active',
  },
  {
    id: 4,
    title: 'Voxy Estate',
    location: 'Luxury Quarter',
    price: 652,
    tag: 'Premium',
    image: 'https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=800&h=600&fit=crop',
    status: 'active',
  },
])

const draft = ref({ title: '', price: null, location: '', tag: 'Featured', image: '' })
const search = ref('')
const filterStatus = ref('all')
const sortBy = ref('recent')

const createListing = () => {
  if (!draft.value.title || !draft.value.price || !draft.value.location || !draft.value.image)
    return
  idSeq += 1
  listings.value.unshift({ id: idSeq, status: 'active', ...draft.value })
  resetDraft()
}

const resetDraft = () => {
  draft.value = { title: '', price: null, location: '', tag: 'Featured', image: '' }
}
const markSold = (item) => {
  item.status = 'sold'
}
const remove = (id) => {
  listings.value = listings.value.filter((l) => l.id !== id)
}

const filtered = computed(() => {
  const t = search.value.trim().toLowerCase()
  let list = listings.value.filter(
    (l) =>
      (filterStatus.value === 'all' ? true : l.status === filterStatus.value) &&
      (l.title.toLowerCase().includes(t) ||
        l.location.toLowerCase().includes(t) ||
        String(l.price).includes(t)),
  )
  if (sortBy.value === 'price_asc') list = list.slice().sort((a, b) => a.price - b.price)
  if (sortBy.value === 'price_desc') list = list.slice().sort((a, b) => b.price - a.price)
  return list
})
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.sales-page {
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
  border-bottom: 1px solid #e1e5e9;
  backdrop-filter: blur(10px);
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
.mobile-menu {
  position: fixed;
  top: 0;
  right: -100%;
  width: 300px;
  height: 100vh;
  background: #fff;
  box-shadow: -5px 0 15px rgba(0, 0, 0, 0.1);
  transition: right 0.3s;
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

/* Hero */
.hero {
  padding: 110px 0 40px;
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

/* Form */
.form-section {
  padding: 50px 0;
  background: #fff;
}
.form-card {
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  padding: 1.25rem;
}
.listing-form .row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}
.group {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}
.input {
  padding: 0.85rem 1rem;
  border: 2px solid #e1e5e9;
  border-radius: 10px;
  font-size: 0.95rem;
}
.actions {
  margin-top: 1rem;
  display: flex;
  gap: 0.75rem;
}
.btn {
  padding: 0.7rem 1.1rem;
  border: none;
  border-radius: 10px;
  font-weight: 700;
  cursor: pointer;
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
.btn.danger {
  background: #fee2e2;
  color: #b91c1c;
}

/* List */
.list-section {
  padding: 40px 0 80px;
  background: #f8fafc;
}
.toolbar {
  display: flex;
  gap: 0.75rem;
  margin-bottom: 1rem;
  flex-wrap: wrap;
}
.search {
  flex: 1;
  min-width: 220px;
}
.select {
  min-width: 200px;
}
.table {
  width: 100%;
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.06);
  overflow: hidden;
}
.thead,
.row {
  display: grid;
  grid-template-columns: 2fr 1.5fr 1fr 1fr 1fr 1.5fr;
  gap: 0.75rem;
  align-items: center;
}
.thead {
  background: #f3f4f6;
  font-weight: 700;
  padding: 0.9rem 1rem;
}
.row {
  padding: 0.9rem 1rem;
  border-top: 1px solid #eef2f7;
}
.prop {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}
.prop img {
  width: 56px;
  height: 56px;
  border-radius: 10px;
  object-fit: cover;
}
.title {
  font-weight: 700;
}
.muted {
  color: #6b7280;
  font-size: 0.85rem;
}
.badge {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: #fff;
  padding: 0.2rem 0.5rem;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 700;
}
.price {
  font-weight: 800;
  color: #667eea;
}
.status {
  padding: 0.25rem 0.6rem;
  border-radius: 999px;
  font-weight: 700;
  font-size: 0.8rem;
}
.status.active {
  background: #dcfce7;
  color: #166534;
}
.status.sold {
  background: #fee2e2;
  color: #991b1b;
}
.actions {
  display: flex;
  gap: 0.5rem;
}

@media (max-width: 900px) {
  .desktop-nav {
    display: none;
  }
  .navbar-toggler {
    display: flex;
  }
  .listing-form .row {
    grid-template-columns: 1fr;
  }
  .thead,
  .row {
    grid-template-columns: 1.5fr 1.2fr 0.8fr 1fr 0.8fr 1.3fr;
  }
}
@media (max-width: 600px) {
  .thead {
    display: none;
  }
  .row {
    grid-template-columns: 1fr;
    gap: 0.5rem;
  }
  .row > * {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
  .prop {
    justify-content: flex-start;
  }
}
</style>
