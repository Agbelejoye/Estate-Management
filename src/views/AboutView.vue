<template>
  <div class="about-page">
    <!-- Header -->
    <header class="header" :class="{ 'menu-open': isMobileMenuOpen }">
      <div class="container">
        <div class="header-content">
          <div class="logo">
            <router-link to="/">
              <h2>BuildEstate</h2>
            </router-link>
          </div>
          
          <nav class="nav-menu desktop-nav">
            <router-link to="/" class="nav-link">Home</router-link>
            <router-link to="/about" class="nav-link">About</router-link>
            <!-- <router-link to="/how-it-works" class="nav-link">How it Works</router-link> -->
            <router-link to="/agents" class="nav-link">Agents</router-link>
            <router-link to="/sales" class="nav-link">Sales</router-link>
          </nav>
          
          <div class="header-actions">
            <div class="language-selector desktop-only">
              <span>USD</span>
              <i class="fas fa-chevron-down"></i>
            </div>
            <router-link to="/contact"><button class="btn btn-primary desktop-only">Contact Us</button></router-link>
            
            <button 
              class="navbar-toggler" 
              @click="toggleMobileMenu" 
              :class="{ 'active': isMobileMenuOpen }"
            >
              <span class="hamburger-line"></span>
              <span class="hamburger-line"></span>
              <span class="hamburger-line"></span>
            </button>
          </div>
        </div>

        <div class="mobile-menu-overlay" :class="{ 'active': isMobileMenuOpen }" @click="closeMobileMenu"></div>
        
        <div class="mobile-menu" :class="{ 'active': isMobileMenuOpen }">
          <div class="mobile-menu-header">
            <h3>BuildEstate</h3>
            <button class="close-btn" @click="closeMobileMenu">
              <i class="fas fa-times"></i>
            </button>
          </div>
          <nav class="mobile-nav">
            <router-link to="/" class="mobile-nav-link" @click="closeMobileMenu">Home</router-link>
            <router-link to="/about" class="mobile-nav-link" @click="closeMobileMenu">About</router-link>
            <router-link to="/how-it-works" class="mobile-nav-link" @click="closeMobileMenu">How it Works</router-link>
            <router-link to="/agents" class="mobile-nav-link" @click="closeMobileMenu">Agents</router-link>
            <router-link to="/sales" class="mobile-nav-link" @click="closeMobileMenu">Sales</router-link>
          </nav>
          <div class="mobile-menu-footer">
            <button class="btn btn-primary" @click="closeMobileMenu">Contact Us</button>
          </div>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <section class="about-hero">
      <div class="container">
        <div class="hero-content">
          <h1 class="hero-title">About <span class="highlight">BuildEstate</span></h1>
          <p class="hero-subtitle">
            Building dreams, one home at a time. Discover our story, mission, and the passionate team behind your perfect property journey.
          </p>
        </div>
      </div>
    </section>

    <!-- Our Story Section -->
    <section class="our-story">
      <div class="container">
        <div class="story-content">
          <div class="story-text">
            <h2>Our Story</h2>
            <p class="story-lead">
              Founded in 2018, BuildEstate began with a simple yet powerful vision: to make finding the perfect home an experience of joy, not stress.
            </p>
            <p>
              What started as a small team of passionate real estate professionals has grown into a trusted platform serving thousands of families across the country. We've witnessed countless moments of joy when families find their dream homes, and we've been there to support them through every step of their journey.
            </p>
            <p>
              Today, BuildEstate stands as a testament to our commitment to excellence, innovation, and most importantly, our clients' happiness. We're not just selling properties; we're building communities and creating lasting relationships.
            </p>
            <div class="story-stats">
              <div class="stat-item">
                <div class="stat-number">6+</div>
                <div class="stat-label">Years of Excellence</div>
              </div>
              <div class="stat-item">
                <div class="stat-number">15,000+</div>
                <div class="stat-label">Happy Families</div>
              </div>
              <div class="stat-item">
                <div class="stat-number">850+</div>
                <div class="stat-label">Properties Sold</div>
              </div>
            </div>
          </div>
          <div class="story-image">
            <img src="https://images.unsplash.com/photo-1560518883-ce09059eeffa?w=600&h=500&fit=crop" alt="Our Story">
            <div class="image-overlay">
              <div class="play-button">
                <i class="fas fa-play"></i>
              </div>
              <span>Watch Our Story</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Mission & Vision -->
    <section class="mission-vision">
      <div class="container">
        <div class="section-header">
          <h2 class="section-title">Our Purpose</h2>
          <p class="section-subtitle">Driving our passion and guiding our direction</p>
        </div>
        <div class="mission-vision-grid">
          <div class="mission-card">
            <div class="card-icon">
              <i class="fas fa-bullseye"></i>
            </div>
            <h3>Our Mission</h3>
            <p>
              To provide exceptional real estate services that exceed expectations, making the home-buying and renting process seamless, transparent, and enjoyable for every client.
            </p>
          </div>
          <div class="vision-card">
            <div class="card-icon">
              <i class="fas fa-eye"></i>
            </div>
            <h3>Our Vision</h3>
            <p>
              To become the most trusted and innovative real estate platform, setting industry standards for customer service, technology integration, and community building.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Core Values -->
    <section class="core-values">
      <div class="container">
        <div class="section-header">
          <h2 class="section-title">Our Core Values</h2>
          <p class="section-subtitle">The principles that guide everything we do</p>
        </div>
        <div class="values-grid">
          <div class="value-card">
            <div class="value-icon">
              <i class="fas fa-handshake"></i>
            </div>
            <h4>Integrity</h4>
            <p>We conduct business with honesty, transparency, and ethical practices in all our dealings.</p>
          </div>
          <div class="value-card">
            <div class="value-icon">
              <i class="fas fa-users"></i>
            </div>
            <h4>Customer First</h4>
            <p>Our clients' needs and satisfaction are at the heart of every decision we make.</p>
          </div>
          <div class="value-card">
            <div class="value-icon">
              <i class="fas fa-lightbulb"></i>
            </div>
            <h4>Innovation</h4>
            <p>We continuously embrace new technologies and creative solutions to improve our services.</p>
          </div>
          <div class="value-card">
            <div class="value-icon">
              <i class="fas fa-star"></i>
            </div>
            <h4>Excellence</h4>
            <p>We strive for the highest quality in every aspect of our work and service delivery.</p>
          </div>
          <div class="value-card">
            <div class="value-icon">
              <i class="fas fa-heart"></i>
            </div>
            <h4>Community</h4>
            <p>We believe in building strong relationships and contributing positively to our communities.</p>
          </div>
          <div class="value-card">
            <div class="value-icon">
              <i class="fas fa-rocket"></i>
            </div>
            <h4>Growth</h4>
            <p>We encourage continuous learning and development for our team and our business.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Team Section -->
    <section class="our-team">
      <div class="container">
        <div class="section-header">
          <h2 class="section-title">Meet Our Leadership Team</h2>
          <p class="section-subtitle">The passionate professionals behind BuildEstate</p>
        </div>
        <div class="team-grid">
          <div class="team-member">
            <div class="member-photo">
              <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=300&h=300&fit=crop&crop=face" alt="John Smith">
              <div class="member-overlay">
                <div class="social-links">
                  <a href="#" class="social-link"><i class="fab fa-linkedin"></i></a>
                  <a href="#" class="social-link"><i class="fab fa-twitter"></i></a>
                </div>
              </div>
            </div>
            <div class="member-info">
              <h4>John Smith</h4>
              <p class="member-role">Founder & CEO</p>
              <p class="member-bio">15+ years in real estate with a passion for innovative solutions and exceptional customer service.</p>
            </div>
          </div>
          <div class="team-member">
            <div class="member-photo">
              <img src="https://images.unsplash.com/photo-1494790108755-2616b612b786?w=300&h=300&fit=crop&crop=face" alt="Sarah Johnson">
              <div class="member-overlay">
                <div class="social-links">
                  <a href="#" class="social-link"><i class="fab fa-linkedin"></i></a>
                  <a href="#" class="social-link"><i class="fab fa-twitter"></i></a>
                </div>
              </div>
            </div>
            <!-- <div class="member-info">
              <h4>Sarah Johnson</h4>
              <p class="member-role">Chief Operating Officer</p>
              <p class="member-bio">Expert in streamlining processes and ensuring customer satisfaction at every touchpoint.</p>
            </div>
          </div>
          <div class="team-member">
            <div class="member-photo">
              <img src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=300&h=300&fit=crop&crop=face" alt="Michael Chen">
              <div class="member-overlay">
                <div class="social-links">
                  <a href="#" class="social-link"><i class="fab fa-linkedin"></i></a>
                  <a href="#" class="social-link"><i class="fab fa-github"></i></a>
                </div>
              </div>
            </div> -->
            <div class="member-info">
              <h4>Michael Chen</h4>
              <p class="member-role">Chief Technology Officer</p>
              <p class="member-bio">Creating cutting-edge technology solutions for modern real estate experiences.</p>
            </div>
          </div>
          <div class="team-member">
            <div class="member-photo">
              <img src="https://images.unsplash.com/photo-1438761681033-6461ffad8d80?w=300&h=300&fit=crop&crop=face" alt="Emily Davis">
              <div class="member-overlay">
                <div class="social-links">
                  <a href="#" class="social-link"><i class="fab fa-linkedin"></i></a>
                  <a href="#" class="social-link"><i class="fab fa-instagram"></i></a>
                </div>
              </div>
            </div>
            <div class="member-info">
              <h4>Emily Davis</h4>
              <p class="member-role">Head of Customer Success</p>
              <p class="member-bio">Dedicated to finding the perfect home for every family with personalized attention.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Awards & Recognition -->
    <section class="awards-section">
      <div class="container">
        <div class="section-header">
          <h2 class="section-title">Awards & Recognition</h2>
          <p class="section-subtitle">Celebrating our achievements and industry recognition</p>
        </div>
        <div class="awards-grid">
          <div class="award-item">
            <div class="award-icon">
              <i class="fas fa-trophy"></i>
            </div>
            <h4>Best Real Estate Platform 2023</h4>
            <p>Real Estate Innovation Awards</p>
          </div>
          <div class="award-item">
            <div class="award-icon">
              <i class="fas fa-medal"></i>
            </div>
            <h4>Customer Service Excellence</h4>
            <p>National Property Association</p>
          </div>
          <div class="award-item">
            <div class="award-icon">
              <i class="fas fa-star"></i>
            </div>
            <h4>Top Rated Platform</h4>
            <p>Industry Review Board</p>
          </div>
          <div class="award-item">
            <div class="award-icon">
              <i class="fas fa-shield-alt"></i>
            </div>
            <h4>Trust & Safety Leader</h4>
            <p>Consumer Protection Agency</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Statistics Section -->
    <section class="stats-section">
      <div class="container">
        <div class="stats-grid">
          <div class="stat-item">
            <div class="stat-icon">
              <i class="fas fa-calendar-alt"></i>
            </div>
            <div class="stat-number">6+</div>
            <div class="stat-label">Years of Excellence</div>
          </div>
          <div class="stat-item">
            <div class="stat-icon">
              <i class="fas fa-home"></i>
            </div>
            <div class="stat-number">15,000+</div>
            <div class="stat-label">Happy Families</div>
          </div>
          <div class="stat-item">
            <div class="stat-icon">
              <i class="fas fa-handshake"></i>
            </div>
            <div class="stat-number">850+</div>
            <div class="stat-label">Properties Sold</div>
          </div>
          <div class="stat-item">
            <div class="stat-icon">
              <i class="fas fa-smile"></i>
            </div>
            <div class="stat-number">98%</div>
            <div class="stat-label">Client Satisfaction</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us -->
    <section class="why-choose-us">
      <div class="container">
        <div class="section-header">
          <h2 class="section-title">Why Choose BuildEstate?</h2>
          <p class="section-subtitle">What makes us different from the competition</p>
        </div>
        <div class="choose-us-grid">
          <div class="choose-item">
            <div class="choose-number">01</div>
            <h3>Expert Local Knowledge</h3>
            <p>Our agents have deep knowledge of local markets, neighborhoods, and property values to help you make informed decisions.</p>
          </div>
          <div class="choose-item">
            <div class="choose-number">02</div>
            <h3>Technology-Driven</h3>
            <p>We leverage the latest technology for virtual tours, online documentation, and seamless transaction management.</p>
          </div>
          <div class="choose-item">
            <div class="choose-number">03</div>
            <h3>Personalized Service</h3>
            <p>Every client receives customized attention with dedicated agents who understand your unique needs and preferences.</p>
          </div>
          <div class="choose-item">
            <div class="choose-number">04</div>
            <h3>Transparent Process</h3>
            <p>No hidden fees or surprises. We provide clear, upfront pricing and keep you informed throughout the entire process.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials -->
    <section class="testimonials">
      <div class="container">
        <div class="section-header">
          <h2 class="section-title">What Our Clients Say</h2>
          <p class="section-subtitle">Real experiences from real people</p>
        </div>
        <div class="testimonials-grid">
          <div class="testimonial-card">
            <div class="testimonial-content">
              <p>"BuildEstate made our home buying journey absolutely seamless. Their team was professional, knowledgeable, and always available to answer our questions."</p>
            </div>
            <div class="testimonial-author">
              <img src="https://images.unsplash.com/photo-1494790108755-2616b612b786?w=60&h=60&fit=crop&crop=face" alt="Jennifer Martinez">
              <div class="author-info">
                <h5>Jennifer Martinez</h5>
                <span>First-time Homebuyer</span>
              </div>
            </div>
          </div>
          <div class="testimonial-card">
            <div class="testimonial-content">
              <p>"The level of service we received was exceptional. They helped us find the perfect family home within our budget and timeline."</p>
            </div>
            <div class="testimonial-author">
              <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=60&h=60&fit=crop&crop=face" alt="David Thompson">
              <div class="author-info">
                <h5>David Thompson</h5>
                <span>Family Buyer</span>
              </div>
            </div>
          </div>
          <div class="testimonial-card">
            <div class="testimonial-content">
              <p>"As an investor, I appreciate their market insights and professional approach. They've helped me build a successful property portfolio."</p>
            </div>
            <div class="testimonial-author">
              <img src="https://images.unsplash.com/photo-1472099645785-5658abf4ff4e?w=60&h=60&fit=crop&crop=face" alt="Robert Chen">
              <div class="author-info">
                <h5>Robert Chen</h5>
                <span>Property Investor</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section">
      <div class="container">
        <div class="cta-content">
          <h2>Ready to Find Your Dream Home?</h2>
          <p>Join thousands of satisfied families who found their perfect home with BuildEstate. Experience the difference of working with a trusted, award-winning platform.</p>
          <div class="cta-buttons">
            <router-link to="/" class="btn btn-primary">Start Your Search</router-link>
            <button class="btn btn-secondary">Schedule Consultation</button>
          </div>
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
            <div class="footer-social">
              <a href="#" class="social-link"><i class="fab fa-facebook"></i></a>
              <a href="#" class="social-link"><i class="fab fa-twitter"></i></a>
              <a href="#" class="social-link"><i class="fab fa-instagram"></i></a>
              <a href="#" class="social-link"><i class="fab fa-linkedin"></i></a>
            </div>
          </div>
          <div class="footer-links">
            <div class="footer-section">
              <h4>Services</h4>
              <ul>
                <li><router-link to="/buy">Buy Property</router-link></li>
                <li><router-link to="/rent">Rent Property</router-link></li>
                <li><router-link to="/sell">Sell Property</router-link></li>
                <li><router-link to="/agents">Find Agent</router-link></li>
              </ul>
            </div>
            <div class="footer-section">
              <h4>Company</h4>
              <ul>
                <li><router-link to="/about">About Us</router-link></li>
                <li><router-link to="/careers">Careers</router-link></li>
                <li><router-link to="/press">Press</router-link></li>
                <li><router-link to="/blog">Blog</router-link></li>
              </ul>
            </div>
            <div class="footer-section">
              <h4>Support</h4>
              <ul>
                <li><router-link to="/help">Help Center</router-link></li>
                <li><router-link to="/contact">Contact Us</router-link></li>
                <li><router-link to="/privacy">Privacy Policy</router-link></li>
                <li><router-link to="/terms">Terms of Service</router-link></li>
              </ul>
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
  document.body.style.overflow = isMobileMenuOpen.value ? 'hidden' : ''
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
  document.body.style.overflow = ''
}

