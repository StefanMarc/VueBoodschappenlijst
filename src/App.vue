<script setup>
import { ref, reactive, computed } from 'vue';

function createItem(name, price) {
  const quantity = ref(0);

  return reactive({
    name,
    price,
    quantity,
    get subtotal() {
      const qty = Number(this.quantity);
      return qty > 0 ? qty * this.price : 0;
    },
  });
}

const items = reactive([
  createItem('apple', 0.79),
  createItem('banana', 0.39),
  createItem('orange', 0.99),
  createItem('chocolate bar', 2.99)
]);

const total = computed(() => {
    let count = 0;
    for(const item of items) {
        count += Number(item.subtotal);
    }
    return count;
})
</script>

<template>
  <div class="shopping-list">
    <table>
      <thead>
        <tr>
          <th>Product</th>
          <th>Quantity</th>
          <th>Subtotal</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in items" :key="item.name">
          <td>{{ item.name }}</td>
          <td>
            <input v-model.number="item.quantity" type="number" min="0">
          </td>
          <td>{{ item.subtotal.toFixed(2) }}</td>
        </tr>
      </tbody>
    </table>

    <p class="total"><strong>Total:</strong> {{ total.toFixed(2) }}</p>
  </div>
</template>

<style scoped>
.shopping-list {
  font-family: 'Courier New', Courier, monospace;
  max-width: 480px;
  margin: 2rem auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  border: 1px solid #ccc;
  padding: 0.6rem;
  text-align: left;
}

input {
  width: 80px;
  padding: 0.3rem;
}

.total {
  margin-top: 1rem;
  font-weight: bold;
}
</style>
