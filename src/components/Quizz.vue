<template>
    <div>
        <h2><a href="https://www.youtube.com/watch?v=pdO0RT8Li5w&list=PLjwdMgw5TTLVQgowwmhNCpXfHMfM9Jove&index=10&t=2144s" target="_blank">{{ quizz.title }}</a></h2>
        <Progression :value="step" :max="quizz.questions.length - 1" />
        <Question :key="question.question" :question="question" v-if="state === 'question'" @answer="addAnswer"/>
        {{ answers }}
        <Recap v-if="state === 'recap'" :answers="answers" :quizz="quizz"/>
    </div>

</template>

<script setup>
import { computed, ref } from 'vue';
import Progression from './Progression.vue';
import Question from './Question.vue';
import Recap from './Recap.vue';

const props = defineProps({
    quizz: Object
})

const state = ref('question')
const answers = ref(props.quizz.questions.map(() => null))
const step = ref(0)
const question = computed(() => props.quizz.questions[step.value])
const addAnswer = (answer) => {
    answers.value[step.value] = answer
    if (step.value === props.quizz.questions.length - 1) {
        state.value = 'recap'
    } else {
        step.value++
    }
}
</script>

<style>
a {
    text-decoration: none;
    color: inherit;
}
</style>