<template>
  <section class="about-outer">
    
    <div class="about-inner-container">
      
      <div class="image-box">
        <img src="~/assets/boxhoney.jpg" alt="Box Honey" class="honey-box-img" />
      </div>

      <div class="content-box">
        <div class="text-wrapper">
          <h2 class="title">About Us</h2>
          <p class="subtitle">A Story from the Heart of the Forest</p>
          
          <p class="description">
            Baan Nam Phueng was founded with a love of nature and the belief that
            the best things come directly from it. We work with local farmers in
            Northern and Northeastern Thailand to harvest the purest, most
            sustainable honey possible.
          </p>

          <div class="badges-grid">
            <div class="badge-item">
              <div class="icon-square">🌿</div>
              <span class="badge-label">100% Organic Certified</span>
            </div>
            <div class="badge-item">
              <div class="icon-square">🔬</div>
              <span class="badge-label">Lab Quality Tested</span>
            </div>
            <div class="badge-item">
              <div class="icon-square">♻️</div>
              <span class="badge-label">Sustainably Harvested</span>
            </div>
            <div class="badge-item">
              <div class="icon-square">🚚</div>
              <span class="badge-label">Nationwide Delivery</span>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
/* พื้นหลังหลักของเว็บไซต์ (สีครีมอ่อนมาก) */
.about-outer {
  background-color: #fdf6e3;
  padding: 0;
  display: flex;
  justify-content: center;
}

.about-inner-container {
  display: flex;
  width: 100%;
  min-height: 300px;
  border-radius: 0;
  overflow: hidden;
  box-shadow: none;
}

.image-box {
  flex: 1.1; /* ให้ฝั่งรูปกว้างกว่านิดหน่อยตามรูปตัวอย่าง */
  background-color: #fff;
}

.honey-box-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* ฝั่งเนื้อหา: ปรับสีพื้นหลังให้เข้มกว่าสีด้านนอกนิดหน่อย */
.content-box {
  flex: 1;
  background-color: #f6ebd3; /* สีครีมเข้ม (Beige) ที่ตัดกับ #fdfaf0 */
  display: flex;
  align-items: center;
  padding: 60px;
}

.text-wrapper {
  width: 100%;
}

.title {
  font-size: 42px;
  font-weight: 700;
  color: #2d1a00;
  margin-bottom: 5px;
}

.subtitle {
  font-size: 16px;
  color: #8a7051;
  margin-bottom: 35px;
  font-weight: 500;
}

.description {
  font-size: 15px;
  color: #5c4a33;
  line-height: 1.7;
  margin-bottom: 40px;
}

.badges-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.badge-item {
  display: flex;
  align-items: center;
  gap: 12px;
}

.icon-square {
  width: 40px;
  height: 40px;
  background-color: #eebf3f;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  flex-shrink: 0;
}

.badge-label {
  font-size: 14px;
  color: #8a7051;
  font-weight: 600;
  font-style: italic;
}

/* สำหรับมือถือ */
@media (max-width: 992px) {
  .about-outer { padding: 40px 20px; }
  .about-inner-container { flex-direction: column; }
  .content-box { padding: 40px 30px; }
}
</style>