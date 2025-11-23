<template>
  <footer class="footer">
    <div class="footer-container">
      <div class="footer-contact">
        <h3 class="footer-title">바로캐쉬 고객센터</h3>
        <p class="footer-description">365일 24시간 운영됩니다</p>
        
        <div class="contact-buttons">
          <button class="contact-btn phone-btn">
            <svg class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
            </svg>
            <span>전화 무료상담</span>
          </button>
          
          <button class="contact-btn kakao-btn">
            <svg class="btn-icon kakao-icon" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 3C6.5 3 2 6.6 2 11c0 2.8 1.9 5.3 4.7 6.7L6 21.5l4.4-2.6c.5.1 1 .1 1.6.1 5.5 0 10-3.6 10-8S17.5 3 12 3z"/>
            </svg>
            <span>카카오 무료상담</span>
          </button>
        </div>
      </div>
      
      <div class="footer-info">
        <p class="copyright">© 2024 바로캐쉬. All rights reserved.</p>
        <div class="footer-links">
          <a href="#" class="footer-link">이용약관</a>
          <span class="divider">|</span>
          <a href="#" class="footer-link">개인정보처리방침</a>
          <span class="divider">|</span>
          <a href="#" class="footer-link">사업자정보</a>
        </div>
      </div>
    </div>
  </footer>
</template>

<script setup>
</script>

<style scoped>
.footer {
  background-color: #2c5f6f;
  color: white;
  padding: 3rem 2rem 2rem;
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
}

.footer-contact {
  text-align: center;
  margin-bottom: 2rem;
}

.footer-title {
  font-size: 1.8rem;
  font-weight: bold;
  margin-bottom: 0.5rem;
}

.footer-description {
  font-size: 1.1rem;
  margin-bottom: 2rem;
  opacity: 0.9;
}

.contact-buttons {
  display: flex;
  justify-content: center;
  gap: 1.5rem;
  flex-wrap: wrap;
  margin-bottom: 2rem;
}

.contact-btn {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  padding: 1rem 2.5rem;
  font-size: 1.1rem;
  font-weight: 600;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  transition: all 0.3s;
}

.phone-btn {
  background-color: #3d9db1;
  color: white;
}

.phone-btn:hover {
  background-color: #2c7a8c;
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(61, 157, 177, 0.4);
}

.kakao-btn {
  background-color: #fee500;
  color: #3c1e1e;
}

.kakao-btn:hover {
  background-color: #fada0a;
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(254, 229, 0, 0.4);
}

.btn-icon {
  width: 24px;
  height: 24px;
}

.kakao-icon {
  color: #3c1e1e;
}

.footer-info {
  text-align: center;
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
}

.copyright {
  font-size: 0.95rem;
  margin-bottom: 1rem;
  opacity: 0.8;
}

.footer-links {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.footer-link {
  color: white;
  text-decoration: none;
  font-size: 0.9rem;
  opacity: 0.8;
  transition: opacity 0.3s;
}

.footer-link:hover {
  opacity: 1;
}

.divider {
  opacity: 0.5;
}

@media (max-width: 768px) {
  .footer-title {
    font-size: 1.5rem;
  }
  
  .contact-buttons {
    flex-direction: column;
    align-items: center;
  }
  
  .contact-btn {
    width: 100%;
    max-width: 300px;
    justify-content: center;
  }
}
</style>



