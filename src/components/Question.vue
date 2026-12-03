<template>
    <div class="question">
        <h3>{{ question.question }}</h3>
        <ul>
            <li v-for="(choice, index) in randomArray" :key="choice">
                <label :for="`answer${index}`">
                    <input :id="`answer${index}`" type="radio" name="answer" v-model="answer" :value="choice">
                    {{ choice }}
                </label>
            </li>
        </ul>
        <button :disabled="!hasAnswer" @click="emits('answer', answer)">Question suivante</button>
    </div>
</template>

<script setup>
import { shuffleArray } from '@/functions';
import { computed, ref } from 'vue';

const props = defineProps({
    question: Object
})
const emits = defineEmits(['answer'])
const answer = ref(null)
const hasAnswer = computed(() => answer.value !== null)
// watch(() => props.question, () => {
//     answer.value = null
// })
const randomArray = computed(() => shuffleArray(props.question.choices))
</script>

<style>
.question {
    padding-top: 2rem;
}
.question > h3 {
    border-bottom: 2px solid #f0f0f0;
    padding-bottom: 5px;
}

li {
    list-style: none;
    margin: 1rem;
}

button {
    display: block;
    margin: 3rem auto;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    font-weight: bold;
    padding: 10px;
    border-radius: 4px;
    background-color: #f0f0f0;
}
</style>