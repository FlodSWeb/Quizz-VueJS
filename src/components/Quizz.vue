<template>
    <div>
        <h2>{{ quizz.title }}</h2>
        <Progression :value="step" :max="quizz.questions.length - 1" />
        <Question :key="question.question" :question="question" v-if="state === 'question'" @answer="addAnswer"/>
        {{ answers }}
        <Recap v-if="state === 'recap'"/>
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