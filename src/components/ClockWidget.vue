<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const now = ref(new Date());
let timer;

onMounted(() => {
    timer = setInterval(() => {
        now.value = new Date();
        console.log("Mise à jour de l'horloge");
    }, 1000);
});

onUnmounted(() => {
    clearInterval(timer);
});
</script>

<template>
    <p class="muted">Il est {{ now.toLocaleTimeString("fr-FR") }}</p>
</template>
