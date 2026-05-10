<script setup lang="ts">
import { onBeforeUnmount, onMounted } from 'vue'

import AboutSection from '@/Components/Home/AboutSection.vue'
import BlogSection from '@/Components/Home/BlogSection.vue'
import ConsultSection from '@/Components/Home/ConsultSection.vue'
import HeroSection from '@/Components/Home/HeroSection.vue'
import ServicesSection from '@/Components/Home/ServicesSection.vue'
import StoreSection from '@/Components/Home/StoreSection.vue'
import MainLayout from '@/Layouts/MainLayout.vue'

let observer: IntersectionObserver | null = null

onMounted(() => {
    const fadeElements = Array.from(document.querySelectorAll('.fade-up'))

    observer = new IntersectionObserver(
        (entries) => {
            entries.forEach((entry) => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible')
                    observer?.unobserve(entry.target)
                }
            })
        },
        { threshold: 0.12 },
    )

    fadeElements.forEach((element) => observer?.observe(element))
})

onBeforeUnmount(() => {
    observer?.disconnect()
    observer = null
})
</script>

<template>
    <MainLayout>
        <HeroSection />
        <AboutSection />
        <ServicesSection />
        <BlogSection />
        <StoreSection />
        <ConsultSection />
    </MainLayout>
</template>