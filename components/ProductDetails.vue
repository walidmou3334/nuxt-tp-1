<template>
    <div class="card">

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">

            <div class="flex items-center justify-center p-8">

                <img
                    :src="product.image"
                    :alt="product.title"
                    class="product-image"
                />

            </div>

            <div class="p-5">

                <span class="bg-[#e7f8f2] text-[#12b488]
                             px-3 py-2 rounded-md text-sm capitalize">
                    {{ product.category }}
                </span>

                <h2 class="text-3xl font-bold my-6">
                    {{ product.title }}
                </h2>

                <p class="text-3xl font-bold text-[#12b488] my-6">
                    ${{ product.price }}
                </p>

                <h3 class="font-bold text-lg border-b pb-4 mb-4">
                    Product Description
                </h3>

                <p class="text-gray-600 leading-relaxed">
                    {{ product.description }}
                </p>

                <div
                    v-if="product.rating"
                    class="bg-gray-50 rounded-lg p-4 mt-6"
                >
                    <p class="font-semibold">
                        Rating: {{ product.rating.rate }} / 5
                    </p>

                    <p class="text-sm text-gray-500 mt-1">
                        {{ product.rating.count }} ratings
                    </p>
                </div>

            </div>

        </div>

    </div>
</template>

<script setup>
const { product } = defineProps(['product'])
</script>

<style scoped>
.product-image {
    width: 100%;
    max-width: 350px;
    max-height: 400px;
    object-fit: contain;
}
</style>