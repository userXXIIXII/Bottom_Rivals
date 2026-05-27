<template>
    <div class="fighter-card">
        <h2>{{ fighter.name }}</h2>

        <p>{{ fighter.wins }} victoire(s)</p>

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