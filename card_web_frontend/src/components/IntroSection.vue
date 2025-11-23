<template>
  <section class="intro-section">
    <div class="intro-container">
      <h2 class="section-title">신용카드 현금화란?</h2>
      <p class="intro-text">
        신용카드 회원이라면 누구나 간편하게 이용할 수 있는 카드론!<br />
        한도조회는 신용점수에 영향을 주지 않으며,<br />
        이용 전 나에게 맞는 이자율과 상환 조건을 미리 확인할 수 있습니다.
      </p>
      
      <div class="cta-buttons">
        <button class="cta-btn cta-primary">
          👉 지금 앱에서 한도 확인하기
        </button>
        <button class="cta-btn cta-secondary">
          👉 간편 신청하고 즉시 입금받기
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.intro-section {
  padding: 5rem 2rem;
  background-color: #ffffff;
  text-align: center;
}

@media (max-width: 768px) {
  .intro-section {
    padding: 2.5rem 1.5rem;
  }
}

.intro-container {
  max-width: 900px;
  margin: 0 auto;
}

.section-title {
  font-size: 2.2rem;
  font-weight: bold;
  color: #2c5f6f;
  margin-bottom: 2rem;
}

.intro-text {
  font-size: 1.15rem;
  color: #555;
  line-height: 1.8;
  margin-bottom: 3rem;
}

.cta-buttons {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  align-items: center;
}

.cta-btn {
  padding: 1.2rem 3rem;
  font-size: 1.1rem;
  font-weight: 600;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  transition: all 0.3s;
  width: 100%;
  max-width: 400px;
}

.cta-primary {
  background-color: #3d9db1;
  color: white;
}

.cta-primary:hover {
  background-color: #2c7a8c;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(61, 157, 177, 0.3);
}

.cta-secondary {
  background-color: #f4a261;
  color: white;
}

.cta-secondary:hover {
  background-color: #e8944f;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(244, 162, 97, 0.3);
}

@media (max-width: 768px) {
  .section-title {
    font-size: 1.8rem;
  }
  
  .intro-text {
    font-size: 1rem;
  }
}
</style>



