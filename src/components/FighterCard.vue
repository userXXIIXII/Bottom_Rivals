<template>
  <div class="fighter-card">
    <div class="fighter-img-wrapper">
      <img :src="fighter.image" :alt="fighter.name" class="fighter-img" />
    </div>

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

<style scoped>
.fighter-card {
  width: 100%;
  min-height: 0;
  padding: 8px 10px;
  border: 1px solid rgba(255, 51, 85, 0.65);
  border-radius: 18px;
  background:
    linear-gradient(
      145deg,
      rgba(20, 20, 28, 0.88),
      rgba(35, 20, 45, 0.68)
    );
  box-shadow:
    0 0 18px rgba(255, 51, 85, 0.32),
    inset 0 0 18px rgba(127, 90, 240, 0.12);
  backdrop-filter: blur(8px);
}

.fighter-card h2 {
  margin: 6px 0 3px;
  font-size: clamp(1rem, 5vw, 1.35rem);
  line-height: 1.05;
  font-weight: 700;
  color: #ffffff;
  text-shadow: 0 0 12px rgba(255, 51, 85, 0.8);
}

.fighter-card p {
  margin: 0 0 6px;
  font-size: 0.78rem;
  font-weight: 600;
  color: #d6d6e7;
}

.fighter-card button {
  width: 100%;
  padding: 9px 10px;
  border: none;
  border-radius: 11px;
  background: linear-gradient(135deg, #ff3355, #7f5af0);
  color: white;
  font-size: 0.75rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.4px;
  box-shadow: 0 0 14px rgba(255, 51, 85, 0.55);
  cursor: pointer;
}

.fighter-card button:active {
  transform: scale(0.96);
}

.fighter-img-wrapper {
  width: 100%;
  height: clamp(155px, 28dvh, 220px);
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 4px;
}

.fighter-img {
  height: 100%;
  max-width: 100%;
  width: auto;
  object-fit: contain;
  object-position: center;

  border-radius: 14px;
  border: 1px solid rgba(255, 51, 85, 0.8);
  box-shadow: 0 0 16px rgba(255, 51, 85, 0.55);
}
</style>