const handleResize = () => {
  if (window.innerWidth > 768) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('resize', handleResize)
  
  // Add scroll animations
  const observerOptions = {
    threshold: 0.1,
    rootMargin: '0px 0px -50px 0px'
  }

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('animate-in')
      }
    })
  }, observerOptions)

  const sections = document.querySelectorAll('section')
  sections.forEach(section => {
    observer.observe(section)
  })
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
  document.body.style.overflow = ''
})
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.about-page {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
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
  font-size: 1.8rem;
  font-weight: 700;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin: 0;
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
}

.nav-link:hover,
.nav-link.router-link-active {
  color: #667eea;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.language-selector {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  border: 1px solid #e1e5e9;
  border-radius: 8px;
  cursor: pointer;
}

/* Mobile Menu */
.navbar-toggler {
  display: none;
  flex-direction: column;
  width: 30px;
  height: 30px;
  background: transparent;
  border: none;
  cursor: pointer;
}

.hamburger-line {
  width: 100%;
  height: 3px;
  background: #333;
  margin: 2px 0;
  transition: all 0.3s ease;
}

.navbar-toggler.active .hamburger-line:nth-child(1) {
  transform: rotate(45deg) translate(6px, 6px);
}

.navbar-toggler.active .hamburger-line:nth-child(2) {
  opacity: 0;
}

