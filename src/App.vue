<script setup>
import {ref} from 'vue';
import GroceriesTable from './components/GroceriesTable.vue';

const items = ref([
    {name: 'apple', price: 0.79, quantity: 0},
    {name: 'banana', price: 0.39, quantity: 0},
    {name: 'orange', price: 0.99, quantity: 0},
    {name: 'chocolate bar', price: 2.99, quantity: 0},
    {name: 'gameboy', price: 129.99, quantity: 0},
]);
</script>

<template>
    <h1>Parent Component</h1>
    <br />
    <div>
        <h1>Child Components</h1>
        <div>
            <h2>GroceriesTable:</h2>
            <GroceriesTable v-model:items="items" />
        </div>
    </div>
</template>
