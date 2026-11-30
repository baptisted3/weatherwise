<script setup>
import { ref, onMounted, computed } from 'vue'
import { getWeather } from '../services/weatherService'

const location = ref(
  localStorage.getItem('selectedLocation') || 'Wake Forest, NC'
)
const weather = ref(null)
const loading = ref(false)
const error = ref('')
const savedLocations = ref(
  JSON.parse(localStorage.getItem('savedLocations') || '[]')
)

async function searchWeather() {
  if (!location.value.trim()) return

  loading.value = true
  error.value = ''

  try {
    weather.value = await getWeather(location.value)
    localStorage.setItem(
      'selectedLocation',
      `${weather.value.location.name}, ${weather.value.location.region}, ${weather.value.location.country}`
    )
    console.log('Weather data:', weather.value)
  } catch {
    error.value = 'Unable to retrieve weather. Please check your location and API key.'
  } finally {
    loading.value = false
  }
}

const weatherBackground = computed(() => {
  const condition =
    weather.value?.current?.condition?.text?.toLowerCase() || ''

  let image = 'sunny.jpg'

  if (
    condition.includes('rain') ||
    condition.includes('drizzle') ||
    condition.includes('thunder')
  ) {
    image = 'rainy.jpg'
  } else if (
    condition.includes('cloud') ||
    condition.includes('overcast') ||
    condition.includes('mist') ||
    condition.includes('fog') ||
    condition.includes('snow')
  ) {
    image = 'cloudy.jpg'
  }

  return `url("${import.meta.env.BASE_URL}images/${image}")`
})

function saveLocation() {
  if (!weather.value) return

  const city = `${weather.value.location.name}, ${weather.value.location.region}`

  if (!savedLocations.value.includes(city)) {
    savedLocations.value.push(city)
    localStorage.setItem(
      'savedLocations',
      JSON.stringify(savedLocations.value)
    )
  }
}

function selectLocation(city) {
  location.value = city
  searchWeather()
}

function removeLocation(city) {
  savedLocations.value = savedLocations.value.filter(
    (item) => item !== city
  )

  localStorage.setItem(
    'savedLocations',
    JSON.stringify(savedLocations.value)
  )
}

onMounted(searchWeather)
</script>

<template>
  <main
    class="weather-container"
    :style="{ backgroundImage: weatherBackground }"
  >
    <h1>WeatherWise</h1>
    <p class="subtitle">Your daily weather companion</p>

    <form class="search-bar" @submit.prevent="searchWeather">
      <input
        v-model="location"
        type="text"
        placeholder="Enter a city or ZIP code"
        aria-label="City or ZIP code"
        required
      />
      <button type="submit" :disabled="loading">
        Search
      </button>
    </form>

    <div class="save-location">
      <button
        v-if="weather && !loading && !error"
        @click="saveLocation"
      >
        + Save Location
      </button>
    </div>

    <section class="saved-locations">
      <h2>Saved Locations</h2>

      <p v-if="savedLocations.length === 0">
        No saved locations yet.
      </p>

      <div
        v-for="city in savedLocations"
        :key="city"
        class="saved-item"
      >
        <button
          class="location-button"
          @click="selectLocation(city)"
          :disabled="loading"
        >
          {{ city }}
        </button>

        <button
          class="remove-button"
          @click="removeLocation(city)"
          :aria-label="'Remove ' + city"
        >
          ×
        </button>
      </div>
    </section>

    <p v-if="loading" role="status">Loading weather...</p>
    <p v-else-if="error" class="error" role="alert">
      {{ error }}
    </p>

    <section
      v-else-if="weather?.current && weather?.forecast?.forecastday?.length"
      class="weather-card"
    >
      <h2>
        {{ weather.location.name }},
        {{ weather.location.region }}
      </h2>

      <img
        v-if="weather.current.condition?.icon"
        :src="'https:' + weather.current.condition.icon"
        :alt="weather.current.condition?.text || 'Weather conditions'"
      />

      <div class="temperature">
        {{ Math.round(weather.current.temp_f) }}°F
      </div>

      <p>{{ weather.current.condition?.text }}</p>

      <div class="high-low">
        <span>
          High: {{ Math.round(weather.forecast.forecastday[0].day.maxtemp_f) }}°F
        </span>
        <span>Low: {{ Math.round(weather.forecast.forecastday[0].day.mintemp_f) }}°F
        </span>
      </div>

      <div class="weather-details">
        <p>Humidity: {{ weather.current.humidity }}%</p>
        <p>Wind: {{ weather.current.wind_mph }} mph</p>
        <p>Feels Like: {{ weather.current.feelslike_f }}°F</p>
      </div>
    </section>
  </main>
</template>

<style scoped>
.weather-container {
  width: 100%;
  min-height: 100vh;
  margin: 0;
  padding: 60px 8%;
  text-align: center;
  font-family: Arial, sans-serif;
  color: #183b56;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
  transition: background-image 0.5s ease;
}

h1 {
  font-size: 42px;
  margin-bottom: 5px;
}

.subtitle {
  color: #64748b;
  margin-bottom: 30px;
}

.search-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.search-bar input {
  flex: 1;
  min-width: 0;
  padding: 15px;
  border: 1px solid #b8c8d8;
  border-radius: 8px;
  font-size: 16px;
}

button {
  background: #245b83;
  color: white;
  border: none;
  padding: 15px 25px;
  border-radius: 8px;
  cursor: pointer;
}

button:hover {
  background: #183b56;
}

button:disabled {
  opacity: 0.6;
  cursor: wait;
}

.weather-card {
  background: rgba(255, 255, 255, 0.88);
  border-radius: 20px;
  padding: 35px;
  max-width: 850px;
  margin: 0 auto;
  backdrop-filter: blur(8px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15);
}

.weather-card img {
  width: 100px;
}

.temperature {
  font-size: 65px;
  font-weight: bold;
}

.high-low {
  display: flex;
  justify-content: center;
  gap: 25px;
  margin: 20px 0;
}

.weather-details {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
  border-top: 1px solid #b8c8d8;
  padding-top: 20px;
}

.error {
  color: #b91c1c;
}

h1,
.subtitle {
  color: white;
  text-shadow: 0 2px 6px rgba(0, 0, 0, 0.9);
}

.search-bar {
  max-width: 850px;
  margin: 0 auto 30px;
}

.save-location {
  margin-bottom: 20px;
}

.saved-locations {
  max-width: 850px;
  margin: 0 auto 30px;
  padding: 20px;
  background: rgba(255, 255, 255, 0.88);
  border-radius: 15px;
  backdrop-filter: blur(8px);
}

.saved-locations h2 {
  font-size: 22px;
  margin-bottom: 15px;
}

.saved-item {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
}

.location-button {
  flex: 1;
  text-align: left;
  background: #e5f2fa;
  color: #183b56;
}

.location-button:hover {
  background: #c9e2f2;
}

.remove-button {
  background: #b91c1c;
  color: white;
  font-size: 20px;
  padding: 10px 18px;
}

.remove-button:hover {
  background: #991b1b;
}
</style>