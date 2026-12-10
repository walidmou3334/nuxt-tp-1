<template>
    <div class="space-y-8">

        <section class="bg-[#e7f8f2] rounded-2xl p-10">

            <p class="text-[#12b488] font-semibold mb-3">
                ABOUT OUR STORE
            </p>

            <h1 class="text-4xl font-bold">
                About Nuxt Store
            </h1>

            <p class="text-gray-600 mt-5 max-w-2xl leading-relaxed">
                Nuxt Store is an e-commerce catalogue developed
                using Nuxt 3 and Tailwind CSS.
            </p>

        </section>

        <div class="grid md:grid-cols-2 gap-6">

            <article class="card">

                <h2 class="text-2xl font-bold mb-4">
                    Our Project
                </h2>

                <p class="text-gray-600 leading-relaxed">
                    This application was developed as part of
                    the Specialized Platform Development course
                    at ENSA Safi.
                </p>

            </article>

            <article class="card">

                <h2 class="text-2xl font-bold mb-4">
                    Technologies
                </h2>

                <p class="text-gray-600 leading-relaxed">
                    Our application uses Nuxt 3, Vue.js,
                    Tailwind CSS and Fake Store API.
                </p>

                <div class="flex flex-wrap gap-2 mt-5">

                    <span
                        v-for="tech in technologies"
                        :key="tech"
                        class="bg-[#e7f8f2] text-[#12b488]
                               rounded-md px-3 py-2 text-sm"
                    >
                        {{ tech }}
                    </span>

                </div>

            </article>

        </div>

        <NuxtLink to="/products" class="btn">
            Discover our products →
        </NuxtLink>

    </div>
</template>

<script setup>
const technologies = [
    'Nuxt 3',
    'Vue.js',
    'Tailwind CSS',
    'Fake Store API'
]
</script>