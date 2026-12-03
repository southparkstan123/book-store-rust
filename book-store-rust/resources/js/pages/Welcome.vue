<template>
    <div className="relative flex min-h-screen flex-col items-center justify-center overflow-hidden bg-white text-[#706f6c]">
        <Terrain />
        <footer className="absolute inset-x-0 bottom-6 flex items-center justify-center gap-4">
            <img
                :src="laravel"
                alt="Laravel"
                className="h-6 w-auto opacity-65"
            />
            <a
                href="https://laravel.com/rust/docs"
                target="_blank"
                className="font-medium text-zinc-450 underline decoration-zinc-500/30 underline-offset-4 transition hover:decoration-zinc-500 text-[11px]"
            >
                Documentation
            </a>
            <img
                :src="vue"
                alt="Vue"
                className="h-6 w-auto opacity-65"
            />
            <a
                href="https://vuejs.org/"
                target="_blank"
                className="font-medium text-zinc-450 underline decoration-zinc-500/30 underline-offset-4 transition hover:decoration-zinc-500 text-[11px]"
            >
                Documentation
            </a>
            <img
                :src="rust"
                alt="Vue"
                className="h-6 w-auto opacity-65"
            />
            <a
                href="https://rust-lang.org/"
                target="_blank"
                className="font-medium text-zinc-450 underline decoration-zinc-500/30 underline-offset-4 transition hover:decoration-zinc-500 text-[11px]"
            >
                Documentation
            </a>
        </footer>
    </div>
</template>

<script setup lang="ts">
import Terrain from '@/welcome/terrain.vue';
import laravel from '../../images/laravel.svg';
import vue from '../../images/Vue.js_Logo_2.svg.webp';
import rust from '../../images/Rust_logo.svg.webp';
</script>

<style></style>
