<script setup lang="ts">
const navigateTo = (selector: string) => {
    const target = document.querySelector(selector)

    if (target) {
        target.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }
}
</script>

<template>
    <footer class="px-5 max-w-3xl mx-auto py-10">
        <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-6">
            <div>
                <p class="logo-mark text-base">masmuf<span style="opacity: 0.35">.id</span></p>
                <p class="text-xs text-gray-500 mt-1.5">Mufid Febrianto - IT Professional</p>
            </div>

            <div class="flex gap-5 text-xs text-gray-500">
                <a href="#services" class="hover:text-black transition-colors" @click.prevent="navigateTo('#services')">Layanan</a>
                <a href="#blog" class="hover:text-black transition-colors" @click.prevent="navigateTo('#blog')">Blog</a>
                <a href="#store" class="hover:text-black transition-colors" @click.prevent="navigateTo('#store')">Toko</a>
                <a href="#consult" class="hover:text-black transition-colors" @click.prevent="navigateTo('#consult')">Kontak</a>
            </div>
        </div>

        <hr class="border-gray-200 my-7">
        <p class="text-xs text-gray-400">(c) 2026 masmuf.id - Dibuat di Jakarta</p>
    </footer>
</template>