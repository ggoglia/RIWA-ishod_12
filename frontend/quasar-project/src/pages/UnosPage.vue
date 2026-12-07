<template>
  <q-page padding>
    <q-input v-model="ime" label="Ime" outlined class="q-mb-md" />
    <q-input v-model="prezime" label="Prezime" outlined class="q-mb-md" />
    <q-btn label="Spremi" color="primary" @click="spremi" />

    <q-card v-if="ispis" class="q-mt-md">
      <q-card-section>{{ ispis }}</q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const ime = ref('')
const prezime = ref('')
const ispis = ref('')

function spremi() {
  ispis.value = `${ime.value} ${prezime.value}`
  console.log(ime.value, prezime.value)
}
</script>