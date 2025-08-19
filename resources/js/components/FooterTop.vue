<template>
    <div class="main-container pt-8 pb-6 sm:pt-14 sm:pb-10 bg-primary-950 text-white">

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-6">

            <!--===== About Us (col-1) =====-->
            <div>
                <div>
                    <img :src="master.footerLogo" class="h-10" loading="lazy" />
                </div>
                <div class="mt-6 max-w-[328px]">

                    <div>
                        <div class="text-white text-base font-bold leading-9">
                            {{ $t('You Build, We Deliver') }}
                        </div>
                    </div>

                    <div class="text-white text-sm font-normal leading-normal">
                        {{ master.footerDescription }}
                    </div>
                </div>

                <div class="flex justify-start mt-5 items-center gap-6">
                    <div class="flex items-center gap-3 flex-wrap">
                        <a v-for="socialLink in master.socialLinks" :key="socialLink.name" target="_blank"
                            :href="socialLink.link"
                            class="w-9 h-9 rounded-full overflow-hidden flex items-center justify-center">
                            <img :src="socialLink.logo" :alt="socialLink.name" class="w-7 h-7">
                        </a>
                    </div>
                </div>
            </div>

            <!--===== About Us (col-2) =====-->
            <div class="mt-3 border-t border-primary-300 pt-5 sm:pt-0 sm:border-0">
                <div class="text-white text-base font-semibold tracking-wide leading-normal flex items-center justify-between" @click="!isLargeScreen ? showGetToKnowUs = !showGetToKnowUs : ''">
                    {{ $t('Get to Know Us') }}
                    <div class="transition-transform duration-300 block sm:hidden" :class="showGetToKnowUs ? 'rotate-180' : ''">
                        <ChevronDownIcon class="w-5 h-5" />
                    </div>
                </div>

                <transition name="slide">
                    <div v-if="showGetToKnowUs || isLargeScreen" class="flex flex-col gap-1.5 mt-4">
                        <router-link to="/about-us"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('About') }}
                        </router-link>
                        <router-link v-if="master.showDownloadApp" to="/download-app"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Download Our App') }}
                        </router-link>
                        <a href="#" class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Sell on Supply Master') }}
                        </a>
                        <router-link to="#"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Blog') }}
                        </router-link>
                        <router-link to="#"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('SM Business') }}
                        </router-link>
                    </div>
                </transition>
            </div>


            <!--===== Product Categories (col-3) =====-->
            <div class="mt-3 lg:mt-0 border-t border-primary-300 pt-5 lg:pt-0 lg:border-0">
                <div class="text-white text-base font-semibold leading-normal tracking-wide flex items-center justify-between" @click="!isLargeScreen ? showProductCategories = !showProductCategories : ''">
                    {{ $t('Product Categories') }}
                    <div class="transition-transform duration-300 block sm:hidden" :class="showProductCategories ? 'rotate-180' : ''">
                        <ChevronDownIcon class="w-5 h-5" />
                    </div>
                </div>

                <transition name="slide">
                    <div v-show="showProductCategories || isLargeScreen" class="flex flex-col gap-1.5 mt-4">
                        <router-link to="#"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Tools') }}
                        </router-link>

                        <router-link to="#"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Outdoor Equipment') }}
                        </router-link>

                        <router-link to="#"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Building Materials') }}
                        </router-link>

                        <router-link to="#"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Hardware') }}
                        </router-link>

                        <router-link to="/categories"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('All collections') }}
                        </router-link>
                    </div>
                </transition>
            </div>

            <!--===== Customer Support & Policies (col-4) =====-->
            <div class="mt-3 lg:mt-0 border-t border-primary-300 pt-5 lg:pt-0 lg:border-0">
                <div class="text-white text-base font-semibold leading-normal tracking-wide flex items-center justify-between" @click="!isLargeScreen ? showCustomerSupport = !showCustomerSupport : ''">
                    {{ $t('Customer Support & Policies') }}
                    <div class="transition-transform duration-300 block sm:hidden" :class="showCustomerSupport ? 'rotate-180' : ''">
                        <ChevronDownIcon class="w-5 h-5" />
                    </div>
                </div>

                <transition name="slide">
                    <div v-show="showCustomerSupport || isLargeScreen" class="mt-4 flex flex-col gap-1.5">
                        <router-link v-if="!master.getMultiVendor" to="/contact-us"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Contact Us') }}
                        </router-link>

                        <router-link v-if="!master.getMultiVendor" to="#"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Request Return') }}
                        </router-link>

                        <router-link to="/faq"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('FAQ') }}
                        </router-link>

                        <router-link to="/page/return-and-refund-policy"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Return & Refund Policy') }}
                        </router-link>

                        <router-link to="/page/shipping-and-delivery-policy"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Shipping Policy') }}
                        </router-link>

                        <router-link to="/terms-and-conditions"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Terms & Conditions') }}
                        </router-link>

                        <router-link to="/privacy-policy"
                            class="py-1.5 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Privacy Policy') }}
                        </router-link>

                        <router-link to="#"
                            class="py-2 hover:text-slate-300 text-white text-base font-normal leading-normal">
                            {{ $t('Account Deletion Request') }}
                        </router-link>
                    </div>
                </transition>
            </div>

        </div>
    </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { DevicePhoneMobileIcon, EnvelopeIcon } from '@heroicons/vue/24/outline';
import { ChevronDownIcon } from '@heroicons/vue/24/solid';

import { useMaster } from "../stores/MasterStore";
const master = useMaster();

const showGetToKnowUs = ref(false);
const showProductCategories = ref(false);
const showCustomerSupport = ref(false);

const isLargeScreen = ref(window.innerWidth >= 640);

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

const handleResize = () => {
    isLargeScreen.value = window.innerWidth >= 640;
    if (isLargeScreen.value) {
        showGetToKnowUs.value = true;
        showProductCategories.value = true;
        showCustomerSupport.value = true;
    } else {
        showGetToKnowUs.value = false;
        showProductCategories.value = false;
        showCustomerSupport.value = false;
    }
};

onMounted(() => {
    window.addEventListener('resize', handleResize);
});

onBeforeUnmount(() => {
    window.removeEventListener('resize', handleResize);
});

</script>
<style scoped>
.slide-enter-active,
.slide-leave-active {
    transition: max-height 0.3s ease-out, opacity 0.3s ease-out;
}

.slide-enter-from,
.slide-leave-to {
    max-height: 0;
    opacity: 0;
}

.slide-enter-to,
.slide-leave-from {
    max-height: 500px;
    opacity: 1;
}
</style>
