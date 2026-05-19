<template>
  <section class="stats">
    <div class="stat-item" v-for="stat in stats" :key="stat.label">
      <span class="stat-value">{{ stat.value }}</span>
      <span class="stat-label">{{ stat.label }}</span>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { value: '15+',  label: 'Years of Experience' },
  { value: '8',    label: 'Bee Species' },
  { value: '10k+', label: 'Happy Customers' },
  { value: '100%', label: 'All Natural' },
]
</script>

<style scoped>
.stats {
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: 50px 40px 120px;
  background-color: #fdf6e3;
  position: relative;
  overflow: visible;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
}

.stat-value {
  font-size: 40px;
  font-weight: 800;
  font-style: italic;
  color: #d4781a;
}

.stat-label {
  font-size: 14px;
  font-weight: 600;
  color: #5a3b00;
  letter-spacing: 0.3px;
}

@media (max-width: 768px) {
  .stats {
    flex-wrap: wrap;
    gap: 30px;
    padding: 40px 20px;
  }
  .stat-item {
    flex: 0 0 45%;
  }
}
</style>