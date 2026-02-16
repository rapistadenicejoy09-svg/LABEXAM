<template>
  <header class="header">
    <div class="header-container">
      <div class="logo-section">
        <h1 class="header-title">{{ title }}</h1>
        <div class="logo-accent"></div>
      </div>
      <nav class="header-nav">
        <router-link to="/" class="nav-link" active-class="active">
          <span class="nav-icon">🏠</span>
          <span>Home</span>
        </router-link>
        <router-link to="/students" class="nav-link" active-class="active">
          <span class="nav-icon">👥</span>
          <span>Students</span>
        </router-link>
      </nav>
    </div>
  </header>
</template>

<script>
export default {
  name: 'HeaderComponent',
  props: {
    title: {
      type: String,
      default: 'Student Info App'
    }
  }
}
</script>

<style scoped>
.header {
  background: var(--primary-gradient);
  border-bottom: 2px solid rgba(21, 87, 36, 0.3);
  padding: 1.5rem 0;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.header-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo-section {
  display: flex;
  align-items: center;
  gap: 1rem;
  position: relative;
}

.header-title {
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--text-white);
  margin: 0;
  letter-spacing: -0.5px;
}

.logo-accent {
  width: 8px;
  height: 8px;
  background: var(--accent-yellow);
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.5;
    transform: scale(1.2);
  }
}

.header-nav {
  display: flex;
  gap: 0.5rem;
}

.nav-link {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: rgba(255, 255, 255, 0.9);
  text-decoration: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  transition: all 0.3s ease;
  font-weight: 500;
  position: relative;
  overflow: hidden;
}

.nav-link:hover {
  color: var(--text-white);
  background: rgba(255, 255, 255, 0.15);
  transform: translateY(-2px);
}

.nav-link.active {
  background: rgba(255, 255, 255, 0.25);
  color: var(--text-white);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
  backdrop-filter: blur(10px);
}

.nav-icon {
  font-size: 1.2rem;
}

@media (max-width: 768px) {
  .header-container {
    flex-direction: column;
    gap: 1rem;
  }
  
  .header-title {
    font-size: 1.5rem;
  }
  
  .nav-link span:not(.nav-icon) {
    display: none;
  }
}
</style>
