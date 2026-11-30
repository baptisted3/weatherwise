<script setup>
import { ref, onMounted, computed } from 'vue'
import { getWeather } from '../services/weatherService'

const weather = ref(null)
const loading = ref(true)
const error = ref('')

const location =
  localStorage.getItem('selectedLocation') || 'Wake Forest, NC'

onMounted(async () => {
  try {
    weather.value = await getWeather(location)
  } catch {
    error.value = 'Unable to load the three-day forecast.'
  } finally {
    loading.value = false
  }
})

const forecastDays = computed(() => {
  return weather.value?.forecast?.forecastday || []
})

function formatDate(date) {
  return new Date(date + 'T12:00:00').toLocaleDateString('en-US', {
    weekday: 'long',
    month: 'short',
    day: 'numeric'
  })
}
</script>

<template>
  <main class="forecast-page">
    <h1>3 Day Forecast</h1>
    <p>Plan ahead with your three-day weather outlook.</p>

    <p v-if="loading" role="status">
      Loading forecast...
    </p>

    <p v-else-if="error" role="alert">
      {{ error }}
    </p>

    <section
      v-else-if="weather && forecastDays.length"
      class="forecast-card"
    >
      <h2>
        {{ weather.location.name }},
        {{ weather.location.region }}
      </h2>

      <p>Upcoming Weather Conditions</p>

      <div class="table-container">
        <table>
          <caption>Three-day weather forecast</caption>

          <thead>
            <tr>
              <th scope="col">Day</th>
              <th scope="col">Conditions</th>
              <th scope="col">High</th>
              <th scope="col">Low</th>
              <th scope="col">Chance of Rain</th>
            </tr>
          </thead>

          <tbody>
            <tr
              v-for="(day, index) in forecastDays"
              :key="day.date"
            >
              <th scope="row">
                <strong v-if="index === 0">Today</strong>
                <strong v-else-if="index === 1">Tomorrow</strong>
                <strong v-else>Day 3</strong>

                <span class="date">
                  {{ formatDate(day.date) }}
                </span>
              </th>

              <td>
                <div class="condition">
                  <img
                    :src="'https:' + day.day.condition.icon"
                    alt=""
                  />
                  <span>{{ day.day.condition.text }}</span>
                </div>
              </td>

              <td class="high-temp">
                {{ Math.round(day.day.maxtemp_f) }}°F
              </td>

              <td class="low-temp">
                {{ Math.round(day.day.mintemp_f) }}°F
              </td>

              <td>
                {{ day.day.daily_chance_of_rain }}%
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <p class="forecast-note">
        Weather forecasts are subject to change.
      </p>
    </section>

    <p v-else>No forecast is available.</p>
  </main>
</template>

<style scoped>
.forecast-page {
  min-height: 100vh;
  padding: 40px 5%;
  text-align: center;
  background: #e5f2fa;
  color: #183b56;
}

h1 {
  font-size: 38px;
  margin-bottom: 10px;
}

.forecast-card {
  max-width: 1100px;
  margin: 30px auto;
  padding: 30px;
  background: white;
  border-radius: 20px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.table-container {
  overflow-x: auto;
  margin-top: 30px;
}

table {
  width: 100%;
  border-collapse: collapse;
  min-width: 600px;
}

caption {
  padding: 10px;
  font-weight: bold;
}

thead {
  background: #183b56;
  color: white;
}

th,
td {
  padding: 20px 15px;
  text-align: center;
  border-bottom: 1px solid #dbe5ed;
}

tbody tr:nth-child(even) {
  background: #f0f7fc;
}

tbody tr:hover {
  background: #e5f2fa;
}

.date {
  display: block;
  font-size: 13px;
  font-weight: normal;
  color: #64748b;
  margin-top: 6px;
}

.condition {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.condition img {
  width: 64px;
  height: 64px;
}

.high-temp {
  color: #b45309;
  font-size: 24px;
  font-weight: bold;
}

.low-temp {
  color: #245b83;
  font-size: 24px;
  font-weight: bold;
}

.forecast-note {
  margin-top: 25px;
  color: #64748b;
  font-size: 14px;
  font-style: italic;
}

@media (max-width: 600px) {
  .forecast-card {
    padding: 15px;
  }

  h1 {
    font-size: 30px;
  }
}
</style>