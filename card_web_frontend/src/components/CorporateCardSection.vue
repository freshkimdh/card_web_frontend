<template>
  <section class="corporate-section">
    <div class="corporate-container">
      <h2 class="section-title">법인카드대출</h2>
      
      <div class="corporate-content">
        <div class="corporate-intro">
          <p class="intro-text">
            급여일, 부가세 납부일, 예상치 못한 지출 등으로<br />
            단기적인 자금 유동성이 필요하실 때 이용!!
          </p>
        </div>
        
        <div class="corporate-features">
          <div class="feature-box">
            <div class="feature-icon">⚡</div>
            <h3>서류 없이 즉시 입금</h3>
            <p>저희 카드대출 서비스는 그런 상황에서 서류 없이 즉시 입금 가능한 비대면 금융 서비스로, 대표님 명의의 카드만 있으시면 24시간 언제든지 신청 가능하십니다.</p>
          </div>
          
          <div class="feature-box">
            <div class="feature-icon">💰</div>
            <h3>최대 오천만 원까지</h3>
            <p>최대 오천만 원까지 이용 가능하며, 승인 시 대표님 계좌로 바로 입금되어 급한 자금 수요에도 유연하게 대응!!</p>
          </div>
          
          <div class="feature-box">
            <div class="feature-icon">🛡️</div>
            <h3>법인 재무에 영향 없음</h3>
            <p>이용하신 내역은 개인 신용으로만 관리되며, 법인 재무에 영향을 주지 않아 대표님 개인의 유동성 관리 측면에서도 효과적!!</p>
          </div>
        </div>
        
        <div class="corporate-check">
          <h3 class="check-title">💡 한도나 이자율 등 구체적인 조건 확인을 원하시면</h3>
          <p class="check-text">
            지금 바로 간단히 도와드릴 수 있습니다.<br />
            조회는 신용에 영향 없이 가능하고, 이용 여부는 조회 후 결정하셔도 괜찮습니다.
          </p>
        </div>
        
        <div class="cta-box">
          <div class="cta-item">
            <h4>"지금 필요한 자금,</h4>
            <p>바로캐쉬 카드대출로 바로 해결!"</p>
          </div>
          <div class="cta-item">
            <h4>"급할 때, 기다리지 말고!</h4>
            <p>바로캐쉬 카드대출 즉시 신청"</p>
          </div>
          <div class="cta-item">
            <h4>"복잡함 없이 간편하게!</h4>
            <p>바로캐쉬 카드대출"</p>
          </div>
          <div class="cta-item">
            <h4>"신뢰할 수 있는 금융 파트너,</h4>
            <p>바로캐쉬 카드대출"</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.corporate-section {
  padding: 5rem 2rem;
  background-color: #ffffff;
}

@media (max-width: 768px) {
  .corporate-section {
    padding: 2.5rem 1.5rem;
  }
}

.corporate-container {
  max-width: 1200px;
  margin: 0 auto;
}

.section-title {
  font-size: 2.2rem;
  font-weight: bold;
  color: #2c5f6f;
  margin-bottom: 2rem;
  text-align: center;
}

.corporate-intro {
  text-align: center;
  margin-bottom: 3rem;
}

.intro-text {
  font-size: 1.2rem;
  color: #555;
  line-height: 1.8;
}

.corporate-features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.feature-box {
  background: linear-gradient(135deg, #f5f7fa 0%, #e8f4f8 100%);
  padding: 2rem;
  border-radius: 12px;
  text-align: center;
  transition: transform 0.3s;
}

.feature-box:hover {
  transform: translateY(-8px);
}

.feature-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.feature-box h3 {
  font-size: 1.3rem;
  font-weight: bold;
  color: #2c5f6f;
  margin-bottom: 1rem;
}

.feature-box p {
  font-size: 1rem;
  color: #666;
  line-height: 1.6;
}

.corporate-check {
  background-color: #fff9e6;
  padding: 2rem;
  border-radius: 12px;
  border-left: 4px solid #f4a261;
  margin-bottom: 3rem;
  text-align: center;
}

.check-title {
  font-size: 1.3rem;
  font-weight: bold;
  color: #2c5f6f;
  margin-bottom: 1rem;
}

.check-text {
  font-size: 1.05rem;
  color: #555;
  line-height: 1.8;
}

.cta-box {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
}

.cta-item {
  background: linear-gradient(135deg, #3d9db1 0%, #2a9d8f 100%);
  color: white;
  padding: 1.5rem;
  border-radius: 12px;
  text-align: center;
  transition: all 0.3s;
  cursor: pointer;
}

.cta-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(61, 157, 177, 0.3);
}

.cta-item h4 {
  font-size: 1.1rem;
  font-weight: bold;
  margin-bottom: 0.5rem;
}

.cta-item p {
  font-size: 0.95rem;
  opacity: 0.95;
}

@media (max-width: 768px) {
  .corporate-features {
    grid-template-columns: 1fr;
  }
  
  .cta-box {
    grid-template-columns: 1fr;
  }
}
</style>



