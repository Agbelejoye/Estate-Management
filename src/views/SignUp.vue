<template>
  <div class="auth-page">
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
            <router-link to="/sales" class="nav-link">Sales</router-link>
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
            <router-link to="/sales" class="mobile-nav-link" @click="closeMobileMenu"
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
          <h1 class="hero-title">Create your account</h1>
          <p class="hero-subtitle">Sign up to access Agents and Sales features</p>
        </div>
      </section>
      <section class="form-section">
        <div class="container">
          <div class="form-card">
            <h2>Sign Up</h2>
            <form @submit.prevent="signup">
              <div class="group">
                <label for="name">Full Name</label
                ><input id="name" v-model="name" type="text" class="input" required />
              </div>
              <div class="group">
                <label for="email">Email</label
                ><input id="email" v-model="email" type="email" class="input" required />
              </div>
              <div class="group">
                <label for="password">Password</label
                ><input
                  id="password"
                  v-model="password"
                  type="password"
                  class="input"
                  required
                  minlength="6"
                />
              </div>
              <button type="submit" class="btn btn-primary w100" :disabled="submitting">
                {{ submitting ? 'Creating...' : 'Create account' }}
              </button>
            </form>
            <p class="alt">
              Already have an account? <router-link to="/login">Login</router-link>.
            </p>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

const name = ref('')
const email = ref('')
const password = ref('')
const submitting = ref(false)

const signup = async () => {
  submitting.value = true
  await new Promise((r) => setTimeout(r, 700))
  // Fake register -> store token
  localStorage.setItem('authToken', 'demo-token')
  localStorage.setItem('authName', name.value)
  localStorage.setItem('authEmail', email.value)
  submitting.value = false
  try {
    const { default: Swal } = await import('https://cdn.skypack.dev/sweetalert2')
    await Swal.fire({
      icon: 'success',
      title: 'Registered!',
      text: 'Account created successfully.',
      timer: 1600,
      showConfirmButton: false,
    })
  } catch (e) {
    alert('Registration successful!')
  }
  window.location.href = '/agents'
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.auth-page {
  font-family:
    'Inter',
    -apple-system,
    BlinkMacSystemFont,
    'Segoe UI',
    Roboto,
    sans-serif;
  color: #333;
}
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}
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
.content {
  padding-top: 90px;
}
.hero {
  padding: 40px 0;
  background: linear-gradient(135deg, #f5f7fa, #c3cfe2);
  text-align: center;
}
.hero-title {
  font-size: 2rem;
  font-weight: 800;
}
.hero-subtitle {
  color: #666;
  margin-top: 0.5rem;
}
.form-section {
  padding: 40px 0;
}
.form-card {
  max-width: 420px;
  margin: 0 auto;
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  padding: 1.25rem;
}
.group {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  margin-bottom: 1rem;
}
.input {
  padding: 0.9rem 1rem;
  border: 2px solid #e1e5e9;
  border-radius: 10px;
  font-size: 0.95rem;
}
.btn {
  padding: 0.8rem 1.1rem;
  border: none;
  border-radius: 10px;
  font-weight: 700;
  cursor: pointer;
}
.btn-primary {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: #fff;
}
.w100 {
  width: 100%;
}
@media (max-width: 768px) {
  .desktop-nav {
    display: none;
  }
  .navbar-toggler {
    display: flex;
  }
}
</style>
