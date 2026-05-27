<script setup>
import { ref, computed } from 'vue'
import FighterCard from './FighterCard.vue'
import ScoreBoard from './ScoreBoard.vue'
import { fighters as fightersData } from '../data/fighters.js'

const fighters = ref([...fightersData])

const fighter1 = ref(fighters.value[0])
const fighter2 = ref(fighters.value[1])

const lastWinner = ref(null)
const gameOver = ref(false)
const finalWinner = ref(null)

const ranking = computed(() => {
    return [...fighters.value].sort((a, b) => b.wins - a.wins)
})

function vote(winner) {
    if (gameOver.value) return

    const loser = winner.id === fighter1.value.id ? fighter2.value : fighter1.value

    winner.wins++
    lastWinner.value = winner.name

    if (winner.wins >= 10) {
        gameOver.value = true
        finalWinner.value = winner
        return
    }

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

    function restartGame() {
    fighters.value.forEach(fighter => {
        fighter.wins = 0
    })

    fighter1.value = fighters.value[0]
    fighter2.value = fighters.value[1]

    lastWinner.value = null
    gameOver.value = false
    finalWinner.value = null
}

import arenaBg from '../assets/Arene.png'
</script>

<template>
    <main class="arena" 
    :style="{
        backgroundImage: `linear-gradient(rgba(0, 0, 0, 0.35), rgba(0, 0, 0, 0.75)), url(${arenaBg})`
    }">
        <h1>Bottom Rivals</h1>

        <section v-if="gameOver" class="game-over">
        <h2>🏆 Victoire finale !</h2>

        <p>
            {{ finalWinner.name }} gagne le tournoi avec {{ finalWinner.wins }} victoires !
        </p>

        <ScoreBoard :fighters="ranking" />

        <button @click="restartGame">
            Recommencer
        </button>
        </section>

        <template v-else>
        <p v-if="lastWinner" class="winner-text">
            {{ lastWinner }} reste dans l'arène !
        </p>

        <div class="versus">
            <FighterCard :fighter="fighter1" @vote="vote" />

            <span class="vs">VS</span>

            <FighterCard :fighter="fighter2" @vote="vote" />
        </div>
        </template>
    </main>
</template>


<style scoped>
.arena {
  min-height: 100vh;
  padding: 24px 18px;
  text-align: center;
  color: white;

  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;

  display: flex;
  flex-direction: column;
  align-items: center;
}

.arena h1 {
  margin: 20px 0 30px;
  font-size: 2.4rem;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  font-weight: 400;
}

.winner-text {
  margin: 0 0 20px;
  padding: 10px 14px;
  border: 1px solid rgba(255, 51, 85, 0.7);
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.45);
  color: #ffffff;
  font-weight: 500;
  box-shadow: 0 0 20px rgba(255, 51, 85, 0.35);
  backdrop-filter: blur(8px);
}

.versus {
  width: 100%;
  max-width: 390px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 18px;
}

.vs {
  position: relative;
  z-index: 2;
  margin: -4px 0;
  font-size: 4rem;
  font-weight: 500;
  line-height: 1;
  color: #ff3355;
  animation: pulseVs 1.3s infinite alternate;
}

.game-over {
  width: 100%;
  max-width: 390px;
  padding: 24px 18px;
  border: 1px solid rgba(255, 51, 85, 0.7);
  border-radius: 24px;
  background: rgba(10, 10, 15, 0.78);
  box-shadow:
    0 0 25px rgba(255, 51, 85, 0.45),
    inset 0 0 30px rgba(127, 90, 240, 0.15);
  backdrop-filter: blur(10px);
}

.game-over h2 {
  margin-top: 0;
  color: #ffffff;
  text-shadow: 0 0 18px #ff3355;
}

.game-over p {
  font-size: 1.1rem;
  font-weight: 700;
}

.game-over button {
  width: 100%;
  margin-top: 18px;
  padding: 14px 18px;
  border: none;
  border-radius: 14px;
  background: linear-gradient(135deg, #ff3355, #7f5af0);
  color: white;
  font-weight: 900;
  font-size: 1rem;
  text-transform: uppercase;
  box-shadow: 0 0 20px rgba(255, 51, 85, 0.6);
}

.game-over button:active {
  transform: scale(0.97);
}

@keyframes pulseVs {
  from {
    transform: scale(1);
    filter: brightness(1);
  }

  to {
    transform: scale(1.08);
    filter: brightness(1.4);
  }
}
</style>