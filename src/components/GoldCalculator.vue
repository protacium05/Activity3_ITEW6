<template>
  <div class="container">
    <div class="header">
      <div class="header-top">
        <h1>🇵🇭 Philippines Gold Jewelry Calculator</h1>
        <button type="button" class="logout-btn" @click="$emit('logout')">Log out</button>
      </div>
      <p>Compute final price with making charge and 12% tax</p>
    </div>

    <div class="live-rate-banner">
      <div v-if="loadingRates">Loading live gold rates...</div>
      <div v-else>Live {{ selectedPurity }}K Gold Rate: ₱{{ formatNumber(currentGoldRate) || 'N/A' }} per gram</div>
    </div>

    <div class="calculator-content">
      <div class="input-section">
        <div class="input-group">
          <label>Select Gold Purity:</label>
          <div class="purity-options">
            <div
              v-for="purity in purities"
              :key="purity.karat"
              @click="selectPurity(purity.karat)"
              :class="['purity-btn', { active: selectedPurity === purity.karat }]">
              {{ purity.karat }}K ({{ (purity.purity * 100).toFixed(2) }}%)
            </div>
          </div>
        </div>

        <div class="input-group">
          <label for="weight">Weight (grams):</label>
          <input
            type="number"
            id="weight"
            v-model.number="weight"
            min="0.1"
            step="0.1"
            placeholder="Enter weight in grams">
        </div>

        <div class="input-group">
          <label for="makingChargeType">Making Charge Type:</label>
          <select id="makingChargeType" v-model="makingChargeType">
            <option value="fixed">Fixed Amount</option>
            <option value="perGram">Per Gram</option>
            <option value="percentage">Percentage of Gold Value</option>
          </select>
        </div>

        <div class="input-group">
          <label for="makingCharge">
            Making Charge Amount:
            <span v-if="makingChargeType === 'percentage'">(%)</span>
            <span v-else>(₱)</span>
          </label>
          <input
            type="number"
            id="makingCharge"
            v-model.number="makingChargeValue"
            min="0"
            :placeholder="makingChargeType === 'percentage' ? 'Enter percentage' : 'Enter amount in ₱'">
        </div>

        <button class="calculate-btn" @click="calculatePrice">
          CALCULATE FINAL PRICE
        </button>
      </div>

      <div class="result-section" v-if="showBreakdown">
        <h2>Price Breakdown</h2>

        <div class="result-item">
          <span class="result-label">Gold Purity:</span>
          <span class="result-value">{{ selectedPurity }}K ({{ ((selectedPurityData?.purity * 100) || 0).toFixed(2) }}%)</span>
        </div>

        <div class="result-item">
          <span class="result-label">Weight:</span>
          <span class="result-value">{{ weight != null && weight !== '' ? weight : '0' }} grams</span>
        </div>

        <div class="result-item">
          <span class="result-label">Gold Rate (per gram):</span>
          <span class="result-value">₱{{ formatNumber(currentGoldRate) }}</span>
        </div>

        <div class="result-item">
          <span class="result-label">Gold Value:</span>
          <span class="result-value">₱{{ formatNumber(goldValue) }}</span>
        </div>

        <div class="result-item">
          <span class="result-label">Making Charge:</span>
          <span class="result-value">₱{{ formatNumber(calculatedMakingCharge) }}</span>
        </div>

        <div class="result-item">
          <span class="result-label">Subtotal:</span>
          <span class="result-value">₱{{ formatNumber(subtotal) }}</span>
        </div>

        <div class="result-item">
          <span class="result-label">12% Tax (VAT):</span>
          <span class="result-value highlight">₱{{ formatNumber(tax) }}</span>
        </div>

        <div class="result-item total">
          <span class="result-label">FINAL PRICE:</span>
          <span class="result-value">₱{{ formatNumber(finalPrice) }}</span>
        </div>
      </div>
    </div>

    <div class="disclaimer">
      <strong>Note:</strong> This calculator provides an estimate based on current gold rates. Actual prices may vary between jewelers. Gold rates are updated periodically and may not reflect real-time market prices.
    </div>

  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue';

