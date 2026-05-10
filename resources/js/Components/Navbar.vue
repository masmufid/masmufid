<script setup lang="ts">
import { ref } from 'vue'

const menuOpen = ref(false)

const navigateTo = (selector: string) => {
    const target = document.querySelector(selector)

    if (target) {
        target.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }

    menuOpen.value = false
}
</script>

<template>
    <nav>
        <div class="max-w-3xl mx-auto px-5 h-14 flex items-center justify-between">
            <a href="#top" class="logo-mark" @click.prevent="navigateTo('#top')">
                masmuf<span>.id</span>
            </a>

            <div class="hidden sm:flex items-center gap-6 text-sm font-medium text-gray-500">
                <a href="#services" class="hover:text-black transition-colors" @click.prevent="navigateTo('#services')">Layanan</a>
                <a href="#blog" class="hover:text-black transition-colors" @click.prevent="navigateTo('#blog')">Blog</a>
                <a href="#store" class="hover:text-black transition-colors" @click.prevent="navigateTo('#store')">Toko</a>
                <a href="#consult" class="hover:text-black transition-colors" @click.prevent="navigateTo('#consult')">Konsultasi</a>
            </div>

            <button class="sm:hidden w-8 h-8 flex flex-col justify-center gap-1.5" aria-label="Menu" @click="menuOpen = !menuOpen">
                <span class="menu-bar" :class="{ 'open-top': menuOpen }" />
                <span class="menu-bar" :class="{ 'open-mid': menuOpen }" />
                <span class="menu-bar" :class="{ 'open-bottom': menuOpen }" />
            </button>
        </div>
    </nav>

    <div id="mobile-menu" :class="{ open: menuOpen }">
        <a href="#services" @click.prevent="navigateTo('#services')">Layanan IT</a>
        <a href="#blog" @click.prevent="navigateTo('#blog')">Blog dan Artikel</a>
        <a href="#store" @click.prevent="navigateTo('#store')">Toko Digital</a>
        <a href="#consult" @click.prevent="navigateTo('#consult')">Konsultasi</a>
        <a href="#about" @click.prevent="navigateTo('#about')">Tentang Saya</a>
    </div>
</template>