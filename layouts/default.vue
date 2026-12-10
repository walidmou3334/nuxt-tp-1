<template>
    <div class="min-h-screen flex flex-col">

        <header class="bg-white shadow-sm">
            <nav class="container mx-auto px-6 py-5
                        flex flex-wrap items-center justify-between gap-4">

                <NuxtLink to="/" class="flex items-center gap-2">

                

                    <span class="text-xl font-bold">
                        Nuxt<span class="text-[#12b488]">Store</span>
                    </span>

                </NuxtLink>

                <ul class="flex items-center gap-6">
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

            </nav>
        </header>

        <main class="container mx-auto p-6 flex-1">
            <slot />
        </main>

        <footer class="bg-white border-t py-6 mt-10">
            <p class="text-center text-sm text-gray-500">
                Nuxt Store — ENSA Safi
            </p>
        </footer>

    </div>
</template>