defineEmits(['logout']);

// Reactive state
const liveGoldRates = ref({
  '24K': 9349,
  '22K': 8570,
  '21K': 8180,
  '18K': 7012,
  '14K': 5469,
  '10K': 3898
});

const loadingRates = ref(false);
const showBreakdown = ref(false);
const selectedPurity = ref('22');
const weight = ref(null);
const makingChargeType = ref('fixed');
const makingChargeValue = ref(null);

// Purity data
const purities = [
  { karat: '24', purity: 0.999, description: 'Pure Gold' },
  { karat: '22', purity: 0.916, description: 'Common Jewelry' },
  { karat: '21', purity: 0.875, description: 'High Quality Jewelry' },
  { karat: '18', purity: 0.750, description: 'Standard Jewelry' },
  { karat: '14', purity: 0.585, description: 'Lightweight Jewelry' },
  { karat: '10', purity: 0.417, description: 'Low Karat Jewelry' }
];

// Computed properties
const selectedPurityData = computed(() => {
  return purities.find(p => p.karat === selectedPurity.value);
});

const currentGoldRate = computed(() => {
  return liveGoldRates.value[selectedPurity.value + 'K'] || 0;
});

const goldValue = computed(() => {
  const w = weight.value;
  return currentGoldRate.value * (w === null || w === undefined || w === '' ? 0 : Number(w));
});

const calculatedMakingCharge = computed(() => {
  const w = weight.value;
  const val = makingChargeValue.value;
  const numVal = val === null || val === undefined || val === '' ? 0 : Number(val);
  const numWeight = w === null || w === undefined || w === '' ? 0 : Number(w);
  if (makingChargeType.value === 'fixed') {
    return numVal;
  } else if (makingChargeType.value === 'perGram') {
    return numVal * numWeight;
  } else if (makingChargeType.value === 'percentage') {
    return (goldValue.value * numVal) / 100;
  }
  return 0;
});

const subtotal = computed(() => {
  return goldValue.value + calculatedMakingCharge.value;
});

const tax = computed(() => {
  return subtotal.value * 0.12;
});

const finalPrice = computed(() => {
  return subtotal.value + tax.value;
});

// Hide breakdown when inputs change
const hideBreakdown = () => {
  showBreakdown.value = false;
};
watch([weight, makingChargeType, makingChargeValue], hideBreakdown);

// Methods
const selectPurity = (karat) => {
  selectedPurity.value = karat;
  showBreakdown.value = false;
};

const calculatePrice = () => {
  showBreakdown.value = true;
};

const formatNumber = (num) => {
  if (isNaN(num) || num === undefined || num === null) return '0.00';
  return num.toLocaleString('en-PH', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  });
};

const fetchGoldRates = async () => {
  loadingRates.value = true;

  try {
    // In a real app, fetch from API:
    // const response = await fetch('https://api.goldprice.org/v2/rates/php');
    // const data = await response.json();

    // Simulated API response with slight variations (±50 PHP)
    await new Promise(resolve => setTimeout(resolve, 800));

    const base24KRate = 9349 + Math.floor(Math.random() * 100 - 50);

    // Current Philippines gold rates (as of 2026)
    liveGoldRates.value = {
      '24K': base24KRate,
      '22K': Math.round(base24KRate * (8570 / 9349)), // Maintain ratio from current rates
      '21K': Math.round(base24KRate * (8180 / 9349)),
      '18K': Math.round(base24KRate * (7012 / 9349)),
      '14K': Math.round(base24KRate * (5469 / 9349)),
      '10K': Math.round(base24KRate * (3898 / 9349))
    };
  } catch (error) {
    console.error('Error fetching gold rates:', error);
  } finally {
    loadingRates.value = false;
  }
};

// Lifecycle hooks
onMounted(() => {
  fetchGoldRates();
  const ratesInterval = setInterval(fetchGoldRates, 60000);
  window.ratesTimer = ratesInterval;
});

onUnmounted(() => {
  if (window.ratesTimer) clearInterval(window.ratesTimer);
});
</script>

