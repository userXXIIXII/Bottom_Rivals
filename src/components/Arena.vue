<script setup>
import { ref, computed } from 'vue'
import FighterCard from './FighterCard.vue'
import ScoreBoard from './ScoreBoard.vue'
import { fighters as fightersData } from '../data/fighters.js'

const fighters = ref([...fightersData])

const fighter1 = ref(fighters.value[0])
const fighter2 = ref(fighters.value[1])

const lastWinner = ref(null)

const ranking = computed(() => {
    return [...fighters.value].sort((a, b) => b.wins - a.wins)
})

function vote(winner) {
    const loser = winner.id === fighter1.value.id ? fighter2.value : fighter1.value

    winner.wins++
    lastWinner.value = winner.name

    const availableFighters = fighters.value.filter(fighter => {
        return fighter.id !== winner.id && fighter.id !== loser.id
    })

    if (availableFighters.length === 0) {
        alert("Plus aucun combattant disponible !")
        return
    }

    const randomIndex = Math.floor(Math.random() * availableFighters.length)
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
        {{ lastWinner }} reste dans l'arène !
        </p>

        <div class="versus">
        <FighterCard :fighter="fighter1" @vote="vote" />

        <span class="vs">VS</span>

        <FighterCard :fighter="fighter2" @vote="vote" />
        </div>

        <ScoreBoard :fighters="ranking" />
    </main>
</template>