<template>
    <div class="space-y-10">

        <section class="bg-[#e7f8f2] rounded-2xl
                        px-8 py-16 md:px-16 md:py-24">

            <p class="text-[#12b488] font-semibold
                      text-sm tracking-widest mb-4">
                WELCOME TO NUXT STORE
            </p>

            <h1 class="text-4xl md:text-6xl font-bold
                       max-w-2xl leading-tight">

                Discover your favorite

                <span class="text-[#12b488]">
                    products.
                </span>

            </h1>

            <p class="text-gray-600 text-lg mt-6 max-w-xl">
                Explore our collection of fashion, electronics
                and jewellery in one place.
            </p>

            <NuxtLink to="/products" class="btn mt-8">
                Explore Products →
            </NuxtLink>

        </section>

        <section>

            <h2 class="section-title">
                Our Collections
            </h2>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-5">

                <div class="card text-center py-8">

                

                    <h3 class="text-xl font-bold mt-5">
                        Fashion
                    </h3>

                    <p class="text-gray-500 mt-3">
                        Discover clothing and accessories.
                    </p>

                </div>

                <div class="card text-center py-8">

                    

                    <h3 class="text-xl font-bold mt-5">
                        Electronics
                    </h3>

                    <p class="text-gray-500 mt-3">
                        Explore our technology products.
                    </p>

                </div>

                <div class="card text-center py-8">

                

                    <h3 class="text-xl font-bold mt-5">
                        Jewellery
                    </h3>

                    <p class="text-gray-500 mt-3">
                        Find elegant jewellery.
                    </p>

                </div>

            </div>

        </section>

    </div>
</template>