.navbar-toggler.active .hamburger-line:nth-child(3) {
  transform: rotate(-45deg) translate(6px, -6px);
}

.mobile-menu-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 999;
  opacity: 0;
  visibility: hidden;
  transition: all 0.3s ease;
}

.mobile-menu-overlay.active {
  opacity: 1;
  visibility: visible;
}

.mobile-menu {
  position: fixed;
  top: 0;
  right: -100%;
  width: 300px;
  height: 100vh;
  background: white;
  z-index: 1000;
  transition: all 0.3s ease;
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
  padding: 1.5rem;
  border-bottom: 1px solid #e1e5e9;
}

.mobile-menu-header h3 {
  font-size: 1.5rem;
  font-weight: 700;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin: 0;
}

.close-btn {
  width: 40px;
  height: 40px;
  border: none;
  background: #e1e5e9;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.mobile-nav {
  flex: 1;
  padding: 1rem 0;
}

.mobile-nav-link {
  display: block;
  padding: 1rem 1.5rem;
  color: #333;
  text-decoration: none;
  transition: all 0.3s ease;
}

.mobile-nav-link:hover,
.mobile-nav-link.router-link-active {
  color: #667eea;
  background: rgba(102, 126, 234, 0.05);
}

.mobile-menu-footer {
  padding: 1.5rem;
  border-top: 1px solid #e1e5e9;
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

/* Section Headers */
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

/* Hero Section */
.about-hero {
  padding: 120px 0 80px;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  text-align: center;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 800;
  margin-bottom: 1.5rem;
}

.highlight {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero-subtitle {
  font-size: 1.25rem;
  color: #666;
  max-width: 600px;
  margin: 0 auto;
}

/* Our Story Section */
.our-story {
  padding: 80px 0;
  background: white;
}

.story-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.story-text h2 {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
}

.story-lead {
  font-size: 1.2rem;
  color: #667eea;
  font-weight: 600;
  margin-bottom: 1.5rem;
}

.story-text p {
  margin-bottom: 1.5rem;
  color: #666;
  line-height: 1.8;
}

.story-stats {
  display: flex;
  gap: 2rem;
  margin-top: 2rem;
}

.stat-item {
  text-align: center;
}

.stat-number {
  font-size: 2rem;
  font-weight: 700;
  color: #667eea;
  margin-bottom: 0.5rem;
}

.stat-label {
  font-size: 0.9rem;
  color: #666;
  font-weight: 500;
}

.story-image {
  position: relative;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
}

.story-image img {
  width: 100%;
  height: 500px;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.image-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.4);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: all 0.3s ease;
  color: white;
}

.story-image:hover .image-overlay {
  opacity: 1;
}

.story-image:hover img {
  transform: scale(1.05);
}

.play-button {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1rem;
  border: 2px solid white;
}

.play-button i {
  font-size: 2rem;
  margin-left: 5px;
}

/* Mission & Vision */
.mission-vision {
  padding: 80px 0;
  background: #f8fafc;
}

.mission-vision-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
}

