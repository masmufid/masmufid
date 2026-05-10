<script setup lang="ts">

import Navbar from '@/Components/Navbar.vue'
import Footer from '@/Components/Footer.vue'

</script>

<template>

    <div class="home-page min-h-screen bg-white text-black">

        <Navbar />

        <main class="pt-0">

            <slot />

        </main>

        <Footer />

    </div>

</template>