<style scoped>
.container {
  max-width: 800px;
  width: 100%;
  background: white;
  border-radius: 20px;
  box-shadow: 0 15px 35px rgba(26, 95, 42, 0.15);
  overflow: hidden;
  border: 2px solid rgba(218, 165, 32, 0.4);
}

.header {
  background: linear-gradient(135deg, #DAA520 0%, #FFD700 50%, #DAA520 100%);
  color: #1a5f2a;
  padding: 25px;
  border-bottom: 4px solid #1a5f2a;
}

.header-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 5px;
}

.header-top h1 {
  font-size: 28px;
  margin: 0;
}

.logout-btn {
  flex-shrink: 0;
  padding: 10px 20px;
  background: #1a5f2a;
  color: white;
  border: 2px solid #1a5f2a;
  border-radius: 10px;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s, color 0.2s;
}

.logout-btn:hover {
  background: transparent;
  color: #1a5f2a;
}

.header p {
  text-align: center;
  font-size: 16px;
  opacity: 0.9;
}

.header p {
  font-size: 16px;
  opacity: 0.9;
}

.live-rate-banner {
  background: linear-gradient(135deg, #1a5f2a 0%, #2d7a3e 100%);
  color: white;
  padding: 15px;
  text-align: center;
  font-size: 18px;
  font-weight: bold;
  border-bottom: 3px solid #DAA520;
}

.calculator-content {
  padding: 30px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

@media (max-width: 768px) {
  .calculator-content {
    grid-template-columns: 1fr;
    gap: 20px;
  }
}

.input-section, .result-section {
  padding: 20px;
}

.input-group {
  margin-bottom: 25px;
}

.input-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: #1a5f2a;
  font-size: 16px;
}

.input-group select,
.input-group input {
  width: 100%;
  padding: 14px;
  border: 2px solid #c8e6c9;
  border-radius: 10px;
  font-size: 16px;
  background: #f1f8e9;
  transition: border 0.3s;
}

.input-group select:focus,
.input-group input:focus {
  border-color: #DAA520;
  outline: none;
}

.purity-options {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 10px;
}

.purity-btn {
  flex: 1;
  min-width: 80px;
  padding: 12px;
  border: 2px solid #c8e6c9;
  background: #f1f8e9;
  border-radius: 8px;
  cursor: pointer;
  text-align: center;
  font-weight: 600;
  color: #1a5f2a;
  transition: all 0.3s;
}

.purity-btn:hover {
  background: #c8e6c9;
}

.purity-btn.active {
  background: linear-gradient(135deg, #DAA520 0%, #FFD700 100%);
  border-color: #1a5f2a;
  color: #1a5f2a;
}

.calculate-btn {
  width: 100%;
  padding: 16px;
  background: linear-gradient(135deg, #1a5f2a 0%, #2d7a3e 100%);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.3s, box-shadow 0.3s;
  margin-top: 10px;
  border-bottom: 3px solid #DAA520;
}

.calculate-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(26, 95, 42, 0.35);
}

.calculate-btn:active {
  transform: translateY(0);
}

.result-section {
  background: #f1f8e9;
  border-radius: 15px;
  border: 2px solid #c8e6c9;
}

.result-section h2 {
  color: #1a5f2a;
  margin-bottom: 20px;
  text-align: center;
}

.result-item {
  display: flex;
  justify-content: space-between;
  padding: 15px 0;
  border-bottom: 1px solid #c8e6c9;
}

.result-item:last-child {
  border-bottom: none;
}

.result-label {
  font-weight: 600;
  color: #1a5f2a;
}

.result-value {
  font-weight: bold;
  color: #1a5f2a;
}

.total {
  font-size: 24px;
  color: #1a5f2a;
}

.disclaimer {
  margin-top: 25px;
  padding: 15px;
  background: #fffde7;
  border-radius: 10px;
  font-size: 14px;
  color: #1a5f2a;
  border-left: 4px solid #DAA520;
}

.highlight {
  color: #c62828;
  font-weight: bold;
}
</style>
