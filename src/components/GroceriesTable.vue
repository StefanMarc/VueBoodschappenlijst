<script setup>
import {computed} from 'vue';

const props = defineProps({
    items: {type: Array, default: () => []},
});

const total = computed(() => props.items.reduce((s, it) => s + (Number(it.quantity) || 0) * Number(it.price || 0), 0));
</script>

<template>
    <div class="shopping-list">
        <table>
            <thead>
                <tr>
                    <th>Product</th>
                    <th>Price</th>
                    <th>Quantity</th>
                    <th>Subtotal</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="item in props.items" :key="item.name">
                    <td>{{ item.name }}</td>
                    <td>{{ Number(item.price).toFixed(2) }}</td>
                    <td>
                        <input type="number" min="0" v-model.number="item.quantity" />
                    </td>
                    <td>{{ (Number(item.quantity) * Number(item.price)).toFixed(2) }}</td>
                </tr>
            </tbody>

            <tfoot>
                <tr class="total">
                    <td colspan="4">
                        <strong>Total:</strong>
                        {{ total.toFixed(2) }}
                    </td>
                </tr>
            </tfoot>
        </table>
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
