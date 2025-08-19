<template>
    <div class="main-container py-6">

        <h3 class="text-center text-3xl mt-3">Download Our App: Shop Anytime, Anywhere!</h3>

        <div class="flex justify-center gap-5 mt-8 flex-wrap">
            <button class="border-none w-56 h-16 py-1.5 px-2 bg-primary-700 hover:bg-primary-800 transition-all rounded-lg" @click="playStore">
                <img :src="'/assets/icons/playstoreFooter.svg'" alt="play-store" class="w-full h-full object-fill"
                    loading="lazy" />
            </button>
            <button class="border-none w-56 h-16 py-1.5 px-2 bg-primary-700 hover:bg-primary-800 transition-all rounded-lg" @click="appStore">
                <img :src="'/assets/icons/appstoreFooter.svg'" alt="app-store" class="w-full h-full object-fill"
                    loading="lazy" />
            </button>
        </div>
    </div>
</template>

<script setup>
import { useMaster } from "../stores/MasterStore";
const master = useMaster();

const appStore = () => {
    if (master.appStoreLink) {
        window.open(master.appStoreLink, '_blank');
    }
}

const playStore = () => {
    if (master.playStoreLink) {
        window.open(master.playStoreLink, '_blank');
    }
}

</script>

<style lang="scss" scoped></style>
