<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import FighterCard from './FighterCard.vue'
import ScoreBoard from './ScoreBoard.vue'
import { fighters as fightersData } from '../data/fighters.js'
import arenaBg from '../assets/Arene.png'
import fightTheme from '../assets/audio/bottom_rivals_fight_theme.wav'

const fighters = ref([...fightersData])

const fighter1 = ref(null)
const fighter2 = ref(null)

const gameStarted = ref(false)
const gameOver = ref(false)

const lastWinner = ref(null)
const finalWinner = ref(null)

const defeatedBy = ref({})

const audio = new Audio(fightTheme)
audio.loop = true
audio.volume = 0.35

const ranking = computed(() => {
  return [...fighters.value].sort((a, b) => b.wins - a.wins)
})

function startMusic() {
  audio.play().catch(error => {
    console.log("Le navigateur bloque l'autoplay jusqu'au premier clic :", error)
  })

  window.removeEventListener('click', startMusic)
  window.removeEventListener('touchstart', startMusic)
}

onMounted(() => {
  startMusic()

  window.addEventListener('click', startMusic)
  window.addEventListener('touchstart', startMusic)
})

onBeforeUnmount(() => {
  audio.pause()
  window.removeEventListener('click', startMusic)
  window.removeEventListener('touchstart', startMusic)
})

function getRandomFighters() {
  const shuffled = [...fighters.value].sort(() => Math.random() - 0.5)

  fighter1.value = shuffled[0]
  fighter2.value = shuffled[1]
}

function startGame() {
  fighters.value.forEach(fighter => {
    fighter.wins = 0
  })

  defeatedBy.value = {}

  getRandomFighters()

  lastWinner.value = null
  finalWinner.value = null
  gameOver.value = false
  gameStarted.value = true
}

function vote(winner) {
  if (gameOver.value) return

  const loser = winner.id === fighter1.value.id ? fighter2.value : fighter1.value

  winner.wins++
  lastWinner.value = winner.name

  if (!defeatedBy.value[winner.id]) {
    defeatedBy.value[winner.id] = []
  }

  defeatedBy.value[winner.id].push(loser.id)

  if (winner.wins >= 10) {
    gameOver.value = true
    finalWinner.value = winner
    return
  }

  const availableFighters = fighters.value.filter(fighter => {
    return (
      fighter.id !== winner.id &&
      !defeatedBy.value[winner.id]?.includes(fighter.id)
    )
  })

  if (availableFighters.length === 0) {
    gameOver.value = true
    finalWinner.value = winner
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

  defeatedBy.value = {}

  getRandomFighters()

  lastWinner.value = null
  finalWinner.value = null
  gameOver.value = false
  gameStarted.value = true
}
</script>

<template>
  <main
    class="arena"
    :style="{
      backgroundImage: `linear-gradient(rgba(0, 0, 0, 0.35), rgba(0, 0, 0, 0.75)), url(${arenaBg})`
    }"
  >
    <section v-if="!gameStarted" class="home-screen">
      <h1>Bottom Rivals</h1>

      <div class="home-card">
        <h2>Bienvenue dans le jeu</h2>

        <p>
          Deux joueurs s'affrontent en duel. Vote pour celui qui gagne.
          Le gagnant reste dans l'arène, le perdant est remplacé par un autre rival.
        </p>

        <p>
          Le premier joueur à atteindre 10 victoires remporte la partie.
        </p>

        <button @click="startGame">
          Commencer le jeu
        </button>
      </div>
    </section>

    <template v-else>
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
    </template>
  </main>
</template>

<style scoped>
.home-screen {
  width: 100%;
  height: 100%;
  max-width: 390px;

  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 18px;
}

.home-card {
  width: 100%;
  padding: 22px 18px;
  border: 1px solid rgba(255, 51, 85, 0.7);
  border-radius: 22px;
  background:
    linear-gradient(
      145deg,
      rgba(20, 20, 28, 0.9),
      rgba(35, 20, 45, 0.72)
    );
  box-shadow:
    0 0 22px rgba(255, 51, 85, 0.42),
    inset 0 0 24px rgba(127, 90, 240, 0.15);
  backdrop-filter: blur(10px);
}

