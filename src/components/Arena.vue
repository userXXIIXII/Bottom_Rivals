<script setup>
import { ref } from 'vue'
import FighterCard from './components/FighterCard.vue'
import fightersData from './data/fighters.js'

const fighters = ref([...fightersData])

const fighter1 = ref(fighters.value[0])
const fighter2 = ref(fighters.value[1])

function vote(winner) {
    const loser = winner.id === fighter.value.id ? figher2.value : fighter.value
    winner.wins++

    const availableFighters = fighters.value.filter(fighter => {
        return fighter.id !== winner.id && fighter.id !== loser.id
    })

    if (avaibleFighters.length === 0) {
        alert("Plus aucun combattant disponible !")
        return
    }

    const randomIndex = Math.oor(Math.random() * availableFighters.length)
    const newFighter = availableFighters[randomIndex]

    if (loser.id === fighter1.value.id) {
        fighter1.value = newFighter
    } else {
        fighter2.value = newFighter
    }
}
</script>

<template>
    <main class="arena">
        <h1>Bottom Rivals</h1>

        <p v-if="lastWinner" class="winner-text">
            {{ lastWinner }} reste dans l'Arena !
        </p>

        <div class="versus">
            <FighterCard :fighter="fighter2" @vote="vote"/>

            <span class="vs">VS</span>

            <FighterCard :fighter="fighter2" @vote="vote" />
        </div>

        <ScoreBoard :fighters="ranking" />
    </main>
</template>


