<template>
    <div class="min-h-screen flex flex-col">

        <header class="bg-white shadow-sm">
            <nav class="container mx-auto px-6 py-5
                        flex items-center justify-between">

                <NuxtLink to="/" class="text-xl font-bold">
                    Nuxt<span class="text-[#12b488]">Store</span>
                </NuxtLink>

                <NuxtLink to="/products" class="nav-link">
                    Products
                </NuxtLink>

            </nav>
        </header>

        <main class="container mx-auto p-6 flex-1">

            <div class="flex gap-2 text-sm text-gray-500 mb-6">
                <NuxtLink to="/">Home</NuxtLink>
                <span>/</span>
                <NuxtLink to="/products" class="text-[#12b488]">
                    Products
                </NuxtLink>
            </div>

            <slot />

        </main>

        <footer class="bg-white border-t py-6 mt-10">

            <ul class="flex justify-center gap-6">
                <li>
                    <NuxtLink to="/" class="nav-link">
                        Home
                    </NuxtLink>
                </li>

                <li>
                    <NuxtLink to="/about" class="nav-link">
                        About
                    </NuxtLink>
                </li>

                <li>
                    <NuxtLink to="/products" class="nav-link">
                        Products
                    </NuxtLink>
                </li>
            </ul>

            <p class="text-center text-sm text-gray-400 mt-4">
                Nuxt Store — ENSA Safi
            </p>

        </footer>

    </div>
</template>