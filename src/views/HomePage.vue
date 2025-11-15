<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <ion-grid>
        <ion-row class="table-header">
          <ion-col><strong>Waktu</strong></ion-col>
          <ion-col><strong>Suhu (°C)</strong></ion-col>
        </ion-row>
        <ion-row v-for="(time, index) in weatherData.time" :key="index">
          <ion-col>{{ formatTime(time) }}</ion-col>
          <ion-col>{{ weatherData.temperature_2m[index] }}</ion-col>
        </ion-row>
      </ion-grid>
    </ion-content>
  </ion-page>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonGrid,
  IonRow,
  IonCol
} from '@ionic/vue'

const weatherData = ref({
  time: [],
  temperature_2m: []
})

const fetchWeather = async () => {
  const url = 'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
  const response = await fetch(url)
  const data = await response.json()
  weatherData.value = data.hourly
}

const formatTime = (isoString) => {
  const date = new Date(isoString)
  return date.toLocaleString('id-ID', {
    weekday: 'short',
    hour: '2-digit',
    minute: '2-digit'
  })
}

onMounted(fetchWeather)
</script>

<style scoped>
.table-header {
  background-color: #f0f0f0;
  font-weight: bold;
}
ion-row {
  border-bottom: 1px solid #ccc;
  padding: 8px 0;
}
</style>
