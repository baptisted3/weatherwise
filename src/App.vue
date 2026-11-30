<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <header class="navbar">
    <RouterLink to="/" class="brand">
      ☀ WeatherWise
    </RouterLink>

    <nav aria-label="Main navigation">
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/hourly">Hourly</RouterLink>
      <RouterLink to="/forecast">3 Day Forecast</RouterLink>
    </nav>
  </header>

  <RouterView />

  <footer class="site-footer">
  <p>© 2026 WeatherWise | Your daily weather companion</p>

  <p>
    Weather data provided by
    <a
      href="https://www.weatherapi.com/"
      target="_blank"
      rel="noopener noreferrer"
    >
      WeatherAPI.com
    </a>
  </p>

  <p>Designed and developed by Dirnelle Baptiste</p>
  </footer>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background-color: #f0f7fc;
  font-family: Arial, sans-serif;
}

#app {
  width: 100%;
  max-width: none;
  min-height: 100vh;
  margin: 0;
  padding: 0;
  display: block;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
  background: #183b56;
  padding: 20px 5%;
}

.navbar .brand {
  color: white;
  font-size: 24px;
  font-weight: bold;
  text-decoration: none;
}

.navbar nav {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

.navbar nav a {
  color: white;
  text-decoration: none;
  font-size: 16px;
  padding: 10px 15px;
  border-radius: 6px;
}

.navbar nav a:hover {
  background: #245b83;
}

.navbar nav a.router-link-exact-active {
  background: white;
  color: #183b56;
  font-weight: bold;
}

@media (max-width: 600px) {
  .navbar {
    flex-direction: column;
  }

  .navbar nav {
    justify-content: center;
    gap: 5px;
  }
}

.site-footer {
  background: #183b56;
  color: white;
  text-align: center;
  padding: 25px 20px;
  font-size: 14px;
}

.site-footer p {
  margin: 8px 0;
}

.site-footer a {
  color: #bde3ff;
  text-decoration: underline;
}

.site-footer a:hover {
  color: white;
}
</style>