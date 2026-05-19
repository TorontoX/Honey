<template>
  <section class="contact-section">
    <div class="contact-inner">

      <div class="contact-info">
        <h2 class="info-title">Get in Touch</h2>
        <p class="info-subtitle">We'd love to hear from you</p>

        <ul class="info-list">
          <li>
            <span class="info-icon">📍</span>
            <span>123 Forest Lane, Mae Rim District,<br />Chiang Mai 50180, Thailand</span>
          </li>
          <li>
            <span class="info-icon">📞</span>
            <span>+66 53 123 456</span>
          </li>
          <li>
            <span class="info-icon">✉️</span>
            <span>hello@bannamphueng.com</span>
          </li>
          <li>
            <span class="info-icon">🕐</span>
            <span>Mon – Sat: 8:00 AM – 6:00 PM</span>
          </li>
        </ul>

        <div class="social-row">
          <a href="#" class="social-btn" aria-label="Instagram">
            <svg viewBox="0 0 24 24" fill="currentColor" width="20" height="20"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zM12 0C8.741 0 8.333.014 7.053.072 2.695.272.273 2.69.073 7.052.014 8.333 0 8.741 0 12c0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98C8.333 23.986 8.741 24 12 24c3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98C15.668.014 15.259 0 12 0zm0 5.838a6.162 6.162 0 100 12.324 6.162 6.162 0 000-12.324zM12 16a4 4 0 110-8 4 4 0 010 8zm6.406-11.845a1.44 1.44 0 100 2.881 1.44 1.44 0 000-2.881z"/></svg>
          </a>
          <a href="#" class="social-btn" aria-label="Facebook">
            <svg viewBox="0 0 24 24" fill="currentColor" width="20" height="20"><path d="M24 12.073C24 5.405 18.627 0 12 0S0 5.405 0 12.073c0 6.027 4.388 11.021 10.125 11.927V15.57H7.078v-3.497h3.047V9.428c0-3.007 1.793-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953h-1.514c-1.491 0-1.956.925-1.956 1.874v2.252h3.328l-.532 3.497h-2.796v8.43C19.612 23.094 24 18.1 24 12.073z"/></svg>
          </a>
        </div>
      </div>

      <div class="contact-form-box">
        <h3 class="form-title">Send Us a Message</h3>
        <form class="contact-form" @submit.prevent>
          <div class="form-row">
            <div class="form-group">
              <label>Name</label>
              <input type="text" placeholder="Your name" />
            </div>
            <div class="form-group">
              <label>Phone</label>
              <input type="tel" placeholder="Your phone number" />
            </div>
          </div>
          <div class="form-group">
            <label>Email</label>
            <input type="email" placeholder="your@email.com" />
          </div>
          <div class="form-group">
            <label>Subject</label>
            <input type="text" placeholder="How can we help?" />
          </div>
          <div class="form-group">
            <label>Message</label>
            <textarea rows="5" placeholder="Tell us more..."></textarea>
          </div>
          <button type="submit" class="submit-btn">Send Message</button>
        </form>
      </div>

    </div>
  </section>
</template>

<style scoped>
.contact-section {
  background-color: #3d1f00;
  padding: 80px 40px;
}

.contact-inner {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1.6fr;
  gap: 60px;
  align-items: start;
}

.info-title {
  font-size: 34px;
  font-weight: 800;
  color: #ffffff;
  margin-bottom: 6px;
}

.info-subtitle {
  font-size: 14px;
  color: #f5e0b0;
  margin-bottom: 36px;
}

.info-list {
  list-style: none;
  padding: 0;
  margin: 0 0 36px;
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.info-list li {
  display: flex;
  align-items: flex-start;
  gap: 14px;
  font-size: 14px;
  color: #f5e0b0;
  line-height: 1.6;
}

.info-icon {
  font-size: 18px;
  flex-shrink: 0;
  margin-top: 1px;
}

.social-row {
  display: flex;
  gap: 12px;
}

.social-btn {
  width: 42px;
  height: 42px;
  background-color: #2d1a00;
  color: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  transition: background 0.2s;
}

.social-btn:hover {
  background-color: #d4781a;
}

.contact-form-box {
  background-color: #f5e0b0;
  border-radius: 20px;
  padding: 40px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.06);
}

.form-title {
  font-size: 22px;
  font-weight: 700;
  color: #2d1a00;
  margin-bottom: 28px;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-group label {
  font-size: 13px;
  font-weight: 600;
  color: #5c4a33;
}

.form-group input,
.form-group textarea {
  padding: 10px 14px;
  border: 1.5px solid #f6ebd3;
  border-radius: 10px;
  font-size: 14px;
  color: #2d1a00;
  background: #ffffff;
  outline: none;
  transition: border-color 0.2s;
  resize: none;
  font-family: inherit;
}

.form-group input:focus,
.form-group textarea:focus {
  border-color: #d4781a;
}

.submit-btn {
  background-color: #2d1a00;
  color: #fff;
  border: none;
  padding: 13px;
  border-radius: 50px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  margin-top: 4px;
  transition: background 0.2s;
}

.submit-btn:hover {
  background-color: #d4781a;
}

@media (max-width: 768px) {
  .contact-inner {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  .form-row {
    grid-template-columns: 1fr;
  }
  .contact-section {
    padding: 60px 20px;
  }
}
</style>
