<template>
  <section class="features" id="service">
    <div class="features-container">
      <div class="feature-card">
        <div class="feature-icon-wrapper">
          <svg class="feature-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
          </svg>
        </div>
        <h3 class="feature-title">안전한 거래</h3>
        <p class="feature-description">
          믿을 수 있는<br />
          안전한 서비스 개요
        </p>
      </div>

      <div class="feature-card">
        <div class="feature-icon-wrapper icon-yellow">
          <svg class="feature-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
          </svg>
        </div>
        <h3 class="feature-title">신속한 입금</h3>
        <p class="feature-description">
          빠른 현금화<br />
          신속하게 입금 완료
        </p>
      </div>

      <div class="feature-card">
        <div class="feature-icon-wrapper icon-teal">
          <svg class="feature-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M18.364 5.636l-3.536 3.536m0 5.656l3.536 3.536M9.172 9.172L5.636 5.636m3.536 9.192l-3.536 3.536M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-5 0a4 4 0 11-8 0 4 4 0 018 0z" />
          </svg>
        </div>
        <h3 class="feature-title">전문 상담원</h3>
        <p class="feature-description">
          1:1 맞춤 상담 제공
        </p>
      </div>

      <div class="feature-card">
        <div class="feature-icon-wrapper icon-blue">
          <svg class="feature-svg" viewBox="0 0 24 24" fill="none" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
          </svg>
        </div>
        <h3 class="feature-title">간편한 절차</h3>
        <p class="feature-description">
          간단한 서류<br />
          간편하게 진행
        </p>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.features {
  padding: 5rem 2rem;
  background-color: #ffffff;
}

@media (max-width: 768px) {
  .features {
    padding: 2rem 1.5rem;
  }
}

.features-container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 2rem;
}

.feature-card {
  text-align: center;
  padding: 2rem 1rem;
  transition: transform 0.3s;
}

@media (max-width: 768px) {
  .feature-card {
    padding: 0.8rem 0.4rem;
  }
}

.feature-card:hover {
  transform: translateY(-8px);
}

.feature-icon-wrapper {
  width: 80px;
  height: 80px;
  margin: 0 auto 1.5rem;
  background-color: #3d9db1;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
}

@media (max-width: 768px) {
  .feature-icon-wrapper {
    width: 50px;
    height: 50px;
    margin: 0 auto 0.7rem;
  }
}

.feature-icon-wrapper:hover {
  transform: scale(1.1);
}

.icon-yellow {
  background-color: #f4a261;
}

.icon-teal {
  background-color: #2a9d8f;
}

.icon-blue {
  background-color: #457b9d;
}

.feature-svg {
  width: 40px;
  height: 40px;
  color: white;
}

@media (max-width: 768px) {
  .feature-svg {
    width: 26px;
    height: 26px;
  }
}

.feature-title {
  font-size: 1.4rem;
  font-weight: bold;
  color: #2c5f6f;
  margin-bottom: 1rem;
}

@media (max-width: 768px) {
  .feature-title {
    font-size: 1rem;
    margin-bottom: 0.4rem;
  }
}

.feature-description {
  font-size: 0.95rem;
  color: #666;
  line-height: 1.6;
}

@media (max-width: 768px) {
  .feature-description {
    font-size: 0.8rem;
    line-height: 1.3;
  }
}

@media (max-width: 1024px) {
  .features-container {
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5rem;
  }
}

@media (max-width: 640px) {
  .features-container {
    grid-template-columns: repeat(2, 1fr);
    gap: 0.8rem;
  }
}
</style>

