<template>
  <section class="hero">
    <div class="hero-inner">
      <div class="hero-card">
        <img src="~/assets/dipperhoney.png" alt="Honey Dipper" class="honey-img" />
        <div class="hero-content">
          <span class="badge">100% Organic</span>
          <h1>Pure Sweetness from Nature</h1>
          <p>
            Pure raw honey, carefully sourced from pristine natural forests.
            Unheated, unfiltered,<br /> and free of additives — harvested with love by Thai farmers.
          </p>
          <div class="hero-buttons">
            <button class="btn-primary" @click="emit('shop-now')">Shop Now</button>
            <button class="btn-secondary" @click="emit('learn-more')">Learn More</button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const emit = defineEmits(['shop-now', 'learn-more'])
</script>

<style scoped>
.hero {
  background: transparent;
  padding: 0 30px 30px;
  margin-top: -120px;
  position: relative;
  z-index: 20;
}

.hero-inner {
  display: flex;
  justify-content: center;
  padding: 0 0 30px;
}

.hero-card {
  display: flex;
  align-items: center;
  gap: 0;
  background: linear-gradient(
    to top,
    rgba(255, 255, 255, 0.95) 0%,
    rgba(255, 255, 255, 0.5) 50%,
    rgba(255, 255, 255, 0.1) 100%
  );
  backdrop-filter: blur(6px) saturate(150%);
  -webkit-backdrop-filter: blur(6px) saturate(150%);
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 20px;
  padding: 28px 40px 28px 0;
  box-shadow: 0 8px 32px rgba(180, 120, 0, 0.15);
  overflow: visible;
  position: relative;
  width: 100%;
}

.honey-img {
  flex: 0 0 auto;
  width: 470px;
  height: auto;
  object-fit: contain;
  margin-top: -230px;
  margin-bottom: -30px;
  position: relative;
  z-index: 1;
  filter: drop-shadow(0 8px 20px rgba(120, 60, 0, 0.25));
  transform: scaleX(-1);
}

.hero-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  text-align: right;
  gap: 14px;
}

.badge {
  background: #f5e0b0;
  color: #7a4e00;
  font-size: 12px;
  font-weight: 600;
  padding: 5px 14px;
  border-radius: 20px;
}

h1 {
  font-size: 60px;
  font-weight: 800;
  color: #2d1a00;
  line-height: 1.2;
  margin-top: -8px;
}

.hero-card p {
  font-size: 20px;
  color: #7a6040;
  line-height: 1.7;
}

.hero-buttons {
  display: flex;
  gap: 12px;
  margin-top: 6px;
}

.btn-primary {
  background: #d4781a;
  color: #fff;
  border: none;
  padding: 11px 26px;
  border-radius: 50px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
}

.btn-primary:hover {
  background: #b8620e;
  transform: scale(1.03);
}

.btn-secondary {
  background: transparent;
  color: #2d1a00;
  border: 2px solid #2d1a00;
  padding: 11px 26px;
  border-radius: 50px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
}

.btn-secondary:hover {
  background: rgba(0, 0, 0, 0.05);
  transform: scale(1.03);
}

@media (max-width: 768px) {
  .hero {
    padding: 0 16px 24px;
    margin-top: -60px;
  }

  .hero-card {
    flex-direction: column;
    align-items: center;
    padding: 20px 20px 28px;
    gap: 0;
  }

  .honey-img {
    width: 220px;
    margin-top: -80px;
    margin-bottom: -10px;
  }

  .hero-content {
    align-items: center;
    text-align: center;
    gap: 10px;
  }

  h1 {
    font-size: 28px;
    line-height: 1.25;
  }

  .hero-card p {
    font-size: 14px;
  }

  .hero-buttons {
    flex-direction: column;
    width: 100%;
    gap: 10px;
  }

  .btn-primary,
  .btn-secondary {
    width: 100%;
    text-align: center;
  }
}
</style>