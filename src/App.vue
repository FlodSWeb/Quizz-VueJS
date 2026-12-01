<template>
  <div v-if="state === 'error'">
    Erreur lors du chargement du quizz
  </div>
  <div v-else>
    <Quizz :quizz="quizz" v-if="quizz"/>
  </div>  
</template>

<script setup>
import Quizz from './components/Quizz.vue';
import { onMounted, ref } from 'vue';

const quizz = ref(null);
const state = ref('loading')
let selected = ref(false)
document.title = "Quizz Vue JS"

onMounted(() => {
    fetch('/quizz.json')
    .then(r => {
        if (r.ok) {
            return r.json()
        }
        throw new Error("Impossible de récup les données")
    })
    .then(q => {
        quizz.value = q
        state.value = 'idle'
        console.log("quizz : ", quizz.value)
    })
    .catch(e => {
        state.value = 'error'
    })
})

</script>

<style>
body {
  background: #131313;
  color: #f0f0f0;
  font-family: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', Arial, sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
}

</style>
