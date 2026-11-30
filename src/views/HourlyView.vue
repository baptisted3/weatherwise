<script setup>
import { ref, computed, onMounted } from 'vue'
import { Chart } from 'vue-chartjs'
import {
  Chart as ChartJS,
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  BarElement,
  LineController,
  BarController,
  Title,
  Tooltip,
  Legend
} from 'chart.js'

import { getWeather } from '../services/weatherService'

ChartJS.register(
  CategoryScale,
  LinearScale,
  PointElement,
  LineElement,
  BarElement,
  LineController,
  BarController,
  Title,
  Tooltip,
  Legend
)

const weather = ref(null)
const loading = ref(true)
const error = ref('')

const location =
  localStorage.getItem('selectedLocation') || 'Wake Forest, NC'

onMounted(async () => {
  try {
    weather.value = await getWeather(location)
  } catch {
    error.value = 'Unable to load the hourly forecast.'
  } finally {
    loading.value = false
  }
})

const hourlyWeather = computed(() => {
  return weather.value?.forecast?.forecastday?.[0]?.hour || []
})

function formatHour(time) {
  const hour = Number(time.split(' ')[1].split(':')[0])
  return `${hour % 12 || 12} ${hour < 12 ? 'AM' : 'PM'}`
}

const chartData = computed(() => ({
  labels: hourlyWeather.value.map((hour) =>
    formatHour(hour.time)
  ),

  datasets: [
    {
      type: 'line',
      label: 'Temperature (°F)',
      data: hourlyWeather.value.map((hour) => hour.temp_f),
      borderColor: '#e67e22',
      backgroundColor: '#e67e22',
      borderWidth: 3,
      tension: 0.3,
      pointRadius: 3,
      yAxisID: 'temperature'
    },
    {
      type: 'bar',
      label: 'Rainfall (in)',
      data: hourlyWeather.value.map((hour) => hour.precip_in),
      backgroundColor: 'rgba(52, 152, 219, 0.65)',
      borderColor: '#2980b9',
      borderWidth: 1,
      borderRadius: 4,
      yAxisID: 'rainfall'
    }
  ]
}))

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,

  interaction: {
    mode: 'index',
    intersect: false
  },

  plugins: {
    legend: {
      position: 'top'
    }
  },

  scales: {
    temperature: {
      type: 'linear',
      position: 'left',
      title: {
        display: true,
        text: 'Temperature (°F)'
      }
    },

    rainfall: {
      type: 'linear',
      position: 'right',
      beginAtZero: true,
      suggestedMax: 0.1,
      title: {
        display: true,
        text: 'Rainfall (inches)'
      },
      grid: {
        drawOnChartArea: false
      }
    }
  }
}
</script>

<template>
  <main class="forecast-page">
    <h1>Hourly Forecast</h1>
    <p>View hourly temperatures and rainfall amounts.</p>

    <p v-if="loading" role="status">
      Loading hourly forecast...
    </p>

    <p v-else-if="error" role="alert">
      {{ error }}
    </p>

    <section
      v-else-if="weather && hourlyWeather.length"
      class="forecast-card"
    >
      <h2>
        {{ weather.location.name }},
        {{ weather.location.region }}
      </h2>

      <p>Today's Hourly Weather</p>

      <div class="chart-container">
        <Chart
          type="bar"
          :data="chartData"
          :options="chartOptions"
          aria-label="Hourly temperature and rainfall forecast"
          role="img"
        />
      </div>

      <div class="chart-summary">
        <div>
          <h3>Daily High</h3>
          <p>
            {{ Math.round(weather.forecast.forecastday[0].day.maxtemp_f) }}°F
          </p>
        </div>

        <div>
          <h3>Daily Low</h3>
          <p>
            {{ Math.round(weather.forecast.forecastday[0].day.mintemp_f) }}°F
          </p>
        </div>

        <div>
          <h3>Total Precipitation</h3>
          <p>
            {{ weather.forecast.forecastday[0].day.totalprecip_in }} in
          </p>
        </div>
      </div>

      <details class="hourly-table">
        <summary>View hourly data table</summary>
        <table>
          <thead>
            <tr>
              <th scope="col">Time</th>
              <th scope="col">Temperature</th>
              <th scope="col">Rainfall</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="hour in hourlyWeather" :key="hour.time">
              <td>{{ formatHour(hour.time) }}</td>
              <td>{{ hour.temp_f }}°F</td>
              <td>{{ hour.precip_in }} in</td>
            </tr>
          </tbody>
        </table>
      </details>
    </section>

    <p v-else>No hourly forecast is available.</p>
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

.chart-container {
  position: relative;
  height: 400px;
  width: 100%;
  margin-top: 30px;
}

.chart-summary {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
  margin-top: 30px;
}

.chart-summary div {
  background: #e5f2fa;
  padding: 20px;
  border-radius: 12px;
}

.chart-summary h3 {
  font-size: 16px;
  margin: 0;
}

.chart-summary p {
  font-size: 26px;
  font-weight: bold;
  margin: 10px 0 0;
}

.hourly-table {
  margin-top: 30px;
  overflow-x: auto;
}

.hourly-table summary {
  cursor: pointer;
  font-weight: bold;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
}

th,
td {
  padding: 12px;
  border-bottom: 1px solid #dbe5ed;
}

th {
  background: #183b56;
  color: white;
}

@media (max-width: 600px) {
  .forecast-card {
    padding: 15px;
  }

  .chart-summary {
    grid-template-columns: 1fr;
  }

  .chart-container {
    height: 300px;
  }
}
</style>