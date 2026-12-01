<template>
    <div>
        Etape {{ value + 1 }}/{{ max + 1}}
        <div><progress :value="value" :max="max"/> {{ value/max *100}} %</div>
    </div>
</template>

<script setup>
    defineProps({
        value: Number,
        max: Number
    })
</script>