.mission-card,
.vision-card {
  background: white;
  padding: 3rem;
  border-radius: 20px;
  text-align: center;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.mission-card:hover,
.vision-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.15);
}

.card-icon {
  font-size: 3rem;
  color: #667eea;
  margin-bottom: 1.5rem;
}

.mission-card h3,
.vision-card h3 {
  font-size: 1.8rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: #333;
}

/* Core Values */
.core-values {
  padding: 80px 0;
  background: white;
}

.values-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.value-card {
  background: #f8fafc;
  padding: 2rem;
  border-radius: 20px;
  text-align: center;
  transition: all 0.3s ease;
  border: 1px solid rgba(0, 0, 0, 0.05);
}

.value-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
  background: white;
}

.value-icon {
  font-size: 2.5rem;
  color: #667eea;
  margin-bottom: 1rem;
}

.value-card h4 {
  font-size: 1.3rem;
  font-weight: 600;
  margin-bottom: 1rem;
  color: #333;
}

.value-card p {
  color: #666;
  line-height: 1.6;
}

/* Team Section */
.our-team {
  padding: 80px 0;
  background: #f8fafc;
}

.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
}

.team-member {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.team-member:hover {
  transform: translateY(-10px);
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.15);
}

.member-photo {
  position: relative;
  height: 300px;
  overflow: hidden;
}