.home-card h2 {
  margin: 0 0 12px;
  font-size: 1.5rem;
  text-shadow: 0 0 12px rgba(255, 51, 85, 0.9);
}

.home-card p {
  margin: 0 0 12px;
  font-size: 0.9rem;
  line-height: 1.4;
  color: #e6e6f0;
}

.home-card button {
  width: 100%;
  margin-top: 10px;
  padding: 13px 14px;
  border: none;
  border-radius: 13px;
  background: linear-gradient(135deg, #ff3355, #7f5af0);
  color: white;
  font-size: 0.9rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.6px;
  box-shadow: 0 0 18px rgba(255, 51, 85, 0.55);
  cursor: pointer;
}

.home-card button:active {
  transform: scale(0.96);
}

.arena {
  height: 100dvh;
  max-height: 100dvh;
  overflow: hidden;
  padding: 10px 12px;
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
  margin: 6px 0 8px;
  font-size: clamp(1.35rem, 7vw, 2rem);
  line-height: 1;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  font-weight: 700;
  text-shadow: 0 0 12px rgba(255, 51, 85, 0.9);
}

.winner-text {
  margin: 0 0 6px;
  padding: 6px 10px;
  max-width: 95%;
  border: 1px solid rgba(255, 51, 85, 0.7);
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.45);
  color: #ffffff;
  font-size: 0.75rem;
  font-weight: 600;
  box-shadow: 0 0 14px rgba(255, 51, 85, 0.35);
  backdrop-filter: blur(8px);
}

.versus {
  width: 100%;
  max-width: 390px;
  flex: 1;
  min-height: 0;

  display: grid;
  grid-template-rows: 1fr auto 1fr;
  align-items: center;
  gap: 6px;
}

.vs {
  position: relative;
  z-index: 2;
  margin: -2px 0;
  font-size: clamp(2rem, 11vw, 3.1rem);
  font-weight: 800;
  line-height: 0.85;
  color: #ff3355;
  text-shadow:
    0 0 10px #ff3355,
    0 0 24px rgba(255, 51, 85, 0.9);
  animation: pulseVs 1.3s infinite alternate;
}

.game-over {
  width: 100%;
  max-width: 390px;
  height: calc(100dvh - 70px);
  padding: 12px;
  border: 1px solid rgba(255, 51, 85, 0.7);
  border-radius: 20px;
  background: rgba(10, 10, 15, 0.78);
  box-shadow:
    0 0 20px rgba(255, 51, 85, 0.45),
    inset 0 0 24px rgba(127, 90, 240, 0.15);
  backdrop-filter: blur(10px);

  display: flex;
  flex-direction: column;
  gap: 8px;
  overflow: hidden;
}

.game-over h2 {
  margin: 0;
  font-size: 1.25rem;
  color: #ffffff;
  text-shadow: 0 0 18px #ff3355;
  flex-shrink: 0;
}

.game-over p {
  margin: 0;
  font-size: 0.82rem;
  font-weight: 700;
  flex-shrink: 0;
}

.game-over button {
  width: 100%;
  padding: 11px 14px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(135deg, #ff3355, #7f5af0);
  color: white;
  font-weight: 800;
  font-size: 0.85rem;
  text-transform: uppercase;
  box-shadow: 0 0 16px rgba(255, 51, 85, 0.6);
  flex-shrink: 0;
  cursor: pointer;
}

.game-over button:active {
  transform: scale(0.97);
}

:deep(.scoreboard) {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  margin-top: 0;
}

@keyframes pulseVs {
  from {
    transform: scale(1);
    filter: brightness(1);
  }

  to {
    transform: scale(1.06);
    filter: brightness(1.25);
  }
}
</style>