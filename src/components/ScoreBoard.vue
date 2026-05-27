<template>
    <section class="scoreboard">
        <h2>Classement</h2>

        <ol>
        <li v-for="fighter in fighters" :key="fighter.id">
            {{ fighter.name }} — {{ fighter.wins }} victoire(s)
        </li>
        </ol>
    </section>
    </template>

    <script setup>
    defineProps({
    fighters: {
        type: Array,
        required: true
    }
})
</script>