.member-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.team-member:hover .member-photo img {
  transform: scale(1.1);
}

.member-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(102, 126, 234, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: all 0.3s ease;
}

.team-member:hover .member-overlay {
  opacity: 1;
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
  background: white;
  border-radius: 50%;
  color: #667eea;
  text-decoration: none;
  transition: all 0.3s ease;
}

.social-link:hover {
  background: #667eea;
  color: white;
  transform: translateY(-2px);
}

.member-info {
  padding: 1.5rem;
  text-align: center;
}

.member-info h4 {
  font-size: 1.3rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: #333;
}

.member-role {
  color: #667eea;
  font-weight: 600;
  margin-bottom: 1rem;
  font-size: 0.9rem;
}

.member-bio {
  color: #666;
  line-height: 1.6;
  font-size: 0.9rem;
}

/* Awards Section */
.awards-section {
  padding: 80px 0;
  background: white;
}

.awards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.award-item {
  text-align: center;
  padding: 2rem;
  background: #f8fafc;
  border-radius: 15px;
  transition: all 0.3s ease;
}

.award-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
  background: white;
}

.award-icon {
  font-size: 2.5rem;
  color: #667eea;
  margin-bottom: 1rem;
}

.award-item h4 {
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: #333;
}

.award-item p {
  color: #666;
  font-size: 0.9rem;
}

