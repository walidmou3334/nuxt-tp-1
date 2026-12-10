<template>
    <div>

        <h2>Our Products</h2>

        <p v-if="pending">
            Loading products...
        </p>

        <div v-else-if="error" class="text-red-500">
            <p>Unable to load products.</p>

            <button class="btn" @click="refresh()">
                Try again
            </button>
        </div>

        <div
            v-else
            class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-5"
        >

            <div
                v-for="product in products"
                :key="product.id"
            >
                <ProductCard :product="product" />
            </div>

        </div>

    </div>
</template>

<script setup>
definePageMeta({
    layout: 'product'
})

const {
    data: products,
    pending,
    error,
    refresh
} = await useFetch(
    'https://fakestoreapi.com/products',
    {
        server: false,
        default: () => []
    }
)
</script>

<style scoped>
p {
    margin: 20px 0;
}

h2 {
    margin-bottom: 20px;
    font-size: 32px;
}
</style>