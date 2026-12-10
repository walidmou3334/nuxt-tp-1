<template>
    <div class="card flex flex-col">

        <div class="overflow-hidden">

            <img
                :src="product.image"
                :alt="product.title"
                class="thumb hover:scale-105 transition-transform duration-300"
                loading="lazy"
            />

        </div>

        <p class="text-xs text-gray-400 capitalize mt-5">
            {{ product.category }}
        </p>

        <h3 class="font-semibold text-slate-700
                   mt-2 mb-4 line-clamp-2 min-h-[48px]">
            {{ product.title }}
        </h3>

        <div class="mt-auto">

            <p class="text-2xl font-bold text-[#12b488] mb-4">
                ${{ product.price }}
            </p>

            <NuxtLink
                :to="`/products/${product.id}`"
                class="btn block text-center w-full"
            >
                View details
            </NuxtLink>

        </div>

    </div>
</template>

<script setup>
const { product } = defineProps(['product'])
</script>

<style scoped>
.thumb {
    width: 100%;
    height: 180px;
    object-fit: contain;
    margin: 0 auto;
}
</style>