/* Statistics Section */
.stats-section {
  padding: 80px 0;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 2rem;
  text-align: center;
}

.stat-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  opacity: 0.8;
}

.stats-section .stat-number {
  font-size: 3rem;
  font-weight: 800;
  margin-bottom: 0.5rem;
  color: white;
}

.stats-section .stat-label {
  font-size: 1.1rem;
  opacity: 0.9;
  color: white;
}

/* Why Choose Us */
.why-choose-us {
  padding: 80px 0;
  background: #f8fafc;
}

.choose-us-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
}

.choose-item {
  background: white;
  padding: 2rem;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  border-left: 4px solid #667eea;
}

.choose-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}

.choose-number {
  font-size: 3rem;
  font-weight: 800;
  color: #667eea;
  margin-bottom: 1rem;
  opacity: 0.3;
}

.choose-item h3 {
  font-size: 1.3rem;
  font-weight: 600;
  margin-bottom: 1rem;
  color: #333;
}

.choose-item p {
  color: #666;
  line-height: 1.6;
}

/* Testimonials */
.testimonials {
  padding: 80px 0;
  background: white;
}

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.testimonial-card {
  background: #f8fafc;
  padding: 2rem;
  border-radius: 20px;
  transition: all 0.3s ease;
}

.testimonial-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
  background: white;
}

