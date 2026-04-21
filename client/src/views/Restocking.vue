<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your budget and place an order for recommended items based on demand forecasts.</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Budget Card -->
      <div class="card budget-card">
        <label class="budget-label">Available Budget</label>
        <div class="budget-amount">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
        <div class="slider-wrapper">
          <input
            type="range"
            class="budget-slider"
            v-model.number="budget"
            min="0"
            max="500000"
            step="5000"
          />
          <div class="slider-ticks">
            <span>$0</span>
            <span>$100k</span>
            <span>$200k</span>
            <span>$300k</span>
            <span>$400k</span>
            <span>$500k</span>
          </div>
        </div>
        <div class="budget-pills">
          <span class="budget-pill">Total cost: {{ currencySymbol }}{{ totalCost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</span>
          <span class="budget-pill" :class="{ 'over-budget': remaining < 0 }">
            Remaining: {{ currencySymbol }}{{ remaining.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}
          </span>
        </div>
      </div>

      <!-- Recommendations Table Card -->
      <div class="card">
        <div class="card-header">
          <div>
            <h3 class="card-title">Recommended Items</h3>
            <p class="card-subtitle">(sorted by demand trend — increasing first)</p>
          </div>
        </div>
        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item</th>
                <th>Trend</th>
                <th>Rec. Qty</th>
                <th>Unit Cost</th>
                <th>Est. Cost</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="rec in sortedRecs"
                :key="rec.item_sku"
                :class="{ 'over-budget-row': !isItemSelected(rec.item_sku) }"
              >
                <td><strong>{{ rec.item_sku }}</strong></td>
                <td>{{ rec.item_name }}</td>
                <td><span :class="['badge', rec.trend]">{{ rec.trend }}</span></td>
                <td>{{ getDisplayQty(rec) }}</td>
                <td>{{ currencySymbol }}{{ rec.unit_cost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</td>
                <td>{{ currencySymbol }}{{ getDisplayCost(rec).toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</td>
                <td>
                  <span v-if="isItemSelected(rec.item_sku)" class="badge success">Included</span>
                  <span v-else class="badge" style="background: #e2e8f0; color: #64748b;">Over Budget</span>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Order Summary Card -->
      <div class="card order-summary-card" v-if="selectedItems.length > 0">
        <div class="card-header">
          <h3 class="card-title">Order Summary</h3>
        </div>
        <div class="order-summary-body">
          <p class="order-summary-text">
            {{ selectedItems.length }} item{{ selectedItems.length !== 1 ? 's' : '' }} |
            Total: {{ currencySymbol }}{{ totalCost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }} |
            Expected delivery: 7 days from today
          </p>

          <div v-if="orderSuccess" class="success-banner">
            Order placed successfully! Order <strong>{{ placedOrderNumber }}</strong> has been submitted.
            <router-link to="/orders" class="orders-link">View it in the Orders tab.</router-link>
          </div>

          <div v-if="placeError" class="error">{{ placeError }}</div>

          <button
            class="place-order-btn"
            :disabled="placing || orderSuccess"
            @click="placeOrder"
          >
            <span v-if="placing">Placing Order...</span>
            <span v-else>Place Order</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { currentCurrency } = useI18n()
    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    const recommendations = ref([])
    const loading = ref(false)
    const error = ref(null)

    const budget = ref(50000)
    const placing = ref(false)
    const placeError = ref(null)
    const orderSuccess = ref(false)
    const placedOrderNumber = ref(null)

    const TREND_ORDER = { increasing: 0, stable: 1, decreasing: 2 }

    const sortedRecs = computed(() =>
      [...recommendations.value].sort((a, b) => TREND_ORDER[a.trend] - TREND_ORDER[b.trend])
    )

    const selectedItems = computed(() => {
      let remaining = budget.value
      const selected = []
      for (const item of sortedRecs.value) {
        if (remaining <= 0) break
        if (item.estimated_cost <= remaining) {
          selected.push({ ...item, selectedQty: item.recommended_quantity, selectedCost: item.estimated_cost })
          remaining -= item.estimated_cost
        } else if (remaining >= item.unit_cost) {
          const qty = Math.floor(remaining / item.unit_cost)
          selected.push({ ...item, selectedQty: qty, selectedCost: Math.round(qty * item.unit_cost * 100) / 100 })
          remaining -= qty * item.unit_cost
        }
      }
      return selected
    })

    const totalCost = computed(() => selectedItems.value.reduce((s, i) => s + i.selectedCost, 0))
    const remaining = computed(() => budget.value - totalCost.value)

    const isItemSelected = (sku) => selectedItems.value.some(i => i.item_sku === sku)

    const getDisplayQty = (rec) => {
      const selected = selectedItems.value.find(i => i.item_sku === rec.item_sku)
      return selected ? selected.selectedQty : rec.recommended_quantity
    }

    const getDisplayCost = (rec) => {
      const selected = selectedItems.value.find(i => i.item_sku === rec.item_sku)
      return selected ? selected.selectedCost : rec.estimated_cost
    }

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        recommendations.value = await api.getRestockingRecommendations()
      } catch (err) {
        error.value = 'Failed to load restocking recommendations'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      placing.value = true
      placeError.value = null
      try {
        const payload = {
          items: selectedItems.value.map(i => ({
            sku: i.item_sku,
            name: i.item_name,
            quantity: i.selectedQty,
            unit_price: i.unit_cost
          })),
          total_value: totalCost.value
        }
        const result = await api.submitRestockingOrder(payload)
        placedOrderNumber.value = result.order_number
        orderSuccess.value = true
      } catch (err) {
        placeError.value = 'Failed to place order: ' + err.message
      } finally {
        placing.value = false
      }
    }

    onMounted(() => loadRecommendations())

    return {
      currencySymbol,
      recommendations,
      loading,
      error,
      budget,
      sortedRecs,
      selectedItems,
      totalCost,
      remaining,
      isItemSelected,
      getDisplayQty,
      getDisplayCost,
      placing,
      placeError,
      orderSuccess,
      placedOrderNumber,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

.budget-card {
  margin-bottom: 1.25rem;
}

.budget-label {
  display: block;
  font-size: 0.875rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.5rem;
}

.budget-amount {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  margin-bottom: 1rem;
}

.slider-wrapper {
  padding: 0.5rem 0 0.25rem;
}

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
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
  box-shadow: 0 1px 8px rgba(37, 99, 235, 0.6);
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

.budget-slider::-webkit-slider-runnable-track {
  background: linear-gradient(to right, #2563eb var(--progress, 0%), #e2e8f0 var(--progress, 0%));
  height: 6px;
  border-radius: 3px;
}

.slider-ticks {
  display: flex;
  justify-content: space-between;
  margin-top: 0.5rem;
  font-size: 0.75rem;
  color: #94a3b8;
  font-weight: 500;
}

.budget-pills {
  display: flex;
  gap: 0.75rem;
  margin-top: 1rem;
  flex-wrap: wrap;
}

.budget-pill {
  padding: 0.375rem 0.875rem;
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 500;
  color: #475569;
}

.budget-pill.over-budget {
  background: #fef2f2;
  border-color: #fecaca;
  color: #dc2626;
}

.card-subtitle {
  font-size: 0.813rem;
  color: #64748b;
  margin-top: 0.25rem;
  font-weight: 400;
}

.over-budget-row {
  opacity: 0.45;
}

.order-summary-card {
  border: 1px solid #e2e8f0;
}

.order-summary-body {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.order-summary-text {
  font-size: 0.938rem;
  color: #334155;
}

.place-order-btn {
  width: 100%;
  padding: 0.875rem;
  background: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s ease, opacity 0.15s ease;
  letter-spacing: 0.01em;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.65;
  cursor: not-allowed;
}

.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  color: #065f46;
  padding: 0.875rem 1rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 500;
}

.orders-link {
  color: #065f46;
  font-weight: 700;
  text-decoration: underline;
  margin-left: 0.25rem;
}

.orders-link:hover {
  color: #047857;
}
</style>
