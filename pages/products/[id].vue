<template>
    <div>

        <ProductDetails
            v-if="product"
            :product="product"
        />

        <NuxtLink
            to="/products"
            class="btn inline-block mt-5"
        >
            Back to products
        </NuxtLink>

    </div>
</template>

<script setup>
definePageMeta({
    layout: 'product',
    key: route => route.path
})

const { id } = useRoute().params

const uri = 'https://fakestoreapi.com/products/' + id

const {
    data: product,
    error
} = await useFetch(uri, {
    key: 'product-' + id
})

if (error.value) {
    throw createError({
        statusCode: error.value.statusCode || 500,
        statusMessage: 'Unable to load product',
        fatal: true
    })
}

if (!product.value || !product.value.id) {
    throw createError({
        statusCode: 404,
        statusMessage: 'Product does not exist',
        fatal: true
    })
}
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