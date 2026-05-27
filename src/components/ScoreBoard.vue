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

<style scoped>
.scoreboard {
  margin-top: 20px;
  padding: 18px;
  border-radius: 22px;
  border: 1px solid rgba(127, 90, 240, 0.7);
  background: rgba(10, 10, 15, 0.82);
  color: white;
  box-shadow:
    0 0 25px rgba(127, 90, 240, 0.4),
    inset 0 0 20px rgba(255, 51, 85, 0.1);
  backdrop-filter: blur(10px);
}

.scoreboard h2 {
  margin-top: 0;
  margin-bottom: 14px;
  font-size: 1.4rem;
  text-transform: uppercase;
  color: #ffffff;
  text-shadow: 0 0 14px #7f5af0;
}

.scoreboard ol {
  margin: 0;
  padding-left: 22px;
  text-align: left;
}

.scoreboard li {
  margin-bottom: 8px;
  padding: 8px 0;
  font-weight: 700;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.scoreboard li:first-child {
  color: #ffcc00;
  text-shadow: 0 0 12px rgba(255, 204, 0, 0.8);
}
</style>