.testimonial-content {
  margin-bottom: 1.5rem;
}

.testimonial-content p {
  font-style: italic;
  color: #555;
  line-height: 1.6;
  font-size: 1.1rem;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.testimonial-author img {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  object-fit: cover;
}

.author-info h5 {
  font-weight: 600;
  color: #333;
  margin-bottom: 0.25rem;
}

.author-info span {
  color: #667eea;
  font-size: 0.9rem;
}

/* CTA Section */
.cta-section {
  padding: 80px 0;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  text-align: center;
}

.cta-content h2 {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
}

.cta-content p {
  font-size: 1.2rem;
  margin-bottom: 2rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
  opacity: 0.9;
  line-height: 1.6;
}

.cta-buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.cta-buttons .btn-primary {
  background: white;
  color: #667eea;
}

.cta-buttons .btn-primary:hover {
  background: #f8fafc;
  transform: translateY(-2px);
}

.cta-buttons .btn-secondary {
  border-color: white;
  color: white;
}

.cta-buttons .btn-secondary:hover {
  background: white;
  color: #667eea;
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
}

.footer-brand p {
  color: #a0aec0;
  line-height: 1.6;
  margin-bottom: 1.5rem;
}

.footer-social {
  display: flex;
  gap: 1rem;
}

.footer-social .social-link {
  background: rgba(255, 255, 255, 0.1);
  color: white;
}

.footer-social .social-link:hover {
  background: #667eea;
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

.footer-section ul li a {
  color: #a0aec0;
  text-decoration: none;
  transition: color 0.3s ease;
}

.footer-section ul li a:hover {
  color: #667eea;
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

/* Responsive Design */
@media (max-width: 768px) {
  .desktop-nav {
    display: none;
  }
  
  .navbar-toggler {
    display: flex;
  }
  
  .desktop-only {
    display: none;
  }
  
  .hero-title {
    font-size: 2.5rem;
  }
  
  .story-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  
  .story-stats {
    justify-content: center;
  }
  
  .mission-vision-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  
  .mobile-menu {
    width: 90vw;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  .footer-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  
  .footer-links {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  
  .cta-buttons {
    flex-direction: column;
    align-items: center;
  }
}

@media (max-width: 480px) {
  .hero-title {
    font-size: 2rem;
  }
  
  .story-stats {
    flex-direction: column;
    gap: 1rem;
  }
  
  .cta-content h2 {
    font-size: 2rem;
  }
}
</style>