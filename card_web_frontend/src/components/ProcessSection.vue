<template>
  <section class="process-section">
    <div class="process-container">
      <h2 class="section-title">신용카드현금화 절차</h2>
      
      <div class="process-steps">
        <div class="step">
          <div class="step-number">1</div>
          <h3 class="step-title">1:1 전문상담원과 상담</h3>
          <p class="step-description">수수료 및 무이자할부 상담</p>
        </div>
        
        <div class="arrow">→</div>
        
        <div class="step">
          <div class="step-number">2</div>
          <h3 class="step-title">한도 및 무이자할부</h3>
          <p class="step-description">결제금액 확인</p>
        </div>
        
        <div class="arrow">→</div>
        
        <div class="step">
          <div class="step-number">3</div>
          <h3 class="step-title">즉시 입금 완료</h3>
          <p class="step-description">본인 통장으로 입금</p>
        </div>
      </div>
      
      <div class="notice-box">
        <div class="notice-item">
          <span class="notice-icon">⚠️</span>
          <span>카드연체로 이용중지중이면 이용불가</span>
        </div>
        <div class="notice-item">
          <span class="notice-icon">✓</span>
          <span>본인명의 신용카드와 본인통장으로 입금가능</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.process-section {
  padding: 5rem 2rem;
  background-color: #f8f9fa;
}

.process-container {
  max-width: 1200px;
  margin: 0 auto;
}

.section-title {
  font-size: 2.2rem;
  font-weight: bold;
  color: #2c5f6f;
  margin-bottom: 3rem;
  text-align: center;
}

.process-steps {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 2rem;
  margin-bottom: 3rem;
  flex-wrap: wrap;
}

.step {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  text-align: center;
  flex: 1;
  min-width: 200px;
  max-width: 280px;
  transition: transform 0.3s;
}

.step:hover {
  transform: translateY(-8px);
}

.step-number {
  width: 50px;
  height: 50px;
  background-color: #3d9db1;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: bold;
  margin: 0 auto 1rem;
}

.step-title {
  font-size: 1.2rem;
  font-weight: bold;
  color: #2c5f6f;
  margin-bottom: 0.5rem;
}

.step-description {
  font-size: 0.95rem;
  color: #666;
}

.arrow {
  font-size: 2rem;
  color: #3d9db1;
  font-weight: bold;
}

.notice-box {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  border-left: 4px solid #f4a261;
  max-width: 800px;
  margin: 0 auto;
}

.notice-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.8rem 0;
  font-size: 1rem;
  color: #333;
}

.notice-icon {
  font-size: 1.3rem;
}

@media (max-width: 768px) {
  .arrow {
    display: none;
  }
  
  .process-steps {
    flex-direction: column;
  }
  
  .step {
    max-width: 100%;
  }
}
</style>



