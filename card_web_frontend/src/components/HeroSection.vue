<template>
  <section class="hero">
    <div class="hero-container">
      <div class="hero-content">
        <h1 class="hero-title">
          갑작스러운 자금이 필요할 때,<br />
          복잡한 서류 없이 빠르게!<br />
          바로캐쉬로 간편하게 해결하세요.
        </h1>
        <p class="hero-subtitle">
          바로캐쉬 고객센터는 365일 24시간 운영됩니다. ^^
        </p>
        <p class="hero-highlight">
          결제후 입금까지 단 1분이면 완료!!
        </p>
        
        <div class="hero-features">
          <div class="feature-item">
            <svg class="feature-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
            <span>앱에서 1분이면 신청 완료</span>
          </div>
          <div class="feature-item">
            <svg class="feature-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
            <span>별도 서류·방문 없이 즉시 입금</span>
          </div>
          <div class="feature-item">
            <svg class="feature-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
            <span>모든신용카드 현금화 가능!!</span>
          </div>
        </div>
      </div>
      
      <div class="hero-actions">
        <button class="btn btn-primary">전화 상담하기</button>
        <button class="btn btn-secondary">
          <svg class="kakao-icon" viewBox="0 0 24 24" fill="currentColor">
            <path d="M12 3C6.5 3 2 6.6 2 11c0 2.8 1.9 5.3 4.7 6.7L6 21.5l4.4-2.6c.5.1 1 .1 1.6.1 5.5 0 10-3.6 10-8S17.5 3 12 3z"/>
          </svg>
          카카오톡 상담
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.hero {
  background: linear-gradient(135deg, #f5f7fa 0%, #e8f4f8 100%);
  padding: 4rem 2rem;
  min-height: 500px;
  display: flex;
  align-items: center;
}

@media (max-width: 768px) {
  .hero {
    padding: 2.5rem 1.5rem;
    min-height: auto;
  }
}

.hero-container {
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.hero-content {
  margin-bottom: 3rem;
}

.hero-title {
  font-size: 3rem;
  font-weight: bold;
  color: #2c5f6f;
  line-height: 1.3;
  margin-bottom: 1.5rem;
}

.hero-subtitle {
  font-size: 1.25rem;
  color: #555;
  margin-bottom: 1rem;
}

.hero-highlight {
  font-size: 1.4rem;
  font-weight: bold;
  color: #f4a261;
  margin-bottom: 2.5rem;
}

.hero-features {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.1rem;
  color: #333;
}

.feature-icon {
  width: 24px;
  height: 24px;
  color: #3d9db1;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.btn {
  padding: 1rem 2.5rem;
  font-size: 1.1rem;
  font-weight: 600;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.btn-primary {
  background-color: #3d9db1;
  color: white;
}

.btn-primary:hover {
  background-color: #2c7a8c;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(61, 157, 177, 0.3);
}

.btn-secondary {
  background-color: white;
  color: #3d9db1;
  border: 2px solid #3d9db1;
}

.btn-secondary:hover {
  background-color: #3d9db1;
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(61, 157, 177, 0.2);
}

.kakao-icon {
  width: 20px;
  height: 20px;
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 2rem;
  }
  
  .hero-subtitle {
    font-size: 1rem;
  }
  
  .btn {
    width: 100%;
    justify-content: center;
  }
}
</style>

