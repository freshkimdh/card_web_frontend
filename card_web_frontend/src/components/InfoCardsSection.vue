<template>
  <section class="info-cards" id="usage">
    <div class="info-container">
      <h2 class="section-title">정보/갤러리</h2>
      
      <div class="cards-grid">
        <div class="info-card">
          <div class="card-image-placeholder"></div>
          <div class="card-badge">접근비 정보</div>
          <h3 class="card-title">신용카드 한글의 장점</h3>
          <p class="card-description">
            신용카드 혜택이 탄탄한 장점이 대해 영어보세요
          </p>
        </div>

        <div class="info-card">
          <div class="card-image-placeholder"></div>
          <div class="card-badge card-badge-orange">환율적 없는</div>
          <h3 class="card-title">신용카드 환율의 장점</h3>
          <p class="card-description">
            신용카드 현금화기 신탄한 장점이 대해 영어보세요
          </p>
        </div>

        <div class="info-card">
          <div class="card-image-placeholder"></div>
          <div class="card-badge card-badge-teal">관상선 앙똥</div>
          <h3 class="card-title">신용카드한글리의 장점</h3>
          <p class="card-description">
            신용카드 현금화의 탄탄한 장점이 대해 영어보세요
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.info-cards {
  padding: 5rem 2rem;
  background-color: #f8f9fa;
}

@media (max-width: 768px) {
  .info-cards {
    padding: 2.5rem 1.5rem;
  }
}

.info-container {
  max-width: 1200px;
  margin: 0 auto;
}

.section-title {
  font-size: 2rem;
  font-weight: bold;
  color: #2c5f6f;
  margin-bottom: 3rem;
  text-align: left;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}

.info-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: all 0.3s;
  cursor: pointer;
}

.info-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

.card-image-placeholder {
  width: 100%;
  height: 200px;
  background: linear-gradient(135deg, #e0f2f7 0%, #b2ebf2 100%);
  position: relative;
}

.card-badge {
  display: inline-block;
  background-color: #3d9db1;
  color: white;
  padding: 0.4rem 1rem;
  border-radius: 20px;
  font-size: 0.85rem;
  margin: 1.5rem 0 0 1.5rem;
  font-weight: 600;
}

.card-badge-orange {
  background-color: #f4a261;
}

.card-badge-teal {
  background-color: #2a9d8f;
}

.card-title {
  font-size: 1.3rem;
  font-weight: bold;
  color: #2c5f6f;
  margin: 1rem 1.5rem;
}

.card-description {
  font-size: 0.95rem;
  color: #666;
  line-height: 1.6;
  margin: 0 1.5rem 2rem;
}

@media (max-width: 1024px) {
  .cards-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .cards-grid {
    grid-template-columns: 1fr;
  }
}
</style>

