<template>
    <div class="fighter-card">
        <img :src="fighter.image" :alt="fighter.name">
        <h3>{{ fighter.name }}</h3>
        <p>Wins: {{ fighter.wins }}</p>

        <button @click="$emit('vote', fighter)">
            Voter pour {{ fighter.name }}
        </button>
    </div>
</template>

<script setup>
defineProps({
    fighter: {
        type: Object,
        required: true
    }
})

defineEmits(['vote'])
</script>
