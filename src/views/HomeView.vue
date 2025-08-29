<template>
    <div class="home-page">
      <!-- Header -->
      <header class="header">
        <div class="container">
          <div class="header-content">
            <div class="logo">
              <h2>BuildEstate</h2>
            </div>
  
            <!-- Desktop Navigation -->
            <nav class="nav-menu desktop-nav" :class="{ 'mobile-open': isMobileMenuOpen }">
              <router-link to="/" class="nav-link" @click="closeMobileMenu">Home</router-link>
              <router-link to="/about" class="nav-link" @click="closeMobileMenu"
                >About Us</router-link
              >
              <router-link to="/agents" class="nav-link" @click="closeMobileMenu">Agents</router-link>
              <router-link to="/sales" class="nav-link" @click="closeMobileMenu">Sales</router-link>
              
              <router-link to="/contact"><button class="btn btn-primary desktop-only">Contact Us</button></router-link>
            </nav>
  
            <div class="header-actions">
              <!-- <div class="language-selector">
                <span>USD</span>
                <i class="fas fa-chevron-down"></i>
              </div> -->
              
  
              <!-- Mobile Hamburger -->
              <button
                class="hamburger"
                @click="toggleMobileMenu"
                :class="{ active: isMobileMenuOpen }"
              >
                <span></span>
                <span></span>
                <span></span>
              </button>
            </div>
          </div>
  
          <!-- Mobile Menu -->
          <div class="mobile-menu" :class="{ active: isMobileMenuOpen }">
            <router-link to="/" class="mobile-nav-link" @click="closeMobileMenu">Home</router-link>
            <router-link to="/how-it-works" class="mobile-nav-link" @click="closeMobileMenu"
              >How it Works</router-link
            >
            <router-link to="/agents" class="mobile-nav-link" @click="closeMobileMenu"
              >Agents</router-link
            >
            <router-link to="/sales" class="mobile-nav-link" @click="closeMobileMenu"
              >Sales</router-link
            >
            <button class="btn btn-primary mobile-contact-btn" @click="closeMobileMenu">
              Contact Us
            </button>
          </div>
        </div>
      </header>
  
      <!-- Hero Section -->
      <section id="home" class="hero">
        <div class="container">
          <div class="hero-content">
            <h1 class="hero-title">
              Let's find a home that's
              <span class="highlight">perfect for you</span>
            </h1>
            <p class="hero-subtitle">
              Search confidently with your trusted source of homes for sale or rent.
            </p>
            <div class="search-container">
              <div class="search-box">
                <i class="fas fa-search search-icon"></i>
                <input
                  type="text"
                  placeholder="Address, neighborhood, city, or zip code"
                  class="search-input"
                />
                <button class="search-btn">Search</button>
              </div>
            </div>
          </div>
          <div class="hero-visual">
            <div class="floating-card card-1">
              <div class="card-icon"><i class="fas fa-home"></i></div>
              <div class="card-text">Find Your Dream Home</div>
            </div>
            <div class="floating-card card-2">
              <div class="card-icon"><i class="fas fa-key"></i></div>
              <div class="card-text">Trusted Agents</div>
            </div>
            <div class="floating-card card-3">
              <div class="card-icon"><i class="fas fa-star"></i></div>
              <div class="card-text">Quality Guaranteed</div>
            </div>
          </div>
        </div>
      </section>
  
      <!-- Partner Logos -->
      <section class="partners">
        <div class="container">
          <div class="partners-content">
            <p class="partners-subtitle">Trusted by 20,000+ companies</p>
            <div class="partner-logos">
              <div class="partner-logo">
                <img
                  src="https://upload.wikimedia.org/wikipedia/commons/2/2f/Google_2015_logo.svg"
                  alt="Google"
                />
              </div>
              <div class="partner-logo">
                <img
                  src="https://upload.wikimedia.org/wikipedia/commons/b/be/Booking.com_logo.svg"
                  alt="Booking.com"
                />
              </div>
              <div class="partner-logo">
                <img
                  src="https://upload.wikimedia.org/wikipedia/commons/3/3a/Basecamp_logo.svg"
                  alt="Basecamp"
                />
              </div>
              <div class="partner-logo">
                <img
                  src="https://upload.wikimedia.org/wikipedia/commons/4/44/Microsoft_logo.svg"
                  alt="Microsoft"
                />
              </div>
              <div class="partner-logo">
                <img
                  src="https://upload.wikimedia.org/wikipedia/commons/a/a9/Amazon_logo.svg"
                  alt="Amazon"
                />
              </div>
            </div>
          </div>
        </div>
      </section>
  
      <!-- Services Section -->
      <section id="how-it-works" class="services">
        <div class="container">
          <div class="section-header">
            <h2 class="section-title">What We Do</h2>
            <p class="section-subtitle">Full-Service Agents, Modern Technology</p>
          </div>
          <div class="services-grid">
            <div class="service-card">
              <div class="service-icon"><i class="fas fa-comments"></i></div>
              <h3>Communication</h3>
              <p>Single point of contact, in sync with you, we speak your language.</p>
            </div>
            <div class="service-card">
              <div class="service-icon"><i class="fas fa-check-circle"></i></div>
              <h3>Reliability</h3>
              <p>We keep our promises, provide dependable timelines, and bring predictability.</p>
            </div>
            <div class="service-card">
              <div class="service-icon"><i class="fas fa-trophy"></i></div>
              <h3>Quality First</h3>
              <p>
                Quality first. All projects are backed by our standards, support & 100% satisfaction
                guarantee.
              </p>
            </div>
            <div class="service-card">
              <div class="service-icon"><i class="fas fa-users"></i></div>
              <h3>Families</h3>
              <p>
                Rent a beautiful house for your family. Choose from individual rooms or entire
                apartments.
              </p>
            </div>
          </div>
          <div class="services-cta">
            <button class="btn btn-secondary">See More</button>
          </div>
        </div>
      </section>
  
      <!-- Property Highlights -->
      <section class="property-highlights">
        <div class="container">
          <div class="section-header">
            <h2 class="section-title">Move to What Moves You</h2>
            <p class="section-subtitle">Keep calm & travel on.</p>
          </div>
          <div class="highlights-grid">
            <div class="highlight-card">
              <div class="highlight-image">
                <img
                  src="https://images.unsplash.com/photo-1512917774080-9991f1c4c750?w=400&h=300&fit=crop"
                  alt="Cold weather property"
                />
                <div class="highlight-overlay">
                  <i class="fas fa-snowflake"></i>
                </div>
              </div>
              <div class="highlight-content">
                <h3>Enjoy the great cold</h3>
                <p class="property-count">6,872 properties</p>
              </div>
            </div>
            <div class="highlight-card">
              <div class="highlight-image">
                <img
                  src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=400&h=300&fit=crop"
                  alt="Sunrise property"
                />
                <div class="highlight-overlay">
                  <i class="fas fa-sun"></i>
                </div>
              </div>
              <div class="highlight-content">
                <h3>Pick up the earliest sunrise</h3>
                <p class="property-count">6,872 properties</p>
              </div>
            </div>
            <div class="highlight-card">
              <div class="highlight-image">
                <img
                  src="https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=400&h=300&fit=crop"
                  alt="Unique stay"
                />
                <div class="highlight-overlay">
                  <i class="fas fa-gem"></i>
                </div>
              </div>
              <div class="highlight-content">
                <h3>Unique stay</h3>
                <p class="property-count">6,872 properties</p>
              </div>
            </div>
          </div>
        </div>
      </section>
  
      <!-- Featured Properties -->
      <section id="sales" class="featured-properties">
        <div class="container">
          <div class="section-header">
            <h2 class="section-title">Live Who You Are</h2>
            <p class="section-subtitle">Own the home meant for you.</p>
            <div class="sorting-option">
              <span>Recently added</span>
              <i class="fas fa-chevron-down"></i>
            </div>
          </div>
          <div class="properties-grid">
            <div class="property-card">
              <div class="property-image">
                <img
                  src="https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=400&h=300&fit=crop"
                  alt="The Grand Estate"
                />
                <div class="property-badge">Featured</div>
                <div class="property-action">
                  <i class="fas fa-heart"></i>
                </div>
              </div>
              <div class="property-content">
                <h3>The Grand Estate</h3>
                <p class="property-location">
                  <i class="fas fa-map-marker-alt"></i> Downtown District
                </p>
                <p class="property-price">$521</p>
              </div>
            </div>
            <div class="property-card">
              <div class="property-image">
                <img
                  src="https://images.unsplash.com/photo-1512917774080-9991f1c4c750?w=400&h=300&fit=crop"
                  alt="Hostel Estate"
                />
                <div class="property-badge">New</div>
                <div class="property-action">
                  <i class="fas fa-heart"></i>
                </div>
              </div>
              <div class="property-content">
                <h3>Hostel Estate</h3>
                <p class="property-location"><i class="fas fa-map-marker-alt"></i> University Area</p>
                <p class="property-price">$412</p>
              </div>
            </div>
            <div class="property-card">
              <div class="property-image">
                <img
                  src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=400&h=300&fit=crop"
                  alt="The Great Hotel"
                />
                <div class="property-badge">Popular</div>
                <div class="property-action">
                  <i class="fas fa-heart"></i>
                </div>
              </div>
              <div class="property-content">
                <h3>The Great Hotel</h3>
                <p class="property-location">
                  <i class="fas fa-map-marker-alt"></i> Business District
                </p>
                <p class="property-price">$261</p>
              </div>
            </div>
            <div class="property-card">
              <div class="property-image">
                <img
                  src="https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=400&h=300&fit=crop"
                  alt="Voxy Estate"
                />
                <div class="property-badge">Premium</div>
                <div class="property-action">
                  <i class="fas fa-heart"></i>
                </div>
              </div>
              <div class="property-content">
                <h3>Voxy Estate</h3>
                <p class="property-location"><i class="fas fa-map-marker-alt"></i> Luxury Quarter</p>
                <p class="property-price">$652</p>
              </div>
            </div>
          </div>
          <div class="properties-cta">
            <button class="btn btn-secondary">See More</button>
          </div>
        </div>
      </section>
  
      <!-- Footer -->
      <footer class="footer">
        <div class="container">
          <div class="footer-content">
            <div class="footer-brand">
              <h3>BuildEstate</h3>
              <p>The shortest distance between paradise and the place you call home.</p>
            </div>
            <div class="footer-links">
              <div class="footer-section">
                <h4>Services</h4>
                <ul>
                  <li><router-link to="/email-marketing">Email Marketing</router-link></li>
                  <li><router-link to="/campaigns">Campaigns</router-link></li>
                </ul>
              </div>
              <div class="footer-section">
                <h4>About</h4>
                <ul>
                  <li><router-link to="/our-story">Our Story</router-link></li>
                  <li><router-link to="/benefits">Benefits</router-link></li>
                </ul>
              </div>
              <div class="footer-section">
                <h4>Social</h4>
                <div class="social-links">
                  <a href="#" class="social-link"><i class="fab fa-facebook"></i></a>
                  <a href="#" class="social-link"><i class="fab fa-twitter"></i></a>
                  <a href="#" class="social-link"><i class="fab fa-instagram"></i></a>
                </div>
              </div>
            </div>
          </div>
          <div class="footer-bottom">
            <p>&copy; 2024 BuildEstate. All rights reserved.</p>
          </div>
        </div>
      </footer>
    </div>
  </template>
  
  <script setup>
  import { ref, onMounted, onUnmounted } from 'vue'
  
  const isMobileMenuOpen = ref(false)
  
  const toggleMobileMenu = () => {
    isMobileMenuOpen.value = !isMobileMenuOpen.value
  }
  
  const closeMobileMenu = () => {
    isMobileMenuOpen.value = false
  }
  
  const handleResize = () => {
    if (window.innerWidth > 768) {
      isMobileMenuOpen.value = false
    }
  }
  
  onMounted(() => {
    // Add smooth scrolling for navigation links
    const navLinks = document.querySelectorAll('.nav-link')
    navLinks.forEach((link) => {
      link.addEventListener('click', (e) => {
        const href = link.getAttribute('href')
        if (href && href.startsWith('#')) {
          e.preventDefault()
          const targetId = href.substring(1)
          const targetElement = document.getElementById(targetId)
          if (targetElement) {
            targetElement.scrollIntoView({ behavior: 'smooth' })
          }
        }
      })
    })
  
    // Add scroll animations
    const observerOptions = {
      threshold: 0.1,
      rootMargin: '0px 0px -50px 0px',
    }
  
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('animate-in')
        }
      })
    }, observerOptions)
  
    // Observe all sections for animation
    const sections = document.querySelectorAll('section')
    sections.forEach((section) => {
      observer.observe(section)
    })
  
    // Add resize listener
    window.addEventListener('resize', handleResize)
  })
  
  onUnmounted(() => {
    window.removeEventListener('resize', handleResize)
  })
  </script>
  
  <style scoped>
  /* ... existing code ... */
  
  /* Header Updates */
  .header-content {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 1rem 0;
    position: relative;
  }
  
  .desktop-nav {
    display: flex;
    gap: 2rem;
  }
  
  .nav-link {
    text-decoration: none;
    color: #333;
    font-weight: 500;
    transition: color 0.3s ease;
    position: relative;
  }
  
  .nav-link:hover,
  .nav-link.router-link-active {
    color: #667eea;
  }
  
  .nav-link::after {
    content: '';
    position: absolute;
    bottom: -5px;
    left: 0;
    width: 0;
    height: 2px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    transition: width 0.3s ease;
  }
  
  .nav-link:hover::after,
  .nav-link.router-link-active::after {
    width: 100%;
  }
  
  /* Hamburger Menu */
  .hamburger {
    display: none;
    flex-direction: column;
    justify-content: space-around;
    width: 30px;
    height: 30px;
    background: transparent;
    border: none;
    cursor: pointer;
    padding: 0;
    z-index: 1001;
  }
  
  .hamburger span {
    width: 100%;
    height: 3px;
    background: #333;
    border-radius: 10px;
    transition: all 0.3s ease;
    transform-origin: 1px;
  }
  
  .hamburger.active span:first-child {
    transform: rotate(45deg);
  }
  
  .hamburger.active span:nth-child(2) {
    opacity: 0;
  }
  
  .hamburger.active span:nth-child(3) {
    transform: rotate(-45deg);
  }
  
  /* Mobile Menu */
  .mobile-menu {
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: rgba(255, 255, 255, 0.98);
    backdrop-filter: blur(10px);
    border-top: 1px solid rgba(0, 0, 0, 0.1);
    padding: 2rem 0;
    transform: translateY(-100%);
    opacity: 0;
    visibility: hidden;
    transition: all 0.3s ease;
    z-index: 1000;
  }
  
  .mobile-menu.active {
    transform: translateY(0);
    opacity: 1;
    visibility: visible;
  }
  
  .mobile-nav-link {
    display: block;
    padding: 1rem 2rem;
    color: #333;
    text-decoration: none;
    font-weight: 500;
    border-bottom: 1px solid rgba(0, 0, 0, 0.05);
    transition: all 0.3s ease;
  }
  
  .mobile-nav-link:hover,
  .mobile-nav-link.router-link-active {
    color: #667eea;
    background: rgba(102, 126, 234, 0.05);
  }
  
  .mobile-contact-btn {
    margin: 1rem 2rem 0;
    width: calc(100% - 4rem);
  }
  
  /* Partner Logos Update */
  .partner-logos {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 3rem;
    flex-wrap: wrap;
  }
  
  .partner-logo {
    height: 60px;
    padding: 1rem;
    border: 1px solid #e1e5e9;
    border-radius: 8px;
    transition: all 0.3s ease;
    filter: grayscale(100%);
    opacity: 0.6;
  }
  
  .partner-logo:hover {
    filter: grayscale(0%);
    opacity: 1;
    border-color: #667eea;
    transform: translateY(-2px);
  }
  
  .partner-logo img {
    height: 100%;
    width: auto;
    max-width: 120px;
    object-fit: contain;
  }
  
  /* Service Icons Update */
  .service-icon {
    font-size: 3rem;
    margin-bottom: 1rem;
    color: #667eea;
  }
  
  /* Property Highlights Update */
  .highlight-image {
    position: relative;
    height: 250px;
    overflow: hidden;
  }
  
  .highlight-overlay {
    position: absolute;
    top: 1rem;
    left: 1rem;
    background: rgba(255, 255, 255, 0.9);
    width: 50px;
    height: 50px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    color: #667eea;
  }
  
  /* Property Cards Update */
  .property-action {
    position: absolute;
    top: 1rem;
    left: 1rem;
    background: rgba(255, 255, 255, 0.9);
    width: 40px;
    height: 40px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: all 0.3s ease;
  }
  
  .property-action:hover {
    background: #667eea;
    color: white;
  }
  
  .property-location {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    color: #666;
    margin-bottom: 0.5rem;
  }
  
  .property-location i {
    color: #667eea;
  }
  
  /* Footer Links Update */
  .footer-section ul li a {
    color: #a0aec0;
    text-decoration: none;
    transition: color 0.3s ease;
  }
  
  .footer-section ul li a:hover {
    color: #667eea;
  }
  
  /* Responsive Design */
  @media (max-width: 768px) {
    .desktop-nav {
      display: none;
    }
  
    .hamburger {
      display: flex;
    }
  
    .desktop-only {
      display: none;
    }
  
    .header-actions {
      gap: 1rem;
    }
  
    .language-selector {
      display: none;
    }
  
    .partner-logos {
      gap: 1.5rem;
    }
  
    .partner-logo {
      height: 50px;
      padding: 0.5rem;
    }
  
    .partner-logo img {
      max-width: 80px;
    }
  
    .hero-title {
      font-size: 2.5rem;
    }
  
    .search-box {
      flex-direction: column;
      border-radius: 20px;
    }
  
    .search-input {
      border-radius: 15px;
      margin: 0.5rem 0;
    }
  
    .search-btn {
      border-radius: 15px;
      width: 100%;
    }
  
    .floating-card {
      position: relative;
      margin: 1rem 0;
    }
  
    .services-grid {
      grid-template-columns: 1fr;
    }
  
    .highlights-grid {
      grid-template-columns: 1fr;
    }
  
    .properties-grid {
      grid-template-columns: 1fr;
    }
  
    .footer-content {
      grid-template-columns: 1fr;
      gap: 2rem;
    }
  
    .footer-links {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }
  
    .sorting-option {
      position: static;
      justify-content: center;
      margin-top: 1rem;
    }
  }
  
  @media (max-width: 480px) {
    .container {
      padding: 0 15px;
    }
  
    .hero {
      padding: 100px 0 60px;
    }
  
    .hero-title {
      font-size: 2rem;
    }
  
    .section-title {
      font-size: 2rem;
    }
  
    .partner-logos {
      gap: 1rem;
    }
  
    .partner-logo {
      height: 40px;
    }
  
    .partner-logo img {
      max-width: 60px;
    }
  }
  
  /* Reset and Base Styles */
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }
  
  .home-page {
    font-family:
      'Inter',
      -apple-system,
      BlinkMacSystemFont,
      'Segoe UI',
      Roboto,
      sans-serif;
    line-height: 1.6;
    color: #333;
  }
  
  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
  }
  
  /* Header Styles */
  .header {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid rgba(0, 0, 0, 0.1);
    z-index: 1000;
    transition: all 0.3s ease;
  }
  
  .logo h2 {
    font-size: 1.8rem;
    font-weight: 700;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  
  /* Button Styles */
  .btn {
    padding: 0.75rem 1.5rem;
    border: none;
    border-radius: 8px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    text-decoration: none;
    display: inline-block;
    text-align: center;
  }
  
  .btn-primary {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
  }
  
  .btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 25px rgba(102, 126, 234, 0.3);
  }
  
  .btn-secondary {
    background: transparent;
    color: #667eea;
    border: 2px solid #667eea;
  }
  
  .btn-secondary:hover {
    background: #667eea;
    color: white;
    transform: translateY(-2px);
  }
  
  /* Hero Section */
  .hero {
    padding: 120px 0 80px;
    background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
    position: relative;
    overflow: hidden;
  }
  
  .hero-content {
    text-align: center;
    max-width: 800px;
    margin: 0 auto;
    position: relative;
    z-index: 2;
  }
  
  .hero-title {
    font-size: 3.5rem;
    font-weight: 800;
    margin-bottom: 1.5rem;
    line-height: 1.2;
  }
  
  .highlight {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  
  .hero-subtitle {
    font-size: 1.25rem;
    color: #666;
    margin-bottom: 2.5rem;
    max-width: 600px;
    margin-left: auto;
    margin-right: auto;
  }
  
  .search-container {
    margin-bottom: 3rem;
  }
  
  .search-box {
    display: flex;
    align-items: center;
    background: white;
    border-radius: 50px;
    padding: 0.5rem;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
    max-width: 600px;
    margin: 0 auto;
  }
  
  .search-icon {
    color: #667eea;
    margin-left: 1rem;
    font-size: 1.2rem;
  }
  
  .search-input {
    flex: 1;
    border: none;
    padding: 1rem;
    font-size: 1rem;
    outline: none;
  }
  
  .search-btn {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    padding: 1rem 2rem;
    border-radius: 50px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
  }
  
  .search-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 25px rgba(102, 126, 234, 0.3);
  }
  
  /* Floating Cards */
  .hero-visual {
    position: relative;
    height: 300px;
    margin-top: 2rem;
  }
  
  .floating-card {
    position: absolute;
    background: white;
    padding: 1rem;
    border-radius: 15px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
    animation: float 6s ease-in-out infinite;
    text-align: center;
  }
  
  .card-1 {
    top: 20px;
    left: 10%;
    animation-delay: 0s;
  }
  
  .card-2 {
    top: 100px;
    right: 15%;
    animation-delay: 2s;
  }
  
  .card-3 {
    bottom: 50px;
    left: 20%;
    animation-delay: 4s;
  }
  
  .card-icon {
    font-size: 2rem;
    margin-bottom: 0.5rem;
    color: #667eea;
  }
  
  .card-text {
    font-weight: 600;
    color: #333;
  }
  
  @keyframes float {
    0%,
    100% {
      transform: translateY(0px);
    }
    50% {
      transform: translateY(-20px);
    }
  }
  
  /* Partners Section */
  .partners {
    padding: 60px 0;
    background: white;
  }
  
  .partners-content {
    text-align: center;
  }
  
  .partners-subtitle {
    color: #666;
    margin-bottom: 2rem;
    font-size: 1.1rem;
  }
  
  /* Services Section */
  .services {
    padding: 80px 0;
    background: #f8fafc;
  }
  
  .section-header {
    text-align: center;
    margin-bottom: 4rem;
  }
  
  .section-title {
    font-size: 2.5rem;
    font-weight: 700;
    margin-bottom: 1rem;
    color: #333;
  }
  
  .section-subtitle {
    font-size: 1.2rem;
    color: #666;
    max-width: 600px;
    margin: 0 auto;
  }
  
  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
    margin-bottom: 3rem;
  }
  
  .service-card {
    background: white;
    padding: 2rem;
    border-radius: 20px;
    text-align: center;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
    transition: all 0.3s ease;
    border: 1px solid rgba(0, 0, 0, 0.05);
  }
  
  .service-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
  }
  
  .service-card h3 {
    font-size: 1.3rem;
    font-weight: 600;
    margin-bottom: 1rem;
    color: #333;
  }
  
  .service-card p {
    color: #666;
    line-height: 1.6;
  }
  
  .services-cta {
    text-align: center;
  }
  
  /* Property Highlights */
  .property-highlights {
    padding: 80px 0;
    background: white;
  }
  
  .highlights-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: 2rem;
  }
  
  .highlight-card {
    background: white;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
    transition: all 0.3s ease;
  }
  
  .highlight-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 25px 50px rgba(0, 0, 0, 0.15);
  }
  
  .highlight-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.3s ease;
  }
  
  .highlight-card:hover .highlight-image img {
    transform: scale(1.1);
  }
  
  .highlight-content {
    padding: 1.5rem;
  }
  
  .highlight-content h3 {
    font-size: 1.3rem;
    font-weight: 600;
    margin-bottom: 0.5rem;
    color: #333;
  }
  
  .property-count {
    color: #667eea;
    font-weight: 600;
  }
  
  /* Featured Properties */
  .featured-properties {
    padding: 80px 0;
    background: #f8fafc;
  }
  
  .section-header {
    position: relative;
  }
  
  .sorting-option {
    position: absolute;
    top: 0;
    right: 0;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    color: #667eea;
    font-weight: 600;
    cursor: pointer;
    padding: 0.5rem 1rem;
    border: 1px solid #e1e5e9;
    border-radius: 8px;
    transition: all 0.3s ease;
  }
  
  .sorting-option:hover {
    border-color: #667eea;
    background: #f8fafc;
  }
  
  .properties-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
    margin-bottom: 3rem;
  }
  
  .property-card {
    background: white;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
    transition: all 0.3s ease;
  }
  
  .property-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 25px 50px rgba(0, 0, 0, 0.15);
  }
  
  .property-image {
    position: relative;
    height: 250px;
    overflow: hidden;
  }
  
  .property-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.3s ease;
  }
  
  .property-card:hover .property-image img {
    transform: scale(1.1);
  }
  
  .property-badge {
    position: absolute;
    top: 1rem;
    right: 1rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 0.5rem 1rem;
    border-radius: 20px;
    font-size: 0.8rem;
    font-weight: 600;
  }
  
  .property-content {
    padding: 1.5rem;
  }
  
  .property-content h3 {
    font-size: 1.3rem;
    font-weight: 600;
    margin-bottom: 0.5rem;
    color: #333;
  }
  
  .property-price {
    font-size: 1.5rem;
    font-weight: 700;
    color: #667eea;
  }
  
  .properties-cta {
    text-align: center;
  }
  
  /* Footer */
  .footer {
    background: #1a202c;
    color: white;
    padding: 60px 0 20px;
  }
  
  .footer-content {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: 3rem;
    margin-bottom: 2rem;
  }
  
  .footer-brand h3 {
    font-size: 1.8rem;
    font-weight: 700;
    margin-bottom: 1rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  
  .footer-brand p {
    color: #a0aec0;
    line-height: 1.6;
  }
  
  .footer-links {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
  }
  
  .footer-section h4 {
    font-size: 1.1rem;
    font-weight: 600;
    margin-bottom: 1rem;
    color: white;
  }
  
  .footer-section ul {
    list-style: none;
  }
  
  .footer-section ul li {
    margin-bottom: 0.5rem;
  }
  
  .social-links {
    display: flex;
    gap: 1rem;
  }
  
  .social-link {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 50%;
    color: white;
    text-decoration: none;
    transition: all 0.3s ease;
  }
  
  .social-link:hover {
    background: #667eea;
    transform: translateY(-2px);
  }
  
  .footer-bottom {
    border-top: 1px solid #2d3748;
    padding-top: 2rem;
    text-align: center;
    color: #a0aec0;
  }
  
  /* Animations */
  .animate-in {
    animation: fadeInUp 0.8s ease forwards;
  }
  
  @keyframes fadeInUp {
    from {
      opacity: 0;
      transform: translateY(30px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
  
  .language-selector {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.5rem 1rem;
    border: 1px solid #e1e5e9;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.3s ease;
  }
  
  .language-selector:hover {
    border-color: #667eea;
  }

  /* Add these CSS rules to prevent mobile overflow */

/* Prevent horizontal overflow */
.home-page {
  overflow-x: hidden;
  width: 100%;
}

/* Ensure container doesn't exceed viewport */
.container {
  max-width: 100vw;
  overflow-x: hidden;
}

/* Mobile-specific overflow prevention */
@media (max-width: 768px) {
  .home-page {
    overflow-x: hidden;
    width: 100vw;
  }
  
  .container {
    padding: 0 15px;
    max-width: 100vw;
    overflow-x: hidden;
  }
  
  /* Prevent floating cards from overflowing */
  .floating-card {
    position: relative;
    margin: 1rem 0;
    max-width: 90vw;
    left: auto !important;
    right: auto !important;
  }
  
  /* Ensure search box doesn't overflow */
  .search-box {
    max-width: 90vw;
    margin: 0 auto;
  }
  
  /* Prevent partner logos from overflowing */
  .partner-logos {
    max-width: 100vw;
    overflow-x: hidden;
  }
  
  .partner-logo {
    max-width: 80px;
    flex-shrink: 0;
  }
  
  /* Ensure grids don't overflow */
  .services-grid,
  .highlights-grid,
  .properties-grid {
    max-width: 100vw;
    overflow-x: hidden;
  }
  
  /* Prevent mobile menu from causing overflow */
  .mobile-menu {
    width: 90vw;
    max-width: 320px;
    right: -90vw;
  }
  
  .mobile-menu.active {
    right: 0;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 0 10px;
  }
  
  .floating-card {
    max-width: 85vw;
  }
  
  .search-box {
    max-width: 85vw;
  }
  
  .mobile-menu {
    width: 85vw;
    right: -85vw;
  }
}

/* Ensure all sections respect viewport width */
section {
  max-width: 100vw;
  overflow-x: hidden;
}

/* Prevent any absolute positioned elements from overflowing */
.floating-card {
  max-width: 100%;
}

/* Ensure images don't cause overflow */
img {
  max-width: 100%;
  height: auto;
}

/* Prevent text from overflowing */
h1, h2, h3, h4, h5, h6, p, span {
  word-wrap: break-word;
  overflow-wrap: break-word;
}

/* Prevent horizontal overflow globally */
.home-page {
  overflow-x: hidden;
  width: 100%;
  max-width: 100vw;
}

/* Ensure container doesn't exceed viewport */
.container {
  max-width: 100vw;
  overflow-x: hidden;
  box-sizing: border-box;
}

/* Mobile-specific overflow prevention */
@media (max-width: 768px) {
  .home-page {
    overflow-x: hidden;
    width: 100vw;
    max-width: 100vw;
  }
  
  .container {
    padding: 0 15px;
    max-width: 100vw;
    overflow-x: hidden;
    box-sizing: border-box;
  }
  
  /* Prevent any child elements from causing overflow */
  .header-content,
  .hero-content,
  .partners-section,
  .services-section,
  .property-highlights,
  .featured-properties,
  .footer-content {
    max-width: 100%;
    overflow-x: hidden;
  }
  
  /* Ensure images don't overflow */
  img {
    max-width: 100%;
    height: auto;
  }
  
  /* Fix any grid layouts that might cause overflow */
  .partners-grid,
  .services-grid,
  .highlights-grid,
  .properties-grid {
    max-width: 100%;
    overflow-x: hidden;
  }
  
  /* Prevent text from overflowing */
  h1, h2, h3, h4, h5, h6, p, span {
    word-wrap: break-word;
    overflow-wrap: break-word;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 0 10px;
  }
  
  /* Additional mobile fixes */
  .home-page {
    min-width: 100vw;
    max-width: 100vw;
    overflow-x: hidden;
  }
}
  </style>
  