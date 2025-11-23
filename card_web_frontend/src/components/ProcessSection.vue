<template>
  <section class="process-section">
    <div class="process-container">
      <h2 class="section-title">신용카드현금화 절차</h2>
      
      <div class="process-simple">
        <div class="process-flow">
          <span class="flow-item">
            <span class="flow-number">1</span>
            <span class="flow-text">1:1 전문상담</span>
          </span>
          <span class="flow-arrow">→</span>
          <span class="flow-item">
            <span class="flow-number">2</span>
            <span class="flow-text">한도 확인</span>
          </span>
          <span class="flow-arrow">→</span>
          <span class="flow-item">
            <span class="flow-number">3</span>
            <span class="flow-text">즉시 입금</span>
          </span>
        </div>
        
        <div class="process-notice">
          <p>⚠️ 카드연체 시 이용불가 | ✓ 본인명의 카드·통장 필수</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.process-section {
  padding: 3rem 2rem;
  background-color: #f8f9fa;
}

@media (max-width: 768px) {
  .process-section {
    padding: 2rem 1.5rem;
  }
}

.process-container {
  max-width: 1000px;
  margin: 0 auto;
}

.section-title {
  font-size: 2rem;
  font-weight: bold;
  color: #2c5f6f;
  margin-bottom: 2rem;
  text-align: center;
}

@media (max-width: 768px) {
  .section-title {
    font-size: 1.5rem;
    margin-bottom: 1.2rem;
  }
}

.process-simple {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

@media (max-width: 768px) {
  .process-simple {
    padding: 1.5rem 1rem;
  }
}

.process-flow {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
  margin-bottom: 1.5rem;
}

@media (max-width: 768px) {
  .process-flow {
    gap: 0.5rem;
    margin-bottom: 1rem;
  }
}

.flow-item {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: linear-gradient(135deg, #3d9db1 0%, #2a9d8f 100%);
  color: white;
  padding: 0.6rem 1.2rem;
  border-radius: 25px;
  font-weight: 600;
}

@media (max-width: 768px) {
  .flow-item {
    padding: 0.5rem 1rem;
    font-size: 0.85rem;
  }
}

.flow-number {
  background: rgba(255, 255, 255, 0.3);
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 0.9rem;
  font-weight: bold;
}

@media (max-width: 768px) {
  .flow-number {
    width: 20px;
    height: 20px;
    font-size: 0.8rem;
  }
}

.flow-text {
  font-size: 1rem;
}

@media (max-width: 768px) {
  .flow-text {
    font-size: 0.85rem;
  }
}

.flow-arrow {
  color: #3d9db1;
  font-size: 1.5rem;
  font-weight: bold;
}

@media (max-width: 768px) {
  .flow-arrow {
    font-size: 1.2rem;
    display: none;
  }
}

.process-notice {
  text-align: center;
  padding: 1rem;
  background: #fff9e6;
  border-radius: 8px;
  border-left: 4px solid #f4a261;
}

.process-notice p {
  font-size: 0.95rem;
  color: #555;
  margin: 0;
}

@media (max-width: 768px) {
  .process-notice {
    padding: 0.8rem;
  }
  
  .process-notice p {
    font-size: 0.8rem;
    line-height: 1.4;
  }
}
</style>



