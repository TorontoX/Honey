<template>
  <section class="products">
    <img src="~/assets/honeydripping.png" alt="" class="dripping-img" />
    <div class="products-header">
      <h2>Our Products</h2>
      <p>Premium Honey — Straight from the Hive to Your Table</p>
    </div>
    <div class="products-grid">
      <div class="product-card" v-for="product in products" :key="product.name">
        <span class="price-badge">${{ product.price }}</span>
        <div class="product-img-wrap">
          <img src="~/assets/honeypackaging.png" alt="honey" class="product-img" />
        </div>
        <div class="product-info">
          <h3>{{ product.name }}</h3>
          <p>{{ product.description }}</p>
          <span class="product-price">${{ product.price }} / {{ product.weight }}</span>
        </div>
        <button class="add-to-cart">+ Add to cart</button>
      </div>
    </div>
  </section>
</template>

<script setup>
const products = [
  {
    name: 'Wild Forest Honey',
    description: 'Northern rainforest, floral aroma with a rich, smooth sweetness.',
    price: '11.94',
    weight: '500g',
  },
  {
    name: 'Longan Blossom Honey',
    description: 'Blossom from Chiang Mai, golden-clear with a delicate sweetness.',
    price: '13.78',
    weight: '250g',
  },
  {
    name: 'Stingless Bee Honey',
    description: 'sour-sweet profile from native Thai stingless bees, rich in antioxidants.',
    price: '18.98',
    weight: '250g',
  },
  {
    name: 'Tea Flower Honey',
    description: 'blossom honey with a light, clean flavor — limited seasonal harvest.',
    price: '16.84',
    weight: '500g',
  },
]
</script>

<style scoped>
.products {
  background-color: #fdf6e3;
  padding: 60px 20px;
  position: relative;
  overflow: visible;
}

.dripping-img {
  position: absolute;
  right: 0;
  top: -100px;
  width: 500px;
  height: auto;
  pointer-events: none;
  z-index: 3;
}

.products-header {
  text-align: center;
  margin-bottom: 40px;
}

.products-header h2 {
  font-size: 32px;
  font-weight: 800;
  color: #2d1a00;
  margin-bottom: 8px;
}

.products-header p {
  font-size: 15px;
  color: #7a6040;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  max-width: 1500px;
  margin: 0 auto;
  gap: 80px;
}

.product-card {
  /* พื้นหลังสีครีมทั้ง Card */
  background-color: #f6ebd3; 
  border-radius: 35px; /* ความโค้งมนสูงตามรูป */
  padding: 14px;
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
  border: 3px solid #ffffff;
  box-shadow: 0 6px 14px rgba(0,0,0,0.05);
}

.product-card:last-child {
  z-index: 4;
}

/* สร้างส่วนสีขาวตรงมุมขวาบน */
.price-bg-cutout {
  position: absolute;
  top: 0;
  right: 0;
  background-color: #ffffff; /* พื้นหลังสีขาวเฉพาะจุด */
  padding: 10px 25px 15px 25px;
  border-bottom-left-radius: 30px; /* ทำให้มุมล่างซ้ายโค้งเข้า */
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1;
}

.price-badge {
  position: absolute;
  top: 0;
  right: 0;
  background-color: #ffffff;
  padding: 10px 20px 14px 20px;
  border-bottom-left-radius: 30px;
  font-size: 14px;
  font-weight: 800;
  color: #2d1a00;
  z-index: 1;
}

.product-img-wrap {
  width: 100%;
  height: 130px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 10px; /* เว้นที่ให้ราคาด้านบน */
}

.product-img {
  height: 100%;
  object-fit: contain;
}

.product-info {
  margin-top: 15px;
}

.product-info h3 {
  font-size: 15px;
  font-weight: 700;
  color: #3e2b12;
  margin-bottom: 4px;
}

.product-info p {
  font-size: 12px;
  color: #8a7051;
  line-height: 1.4;
  margin-bottom: 8px;
}

.product-price {
  font-size: 16px;
  font-weight: 700;
  color: #c08e30;
}

.add-to-cart {
  width: 100%;
  background: #2d1a00; /* สีน้ำตาลเข้มเกือบดำ */
  color: #fff;
  border: none;
  padding: 10px;
  border-radius: 50px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  margin-top: 15px;
}

.product-info {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.product-info h3 {
  font-size: 16px;
  font-weight: 700;
  color: #2d1a00;
}

.product-info p {
  font-size: 12px;
  color: #7a6040;
  line-height: 1.5;
}

.product-price {
  font-size: 13px;
  font-weight: 600;
  color: #d4781a;
}

.add-to-cart:hover {
  background: #4a2e00;
}

@media (max-width: 1024px) {
  .products-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 24px;
  }

  .dripping-img {
    width: 300px;
    top: -60px;
  }
}

@media (max-width: 768px) {
  .products {
    padding: 40px 16px 60px;
  }

  .products-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }

  .dripping-img {
    width: 200px;
    top: -40px;
  }

  .product-card {
    border-radius: 24px;
  }
}

@media (max-width: 480px) {
  .products-grid {
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }

  .product-img-wrap {
    height: 100px;
  }

  .dripping-img {
    display: none;
  }
}
</style>
