<template>
  <footer class="footer">
    <div class="footer-inner">
      <div class="footer-logo">
        <div class="logo-circle">🍯</div>
        <span class="logo-text">BANN NAM PHUENG</span>
      </div>
      <p class="footer-tagline">Pure Natural Honey — From Thai Farmers' Hearts to Your Hands</p>
      <div class="footer-divider"></div>
      <p class="footer-copy">© {{ year }} Bann Nam Phueng. All rights reserved.</p>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
  background-color: #3d1f00;
  padding: 60px 40px 40px;
}

.footer-inner {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-circle {
  width: 44px;
  height: 44px;
  background-color: #eebf3f;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 22px;
}

.logo-text {
  font-size: 18px;
  font-weight: 800;
  color: #f5e0b0;
  letter-spacing: 1.5px;
}

.footer-tagline {
  font-size: 13px;
  color: #a88050;
  font-style: italic;
  text-align: center;
}

.footer-divider {
  width: 60px;
  height: 2px;
  background-color: #5a3500;
  border-radius: 2px;
  margin: 4px 0;
}

.footer-copy {
  font-size: 12px;
  color: #6b4c25;
}
</style>
