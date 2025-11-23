<template>
  <section class="faq-section">
    <div class="faq-container">
      <h2 class="section-title">자주 묻는 질문 (FAQ)</h2>
      
      <div class="faq-list">
        <div 
          v-for="(faq, index) in faqs" 
          :key="index" 
          class="faq-item"
          @click="toggleFAQ(index)"
        >
          <div class="faq-question">
            <h3>{{ faq.question }}</h3>
            <span class="faq-icon">{{ openIndex === index ? '−' : '+' }}</span>
          </div>
          <div v-if="openIndex === index" class="faq-answer">
            <p>{{ faq.answer }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const openIndex = ref(null)

const faqs = [
  {
    question: "신용카드 현금화는 어떻게 진행되나요?",
    answer: "1:1 전문 상담원과의 상담을 통해 한도와 무이자 할부를 확인하고, 수수료 및 결제금액을 확인한 후 즉시 본인 통장으로 입금됩니다. 전체 과정은 약 1분 정도 소요됩니다."
  },
  {
    question: "모든 신용카드가 가능한가요?",
    answer: "네, 모든 신용카드 이용이 가능합니다. 단, 카드연체로 이용이 중지된 경우에는 서비스 이용이 불가능합니다."
  },
  {
    question: "한도 조회 시 신용점수에 영향을 주나요?",
    answer: "아니요, 한도 조회는 신용점수에 영향을 주지 않습니다. 부담 없이 조회 후 이용 여부를 결정하실 수 있습니다."
  },
  {
    question: "법인카드도 이용 가능한가요?",
    answer: "네, 대표님 명의의 법인카드로 최대 5천만 원까지 이용 가능합니다. 법인 재무에는 영향을 주지 않으며 개인 신용으로만 관리됩니다."
  },
  {
    question: "입금은 얼마나 걸리나요?",
    answer: "결제 후 본인 명의 통장으로 즉시 입금되며, 전체 과정은 단 1분이면 완료됩니다."
  },
  {
    question: "서류 제출이 필요한가요?",
    answer: "아니요, 별도 서류나 방문 없이 즉시 진행 가능합니다. 본인 명의 신용카드와 통장만 있으면 됩니다."
  }
]

const toggleFAQ = (index) => {
  openIndex.value = openIndex.value === index ? null : index
}
</script>

<style scoped>
.faq-section {
  padding: 5rem 2rem;
  background-color: #f8f9fa;
}

@media (max-width: 768px) {
  .faq-section {
    padding: 2.5rem 1.5rem;
  }
}

.faq-container {
  max-width: 900px;
  margin: 0 auto;
}

.section-title {
  font-size: 2.2rem;
  font-weight: bold;
  color: #2c5f6f;
  margin-bottom: 3rem;
  text-align: center;
}

.faq-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.faq-item {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: all 0.3s;
}

.faq-item:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.faq-question {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  background-color: white;
}

.faq-question h3 {
  font-size: 1.1rem;
  font-weight: 600;
  color: #2c5f6f;
  margin: 0;
}

.faq-icon {
  font-size: 1.5rem;
  color: #3d9db1;
  font-weight: bold;
  min-width: 30px;
  text-align: center;
}

.faq-answer {
  padding: 0 2rem 1.5rem 2rem;
  background-color: #f8f9fa;
  animation: slideDown 0.3s ease-out;
}

.faq-answer p {
  font-size: 1rem;
  color: #666;
  line-height: 1.6;
  margin: 0;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 768px) {
  .faq-question {
    padding: 1.2rem 1.5rem;
  }
  
  .faq-question h3 {
    font-size: 1rem;
  }
  
  .faq-answer {
    padding: 0 1.5rem 1.2rem 1.5rem;
  }
}
</style>



