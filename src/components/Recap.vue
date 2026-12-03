<template>
    <h2>RECAP</h2>
    <p>
        Score : {{ score }}/{{ quizz.questions.length }}
        <br>Min {{ quizz.minimum_score }}
    </p>
    <p :class="hasWon ? 'success' : 'fail'">
        {{ hasWon ? quizz.success : quizz.fail }}
    </p>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
    quizz: Object,
    answers: Array
})

const score = computed(() => {
    return props.quizz.questions.reduce((acc, question, index) => {
        if (question.answer === props.answers[index]) {
            return acc+1
        }
        return acc
    }, 0)
})

const hasWon = computed(() => score.value >= props.quizz.minimum_score)
</script>

<style>
.success {
    font-size: 3rem;
    font-family: Impact, Haettenschweiler, 'Arial Narrow Bold', sans-serif;
    color: #30a412;
}

.fail {
    font-size: 3rem;
    font-family: system-ui, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
    color : #c79720;
}
</style>