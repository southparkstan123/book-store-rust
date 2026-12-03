<template>
    <div>
        <div v-if="!rendering"
            className="absolute inset-0 bg-cover bg-top bg-no-repeat opacity-20"
            :style="{ backgroundImage: `url(${sky})` }"
        ></div>
        <canvas v-else :ref="'canvas'" aria-hidden className="pointer-events-none absolute inset-0 size-full" />
    </div>
</template>

<script setup lang="ts">
import { ref, watchEffect } from 'vue';
import sky from '../../images/sky.webp';

const canvas = ref<HTMLCanvasElement | null>(null);
const rendering = ref<boolean>(true);

watchEffect(() => {
    let stop: (() => void) | undefined;
        let cancelled = false;

        import('./terrain')
            .then(({ renderTerrain }) => renderTerrain(canvas.value!))
            .then((dispose) => {
                if (cancelled) return dispose();
                stop = dispose;
                rendering.value = true;
            })
            .catch(() => undefined);

        return () => {
            cancelled = true;
            stop?.();
        };
});

</script>

<style lang="scss"></style>