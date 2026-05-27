<template>
    <div class="fighter-card">
        <img :src="fighter.image" :alt="fighter.name" class="fighter-img" />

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
    padding: 20px 16px;
    border: 1px solid rgba(255, 51, 85, 0.65);
    border-radius: 24px;
    background:
        linear-gradient(
        145deg,
        rgba(20, 20, 28, 0.9),
        rgba(35, 20, 45, 0.75)
        );
    box-shadow:
        0 0 25px rgba(255, 51, 85, 0.35),
        inset 0 0 25px rgba(127, 90, 240, 0.12);
    backdrop-filter: blur(10px);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.fighter-card:hover {
    transform: translateY(-3px);
    box-shadow:
        0 0 35px rgba(255, 51, 85, 0.55),
        inset 0 0 25px rgba(127, 90, 240, 0.18);
}

.fighter-card h2 {
    margin: 0 0 10px;
    font-size: 1.7rem;
    font-weight: 500;
    color: #ffffff;
    text-shadow: 0 0 14px rgba(255, 51, 85, 0.8);
}

.fighter-card p {
    margin: 0 0 16px;
    font-size: 1rem;
    font-weight: 700;
    color: #d6d6e7;
}

.fighter-card button {
    width: 100%;
    padding: 14px 16px;
    border: none;
    border-radius: 14px;
    background: linear-gradient(135deg, #ff3355, #7f5af0);
    color: white;
    font-size: 1rem;
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    box-shadow: 0 0 18px rgba(255, 51, 85, 0.55);
    cursor: pointer;
}

.fighter-card button:active {
    transform: scale(0.96);
}

.fighter-img {
    width: 100%;
    height: 260px;
    object-fit: cover;
    object-position: center top;
    border-radius: 18px;
    margin-bottom: 14px;
    border: 1px solid rgba(255, 51, 85, 0.7);
    box-shadow: 0 0 22px rgba(255, 51, 85, 0.45);
}
</style>
