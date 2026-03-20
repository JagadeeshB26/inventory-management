<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Recommendations</h2>
      <p>Set your available budget and review AI-driven restock suggestions based on demand trends.</p>
    </div>

    <!-- Success banner -->
    <div v-if="successMessage" class="success-banner">
      {{ successMessage }}
    </div>

    <!-- Budget slider card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Available Budget</h3>
        <span class="budget-value">{{ formatCurrency(budget) }}</span>
      </div>

      <div class="slider-row">
        <span class="slider-bound">$0</span>
        <input
          type="range"
          class="budget-slider"
          min="0"
          max="50000"
          step="500"
          v-model.number="budget"
        />
        <span class="slider-bound">$50,000</span>
      </div>

      <!-- Budget summary bar -->
      <div class="budget-summary">
        <div class="budget-summary-labels">
          <span class="budget-used-label">
            Total Cost: <strong>{{ formatCurrency(totalCost) }}</strong> of <strong>{{ formatCurrency(budget) }}</strong> budget used
            (<strong>{{ budgetUsedPercent }}%</strong>)
          </span>
          <span class="budget-remaining-label">
            Remaining: <strong>{{ formatCurrency(remainingBudget) }}</strong>
          </span>
        </div>
        <div class="progress-track">
          <div
            class="progress-fill"
            :style="{ width: Math.min(budgetUsedPercent, 100) + '%' }"
            :class="{ 'progress-over': budgetUsedPercent > 100 }"
          ></div>
        </div>
      </div>
    </div>

    <!-- Recommendations table card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">Recommended Items</h3>
        <button
          class="place-order-btn"
          :disabled="recommendations.length === 0 || placing"
          @click="placeOrder"
        >
          {{ placing ? 'Placing Order...' : 'Place Order' }}
        </button>
      </div>

      <div v-if="loading" class="loading">Loading recommendations...</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <div v-else-if="recommendations.length === 0" class="empty-state">
        No recommendations available for the current budget.
      </div>
      <div v-else class="table-container">
        <table>
          <thead>
            <tr>
              <th>SKU</th>
              <th>Item Name</th>
              <th>Category</th>
              <th>Warehouse</th>
              <th>Trend</th>
              <th>Qty to Restock</th>
              <th>Unit Cost</th>
              <th>Total Cost</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in recommendations" :key="item.sku">
              <td><strong>{{ item.sku }}</strong></td>
              <td>{{ item.name }}</td>
              <td>{{ item.category }}</td>
              <td>{{ item.warehouse }}</td>
              <td>
                <span :class="['badge', item.trend]">{{ item.trend }}</span>
              </td>
              <td>{{ item.quantity }}</td>
              <td>{{ formatCurrency(item.unit_cost) }}</td>
              <td><strong>{{ formatCurrency(item.total_cost) }}</strong></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(10000)
    const recommendations = ref([])
    const totalCost = ref(0)
    const remainingBudget = ref(0)
    const loading = ref(false)
    const error = ref(null)
    const placing = ref(false)
    const successMessage = ref(null)

    let debounceTimer = null

    const budgetUsedPercent = computed(() => {
      if (budget.value === 0) return 0
      return Math.round((totalCost.value / budget.value) * 100)
    })

    const formatCurrency = (value) => {
      if (value == null) return '$0'
      return value.toLocaleString('en-US', { style: 'currency', currency: 'USD', maximumFractionDigits: 0 })
    }

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        const data = await api.getRestockingRecommendations(budget.value)
        recommendations.value = data.items || []
        totalCost.value = data.total_cost || 0
        remainingBudget.value = data.remaining_budget != null ? data.remaining_budget : budget.value - totalCost.value
      } catch (err) {
        error.value = 'Failed to load restocking recommendations.'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (recommendations.value.length === 0 || placing.value) return
      placing.value = true
      error.value = null
      try {
        const items = recommendations.value.map(item => ({
          sku: item.sku,
          name: item.name,
          quantity: item.quantity,
          unit_cost: item.unit_cost,
          total_cost: item.total_cost
        }))
        const result = await api.placeRestockingOrder({ items, total_cost: totalCost.value })
        const orderNumber = result.order_number || 'RST-' + Date.now().toString().slice(-4)
        successMessage.value = `Restocking order ${orderNumber} placed successfully. Expected delivery in 7 days.`
        setTimeout(() => {
          successMessage.value = null
        }, 4000)
      } catch (err) {
        error.value = 'Failed to place restocking order.'
        console.error(err)
      } finally {
        placing.value = false
      }
    }

    watch(budget, () => {
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(() => {
        loadRecommendations()
      }, 400)
    })

    onMounted(() => {
      loadRecommendations()
    })

    return {
      budget,
      recommendations,
      totalCost,
      remainingBudget,
      budgetUsedPercent,
      loading,
      error,
      placing,
      successMessage,
      formatCurrency,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

/* Success banner */
.success-banner {
  background: #d1fae5;
  color: #065f46;
  border: 1px solid #6ee7b7;
  border-radius: 8px;
  padding: 0.875rem 1.25rem;
  margin-bottom: 1.25rem;
  font-size: 0.938rem;
  font-weight: 500;
}

/* Budget value in card header */
.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

/* Slider row */
.slider-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.25rem;
}

.slider-bound {
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 500;
  white-space: nowrap;
  flex-shrink: 0;
}

.budget-slider {
  flex: 1;
  -webkit-appearance: none;
  appearance: none;
  height: 6px;
  border-radius: 4px;
  background: #e2e8f0;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid #ffffff;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: box-shadow 0.15s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 2px 8px rgba(37, 99, 235, 0.5);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid #ffffff;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

/* Budget summary */
.budget-summary {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.budget-summary-labels {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  font-size: 0.875rem;
  color: #64748b;
}

.budget-remaining-label {
  color: #475569;
}

.progress-track {
  width: 100%;
  height: 8px;
  background: #e2e8f0;
  border-radius: 9999px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: #2563eb;
  border-radius: 9999px;
  transition: width 0.3s ease;
}

.progress-fill.progress-over {
  background: #dc2626;
}

/* Place order button */
.place-order-btn {
  background: #2563eb;
  color: #ffffff;
  border: none;
  padding: 0.625rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.938rem;
  cursor: pointer;
  transition: background 0.2s ease, opacity 0.2s ease;
  font-family: inherit;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
  opacity: 0.7;
}

/* Empty state */
.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}
</style>
