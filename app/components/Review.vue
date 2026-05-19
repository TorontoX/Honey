<template>
  <section class="review-section">
    <div class="wave-top">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 130" preserveAspectRatio="none">
        <rect width="1000" height="130" fill="#fdf6e3"/>
        <!-- layer หลังสุด opacity ต่ำ ยอดสูง ฝั่งซ้าย -->
        <path d="M0,50 C80,20 180,70 320,45 C460,20 560,60 700,35 C800,18 900,45 1000,30 L1000,130 L0,130 Z" fill="#3d1f00" opacity="0.35"/>
        <!-- layer กลาง opacity ปานกลาง ยอดสูงรอง ฝั่งขวา -->
        <path d="M0,70 C120,90 250,40 420,65 C580,88 680,38 850,58 C920,68 960,78 1000,60 L1000,130 L0,130 Z" fill="#3d1f00" opacity="0.6"/>
        <!-- layer หน้าสุด opacity เต็ม ยอดเตี้ยสุด -->
        <path d="M0,88 C100,105 220,75 380,90 C540,105 660,72 820,88 C900,96 950,108 1000,95 L1000,130 L0,130 Z" fill="#3d1f00" opacity="1"/>
      </svg>
    </div>

    <div class="review-inner">
      <h2 class="review-title">Reviews</h2>
      <p class="review-subtitle">What Our Customers Say</p>

      <div class="review-cards">
        <div class="review-card" v-for="review in reviews" :key="review.name">
          <div class="stars">★★★★★</div>
          <p class="review-text">"{{ review.text }}"</p>
          <div class="reviewer">
            <div class="avatar">
              <svg viewBox="0 0 24 24" fill="currentColor" width="20" height="20">
                <path d="M12 12c2.7 0 4.8-2.1 4.8-4.8S14.7 2.4 12 2.4 7.2 4.5 7.2 7.2 9.3 12 12 12zm0 2.4c-3.2 0-9.6 1.6-9.6 4.8v2.4h19.2v-2.4c0-3.2-6.4-4.8-9.6-4.8z"/>
              </svg>
            </div>
            <div class="reviewer-info">
              <span class="reviewer-name">{{ review.name }}</span>
              <span class="reviewer-location">
                <svg viewBox="0 0 24 24" fill="currentColor" width="11" height="11" style="vertical-align: middle; margin-right: 3px;">
                  <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
                </svg>
                {{ review.location }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const reviews = [
  {
    name: 'Mr. Tom',
    location: 'Bangkok',
    text: 'Delicious honey with just the right sweetness — not too sweet, wonderfully fragrant. Bought it for my family and everyone loves it!',
  },
  {
    name: 'Miss. Bunny',
    location: 'Chalyaphum',
    text: 'I use the stingless bee honey for wounds and immunity — I feel much better! Already ordered 3 times.',
  },
  {
    name: 'MR. Kuma',
    location: 'Trung',
    text: "Beautiful packaging, perfect as a gift. Super fast delivery! The longan blossom honey is the best I've ever tasted.",
  },
]
</script>

<style scoped>
.review-section {
  background-color: #3d1f00;
  position: relative;
  padding-bottom: 80px;
  font-family: 'Georgia', serif;
}

.wave-top {
  width: 100%;
  line-height: 0;
}

.wave-top svg {
  width: 100%;
  height: 130px;
  display: block;
}

.review-inner {
  max-width: 1100px;
  margin: 0 auto;
  padding: 10px 40px 0;
  text-align: center;
}

.review-title {
  font-size: 38px;
  font-weight: 700;
  color: #f0ddb0;
  margin: 0 0 6px;
  letter-spacing: 0.5px;
}

.review-subtitle {
  font-size: 14px;
  color: #b89c72;
  margin: 0 0 48px;
  font-style: italic;
}

.review-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 22px;
}

.review-card {
  background-color: #8b6f4e;
  border-radius: 18px;
  padding: 26px 22px;
  text-align: left;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.stars {
  color: #d4922a;
  font-size: 17px;
  letter-spacing: 2px;
}

.review-text {
  font-size: 13.5px;
  color: #e8d0a8;
  line-height: 1.75;
  flex: 1;
  font-style: italic;
  margin: 0;
}

.reviewer {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-top: 2px;
}

.avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background-color: #6a4520;
  color: #d4922a;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.reviewer-info {
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.reviewer-name {
  font-size: 13.5px;
  font-weight: 600;
  color: #f0ddb0;
}

.reviewer-location {
  font-size: 11.5px;
  color: #b89c72;
  display: flex;
  align-items: center;
}

@media (max-width: 768px) {
  .review-cards {
    grid-template-columns: 1fr;
  }
  .review-inner {
    padding: 10px 20px 0;
  }
}
</style>