<template>
    <div class="main-container">
        <div class="grid grid-cols-1 xl:grid-cols-4">
            <div class="xl:col-span-3 col-span-1 lg:pr-6">
                <div class="flex items-center gap-2 overflow-hidden pt-4">
                    <router-link to="/" class="w-6 h-6">
                        <HomeIcon class="w-5 h-5 text-slate-600" />
                    </router-link>

                    <div class="grow w-full overflow-hidden">
                        <div class="space-x-1 text-slate-600 text-sm font-normal truncate">
                            <router-link to="/">{{ $t("Home") }}</router-link>
                            <span>/</span>
                            <span>{{ product.name }}</span>
                        </div>
                    </div>
                </div>

                <div class="flex flex-wrap lg:flex-nowrap gap-4 mt-6">
                    <div class="lg:w-[480px] w-full">
                        <div class="w-full">
                            <div class="bg-slate-50 rounded-xl border border-slate-100 px-6">
                                <swiper :spaceBetween="10" :thumbs="{ swiper: thumbsSwiper }" :modules="modules"
                                    class="product-details-slider">
                                    <swiper-slide v-for="thumbnail in product.thumbnails" :key="thumbnail.id"
                                        class="max-h-[448px] h-auto">
                                        <div v-if="thumbnail.thumbnail" class="zoom-container h-full" @mousemove="handleMouseMove"
                                            @mouseleave="resetZoom">
                                            <img :src="thumbnail.thumbnail" alt="thumbnail"
                                                class="zoom-image h-full w-full object-contain" />
                                        </div>
                                        <div v-else class="h-full w-full bg-slate-200 flex justify-center items-center">
                                            <video v-if="thumbnail.type == 'file'" controls class="w-full">
                                                <source :src="thumbnail.url" type="video/mp4">
                                            </video>
                                            <div v-else v-html="thumbnail.url" class="h-full w-full overflow-hidden"></div>
                                        </div>
                                    </swiper-slide>
                                </swiper>
                            </div>
                            <div class="px-1 mt-2">
                                <swiper @swiper="setThumbsSwiper" :spaceBetween="10" :slidesPerView="4" :freeMode="true"
                                    :navigation="true" :watchSlidesProgress="true" :modules="modules"
                                    class="product-details-thumbnail">
                                    <swiper-slide v-for="thumbnail in product.thumbnails" :key="thumbnail.id">
                                        <img v-if="thumbnail.thumbnail" :src="thumbnail.thumbnail" alt="" class="h-full w-full object-cover" />
                                        <div v-else class="h-full w-full bg-slate-200 flex justify-center items-center">
                                            <video v-if="thumbnail.type == 'file'" class="h-full w-full object-cover">
                                                <source :src="thumbnail.url" type="video/mp4">
                                            </video>
                                            <div v-else class="h-full w-full overflow-hidden flex justify-center items-center">
                                                <img :src="'/assets/icons/video-player.svg'" alt="" width="70" height="70">
                                            </div>
                                        </div>
                                    </swiper-slide>
                                </swiper>
                            </div>
                        </div>
                    </div>

                    <div class="w-full sm:w-auto">
                        <!-- Flash Sale  -->
                        <div v-if="flashSale"
                            class="bg-slate-100 mb-3 sm:mb-6 rounded-lg sm:rounded-[44px] flex items-center justify-start gap-2 sm:gap-5 overflow-hidden flex-col sm:flex-row">
                            <div
                                class="px-4 sm:px-8 py-2 bg-gradient-to-l from-primary to-primary-800 w-full sm:w-auto">
                                <div class="text-white text-sm sm:text-base font-bold leading-normal">
                                    {{ $t("Flash Sale") }}
                                </div>
                            </div>

                            <div class="h-full flex justify-center items-center flex-wrap pb-2 sm:pb-0">
                                <div class="text-center text-primary text-sm font-normal leading-tight pr-2">
                                    {{ $t("Ending in") }}
                                </div>

                                <!-- Days, Hours, Minutes, Seconds -->
                                <div class="flex justify-center items-center gap-1 text-white">
                                    <div v-if="endDay > 0" class="p-1 justify-center items-center gap-1 inline-flex">
                                        <div
                                            class="text-center text-primary text-base font-semibold font-['Inter'] leading-none">
                                            {{ endDay }}
                                        </div>
                                        <div
                                            class="text-center text-[#687387] text-[9.14px] font-normal font-['Inter'] leading-none">
                                            {{ $t("Days") }}
                                        </div>
                                    </div>

                                    <span v-if="endDay > 0" class="text-black text-base font-bold">:</span>
                                    <div class="p-1 justify-center items-center gap-1 inline-flex">
                                        <div class="text-center text-primary text-base font-semibold font-['Inter']">
                                            {{ endHour }}
                                        </div>
                                        <div
                                            class="text-center text-[#687387] text-[9.14px] font-normal font-['Inter'] leading-none">
                                            {{ $t("Hours") }}
                                        </div>
                                    </div>

                                    <span class="text-black text-base font-bold">:</span>
                                    <div class="p-1 justify-center items-center gap-1 inline-flex">
                                        <div class="text-center text-primary text-base font-semibold font-['Inter']">
                                            {{ endMinute }}
                                        </div>
                                        <div
                                            class="text-center text-[#687387] text-[9.14px] font-normal font-['Inter'] leading-none">
                                            {{ $t("Minutes") }}
                                        </div>
                                    </div>

                                    <span v-if="endDay <= 0" class="text-black text-base font-bold">:</span>
                                    <div v-if="endDay <= 0" class="p-1 justify-center items-center gap-1 inline-flex">
                                        <div class="text-center text-primary text-base font-semibold font-['Inter']">
                                            {{ endSecond }}
                                        </div>
                                        <div
                                            class="text-center text-[#687387] text-[9.14px] font-normal font-['Inter'] leading-none">
                                            {{ $t("Seconds") }}
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                        <!-- End Flash Sale -->

                        <!-- Brand -->
                        <span class="text-primary text-xs font-normal leading-none px-1.5 py-1 bg-primary-50 rounded">
                            {{ product.brand ?? "Unknown Brand" }}
                        </span>

                        <!-- Title -->
                        <div class="mt-3 text-slate-950 text-2xl font-medium leading-normal">
                            {{ product.name }}
                        </div>

                        <!-- Short Description -->
                        <div class="mt-2 text-slate-700 text-base font-normal leading-normal">
                            {{ product.short_description }}
                        </div>

                        <!-- Rating  review, sold and share -->
                        <div class="py-5 flex flex-wrap justify-start items-center gap-4 border-b border-slate-200">
                            <!-- rating -->
                            <div class="flex items-center gap-2">
                                <div class="flex">
                                    <StarIcon class="w-6 h-6 text-amber-500" />
                                    <StarIcon v-for="i in 4" :key="i" class="w-6 h-6 2xl:block hidden" :class="i < product.rating ? 'text-amber-500' : 'text-gray-300'
                                        " />
                                </div>
                                <div class="text-slate-800 text-base font-bold">
                                    {{ product.rating }}
                                </div>
                                <!-- Review -->
                                <div class="text-slate-500 text-base font-normal">
                                    {{ product.total_reviews }} {{ $t("Review") }}
                                </div>
                            </div>

                            <div class="w-[1px] h-4 bg-slate-200"></div>

                            <!-- Share -->
                            <button class="flex items-center gap-2 border-none">
                                <ShareIcon class="w-[18px] text-slate-600" />
                                <span class="text-slate-800 text-base font-normal leading-normal">
                                    {{ $t("Share") }}
                                </span>
                            </button>

                            <div class="w-[1px] h-4 bg-slate-200"></div>

                            <!-- Heart Icon -->
                            <button class="border-none" @click="favoriteAddOrRemove">
                                <HeartIcon v-if="!product.is_favorite" class="w-6 h-6 text-slate-600" />
                                <HeartIconFill v-else class="w-6 h-6 text-red-500" />
                            </button>
                        </div>

                        <!-- Price part -->
                        <div class="flex items-center gap-3 py-4 border-b border-slate-200 flex-wrap">
                            <!-- discount Price -->
                            <div class="text-primary text-3xl font-bold leading-9">
                                {{ masterStore.showCurrency(parseFloat(productPrice).toFixed(2)) }}
                            </div>

                            <!-- Price -->
                            <div v-if="product.discount_price > 0"
                                class="text-slate-400 text-2xl font-normal line-through leading-loose">
                                {{ masterStore.showCurrency(parseFloat(mainPrice).toFixed(2)) }}
                            </div>

                            <!-- discount -->
                            <div v-if="discountPercentage > 0"
                                class="px-2 py-1 bg-red-500 rounded-2xl text-white text-base font-medium">
                                {{ discountPercentage }}% {{ $t("OFF") }}
                            </div>
                        </div>

                        <!-- Size -->
                        <div v-if="product.sizes?.length > 0" class="flex items-center gap-3 py-4">
                            <div class="w-[40px] md:w-[88px] text-slate-600 text-base font-normal leading-normal">
                                {{ $t("Size") }}
                            </div>

                            <div class="flex flex-wrap items-center gap-3">
                                <div v-for="size in product.sizes" :key="size.id" class="relative">
                                    <input type="radio" name="size" :id="'size-' + size.id" class="peer hidden"
                                        :value="size.id" v-model="formData.size" />
                                    <label :for="'size-' + size.id"
                                        class="min-w-11 w-auto h-9 flex justify-center items-center border-2 border-slate-200 rounded-md cursor-pointer peer-checked:border-primary peer-checked:bg-primary-100 px-2">
                                        {{ size.name }}
                                    </label>
                                </div>
                                <div v-if="!product.sizes" class="text-slate-500 text-base font-normal">
                                    {{ $t("N/A") }}
                                </div>
                            </div>
                        </div>

                        <!-- Color -->
                        <div v-if="product.colors?.length > 0" class="flex items-center gap-3 py-4">
                            <div class="w-[40px] md:w-[88px] text-slate-600 text-base font-normal leading-normal">
                                {{ $t("Color") }}
                            </div>

                            <div class="flex flex-wrap items-center gap-3">
                                <div v-for="color in product.colors" :key="color.id" class="relative">
                                    <input type="radio" name="color" :id="'color-' + color.id" class="peer hidden"
                                        :value="color.id" v-model="formData.color" />
                                    <label :for="'color-' + color.id"
                                        class="px-2 py-1 flex justify-center items-center border-2 border-slate-200 rounded-md cursor-pointer peer-checked:border-primary peer-checked:bg-primary-100">
                                        {{ color.name }}
                                    </label>
                                </div>

                                <div v-if="!product.colors" class="text-slate-500 text-base font-normal">
                                    {{ $t("N/A") }}
                                </div>
                            </div>
                        </div>

                        <div class="flex flex-wrap gap-4">
                            <!-- Quantity Increase Or Decrease -->
                            <div v-if="cartProduct"
                                class="p-2 rounded-[10px] border border-slate-100 inline-flex gap-4">
                                <button class="bg-slate-200 p-2 rounded" @click="decrementQty">
                                    <MinusIcon class="w-6 h-6 text-slate-800" />
                                </button>

                                <div
                                    class="w-6 flex items-center justify-center text-center text-slate-950 text-base font-medium leading-normal">
                                    {{ cartProduct.quantity }}
                                </div>

                                <button class="bg-slate-100 p-2 rounded" @click="incrementQty">
                                    <PlusIcon class="w-6 h-6 text-slate-800" />
                                </button>
                            </div>

                            <!-- Add to Cart -->
                            <button v-if="!cartProduct"
                                class="grow max-w-64 justify-center items-center text-primary flex gap-2 px-6 py-4 rounded-[10px] border border-primary mt-3"
                                @click="addToCart">
                                <div class="w-5 h-5">
                                    <BagIcon />
                                </div>
                                <div class="text-base font-medium leading-normal">
                                    {{ $t("Add to Cart") }}
                                </div>
                            </button>

                            <!-- Buy Now -->
                            <!-- <button
                                class="grow text-white bg-primary px-6 py-4 rounded-[10px] border border-primary max-w-[50%]"
                                @click="buyNow">
                                <span class="text-base font-medium leading-normal">
                                    {{ $t("Buy Now") }}
                                </span>
                            </button> -->
                        </div>
                    </div>
                </div>

                <div v-if="recommendedProducts.length > 0" class="mt-6 border-t border-slate-200">
                    <h3 class="text-slate-950 text-lg lg:text-2xl font-medium leading-loose mt-2">
                        {{ $t("Frequently bought together") }}
                    </h3>

                    <div class="flex flex-wrap mt-3 gap-2 items-center">
                        <RecommendProduct v-for="(FrequentlyProduct, index) in recommendedProducts"
                            :key="FrequentlyProduct.id" :product="FrequentlyProduct" :mainProduct="product"
                            :isLast="index === recommendedProducts.length - 1" @checkOrUncheck="checkOrUncheck" />

                        <div v-if="selectedRecommendProducts.length > 0" class="pl-2 max-w-60 w-full text-center">
                            <p class="text-base">
                                {{ $t('Total price') }}:
                                <span class="font-semibold">
                                    {{ masterStore.showCurrency(totalAmountOfSelectedProducts()) }}
                                </span>
                            </p>

                            <button v-if="!loadingCart" class="bg-primary text-white p-2.5 hover:bg-primary-700 transition rounded-3xl w-full mt-2"
                                @click="addToCartRecommended">
                                {{ (recommendedProducts.length !== selectedRecommendProducts.length ? $t('Add ') :
                                    $t('Add all ')) + selectedRecommendProducts.length + $t(' to cart') }}
                            </button>
                            <button v-else class="bg-primary-200 text-white p-2.5 rounded-3xl w-full mt-2 flex items-center justify-center cursor-not-allowed" disabled>
                                <svg class="animate-spin -ml-1 mr-3 h-5 w-5 text-primary" xmlns="http://www.w3.org/2000/svg" fill="none"
                                    viewBox="0 0 24 24">
                                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                    <path class="opacity-75" fill="currentColor"
                                        d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z">
                                    </path>
                                </svg>
                                {{ $t('Processing...') }}
                            </button>

                            <div class="flex text-xs mt-3">
                                <InformationCircleIcon class="w-5 h-5 text-primary" />
                                {{ $t('Some of these items ship sooner than the others.') }}
                            </div>
                        </div>
                        <div v-else class="border border-primary rounded flex ml-2">
                            <div class="bg-primary w-3"></div>
                            <div class="flex items-center gap-1 py-2.5 px-2">
                                <InformationCircleIcon class="w-6 h-6 text-primary" />
                                {{ $t('Choose items to buy together.') }}
                            </div>
                        </div>
                    </div>
                </div>

                <div class="block xl:hidden w-full pt-6 border-slate-200">
                    <ProductDetailsRightSide :product="product" :popularProducts="popularProducts" />
                </div>

                <div class="flex items-center gap-8 flex-wrap border-b mt-3 mb-4 xl:my-6">
                    <button class="py-3 transition text-base font-medium leading-normal border-b" :class="aboutProduct
                        ? 'text-primary border-primary'
                        : 'text-slate-600 border-transparent'" @click="aboutProduct = true; review = false;">
                        {{ $t("About Product") }}
                    </button>

                    <button class="py-3 transition text-base font-medium leading-normal border-b" :class="review
                        ? 'text-primary border-primary'
                        : 'text-slate-600 border-transparent'
                        " @click="showReview()">
                        {{ $t("Reviews") }}
                    </button>
                </div>

                <!-- About Product -->
                <div v-if="aboutProduct" class="">
                    <div v-html="product.description"></div>
                </div>

                <!-- Reviews -->
                <div v-if="review" class="">
                    <div class="text-slate-950 text-lg lg:text-2xl font-medium leading-loose mb-4">
                        {{ $t("Rating and Review") }}
                    </div>

                    <!-- Review Rating percentage -->
                    <div class="max-w-2xl">
                        <ReviewRatings :reviewRatings="averageRatings.percentages"
                            :averageRating="averageRatings?.rating" :totalReview="averageRatings.total_review" />
                    </div>

                    <!-- Reviews -->
                    <div class="border-t border-slate-200 mt-6">
                        <div class="mt-4 lg:mt-6 text-slate-950 text-lg lg:text-2xl font-medium leading-loose">
                            {{ $t("Reviews") }}
                        </div>

                        <div class="space-y-6 mt-6">
                            <Review v-for="review in reviews" :key="review.id" :review="review" />
                        </div>

                        <!-- pagination -->
                        <div class="flex justify-between items-center w-full mt-8 gap-4 flex-wrap">
                            <div class="text-slate-800 text-base font-normal leading-normal">
                                {{ $t("Showing") }} {{ perPage * (currentPage - 1) + 1 }}
                                {{ $t("to") }}
                                {{ perPage * (currentPage - 1) + reviews.length }}
                                {{ $t("of") }} {{ totalReviews }} {{ $t("results") }}
                            </div>
                            <div>
                                <vue-awesome-paginate :total-items="totalReviews" :items-per-page="perPage"
                                    type="button" :max-pages-shown="3" v-model="currentPage"
                                    :hide-prev-next-when-ends="true" @click="onClickHandler" />
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Right side -->
            <div
                class="hidden xl:block col-span-1 w-full pt-6 h-full xl:pt-16 xl:pl-8 xl:border-l border-slate-200 xl:pb-6">
                <ProductDetailsRightSide :product="product" :popularProducts="popularProducts" />
            </div>
        </div>

        <!-- Similar Products -->
        <div class="mt-4 xl:mt-6 text-slate-800 text-lg md:text-2xl lg:text-3xl font-bold leading-9">
            {{ $t("Similar Products") }}
        </div>

        <div
            class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-4 xl:grid-cols-5 2xl:grid-cols-6 gap-3 sm:gap-6 items-start my-6">
            <div v-for="product in relatedProducts" :key="product.id">
                <ProductCard :product="product" />
            </div>
        </div>
    </div>
</template>

<script setup>
import { onMounted, ref, watch, onUnmounted } from "vue";
import { useRoute, useRouter } from "vue-router";
import { useMaster } from "../stores/MasterStore";
import ProductDetailsRightSide from "../components/ProductDetailsRightSide.vue";
import ToastSuccessMessage from "../components/ToastSuccessMessage.vue";
import BagIcon from "../icons/Bag.vue";
import { InformationCircleIcon } from "@heroicons/vue/24/solid";

import { HomeIcon, ShareIcon, HeartIcon, MinusIcon, PlusIcon } from "@heroicons/vue/24/outline";
import { StarIcon, HeartIcon as HeartIconFill } from "@heroicons/vue/24/solid";
import { Swiper, SwiperSlide } from "swiper/vue";
import { FreeMode, Navigation, Thumbs } from "swiper/modules";

import ReviewRatings from "../components/ReviewRatings.vue";
import Review from "../components/Review.vue";
import ProductCard from "../components/ProductCard.vue";
import { useBaskerStore } from "../stores/BasketStore";
import { useAuth } from "../stores/AuthStore";
import { useHead } from '@unhead/vue';

// Import Swiper styles
import "swiper/css";
import "swiper/css/free-mode";
import "swiper/css/navigation";
import "swiper/css/thumbs";

import { useToast } from "vue-toastification";
import RecommendProduct from "../components/RecommendProduct.vue";
const toast = useToast();

const thumbsSwiper = ref(null);

const modules = [FreeMode, Navigation, Thumbs];

const setThumbsSwiper = (swiper) => {
    thumbsSwiper.value = swiper;
};

const route = useRoute();
const router = useRouter();
const masterStore = useMaster();
const master = useMaster();
const basketStore = useBaskerStore();
const authStore = useAuth();

const formData = ref({
    product_id: route.params.id,
    size: null,
    color: null,
    unit: null,
});

const product = ref({});
const productPrice = ref(0);
const mainPrice = ref(0);
const discountPercentage = ref(0);

const relatedProducts = ref([]);
const popularProducts = ref([]);
const recommendedProducts = ref([]);

const selectedRecommendProducts = ref([]);

const aboutProduct = ref(true);
const review = ref(false);

const cartProduct = ref(null);

onMounted(() => {
    fetchProductDetails();
    window.scrollTo(0, 0);
    findProductInCart(route.params.id);
});

watch(formData, () => {
    calculateProductPrice();
}, { deep: true });

const calculateProductPrice = () => {
    var colorPrice = 0;
    var sizePrice = 0;

    const color = product.value.colors?.find((color) => color.id == formData.value.color);
    const size = product.value.sizes?.find((size) => size.id == formData.value.size);

    if (color) {
        colorPrice = color.price ?? 0;
    }
    if (size) {
        sizePrice = size.price ?? 0;
    }

    if (product.value.discount_price > 0) {
        productPrice.value = product.value.discount_price + colorPrice + sizePrice;
        mainPrice.value = product.value.price + colorPrice + sizePrice;
    } else {
        productPrice.value = product.value.price + colorPrice + sizePrice;
        mainPrice.value = productPrice.value;
    }

    discountPercentage.value = (((mainPrice.value - productPrice.value) / mainPrice.value) * 100).toFixed(2);
}

const totalAmountOfSelectedProducts = () => {
    return selectedRecommendProducts.value.reduce((total, item) => {
        return total + (item.discount_price > 0 ? item.discount_price : item.price);
    }, 0);
}

const checkOrUncheck = (checked, product) => {
    if (checked) {
        const exited = selectedRecommendProducts.value.find((item) => item.id === product.id);
        if (!exited) {
            selectedRecommendProducts.value.push(product);
        }
    } else {
        selectedRecommendProducts.value = selectedRecommendProducts.value.filter((item) => item.id !== product.id);
    }
}

const buyNow = () => {
    basketStore.buyNowProduct = product.value;
    if (authStore.token === null && !authStore.guestUser) {
        authStore.redirectURL = '/guest-buynow'
        authStore.showLoginModal();
        return;
    } else if (authStore.token === null && authStore.guestUser) {
        router.push({ name: 'guest-buynow' })
        return;
    }

    basketStore.addToCart({
        product_id: formData.value.product_id,
        is_buy_now: true,
        quantity: 1,
        size: formData.value.size,
        color: formData.value.color,
        unit: null
    }, product.value);

    basketStore.buyNowShopId = product.value?.shop.id;
    router.push({ name: "buynow" });
};

watch(route, () => {
    fetchProductDetails();
    aboutProduct.value = true;
    review.value = false;
    window.scrollTo({
        top: 0,
        behavior: "smooth",
    });
    formData.value.product_id = route.params.id;
    findProductInCart(route.params.id);
});

const findProductInCart = (productId) => {
    let foundProduct = null;
    basketStore.products.forEach((item) => {
        item.products.find((product) => {
            if (product.id == productId) {
                return (foundProduct = product);
            }
        });
    });
    cartProduct.value = foundProduct;
    if (foundProduct) {
        formData.value.size = foundProduct.size?.id;
        formData.value.color = foundProduct.color?.id;
        formData.value.unit = foundProduct.unit;
    }
};

const addToCart = () => {
    basketStore.addToCart(formData.value, product.value);
    setTimeout(() => {
        findProductInCart(route.params.id);
    }, 500);
};

const processCartProducts = ref([]);

const loadingCart = ref(false);
const addToCartRecommended = async () => {
    loadingCart.value = true;

    basketStore.isLoadingCart = false;
    processCartProducts.value = selectedRecommendProducts.value;

    const setIntervalId = setInterval(() => {
        if (!basketStore.isLoadingCart) {

            if (processCartProducts.value.length === 0) {
                loadingCart.value = false;
                clearInterval(setIntervalId);
                return;
            }

            const singleProduct = processCartProducts.value[0];
            basketStore.addToCart({
                product_id: singleProduct.id,
                is_buy_now: false,
                quantity: 1,
                size: null,
                color: null,
                unit: null
            }, singleProduct);

            processCartProducts.value = processCartProducts.value.filter((item) => item.id !== singleProduct.id);
            if (processCartProducts.value.length === 0) {
                clearInterval(setIntervalId);
            }

            findProductInCart(product.value.id);
        }

        if (processCartProducts.value.length === 0) {
            loadingCart.value = false;
            clearInterval(setIntervalId);
        }
    }, 1000);
}

const decrementQty = () => {
    basketStore.decrementQuantity(product.value);
    setTimeout(() => {
        findProductInCart(product.value.id);
    }, 500);
};

const incrementQty = () => {
    basketStore.incrementQuantity(product.value);
    setTimeout(() => {
        findProductInCart(product.value.id);
    }, 500);
};

const favoriteAddOrRemove = () => {
    if (authStore.token === null) {
        return (authStore.loginModal = true);
    }
    axios.post('/favorite-add-or-remove', {
        product_id: product.value.id
    }, {
        headers: {
            Authorization: authStore.token
        }
    }).then(() => {
        product.value.is_favorite = !product.value.is_favorite
        if (product.value.is_favorite === false) {
            const content = {
                component: ToastSuccessMessage,
                props: {
                    title: 'Product removed from favorite',
                    message: 'Product removed from favorite successfully',
                },
            };
            toast(content, {
                type: "default",
                hideProgressBar: true,
                icon: false,
                position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
                toastClassName: "vue-toastification-alert",
                timeout: 3000
            });
        } else {
            const content = {
                component: ToastSuccessMessage,
                props: {
                    title: 'Product added to favorite',
                    message: 'Product added to favorite successfully',
                },
            };
            toast(content, {
                type: "default",
                hideProgressBar: true,
                icon: false,
                position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
                toastClassName: "vue-toastification-alert",
                timeout: 3000
            });
        }
        authStore.fetchFavoriteProducts();
    }).catch((error) => {
        console.log(error);
    });
};

const showReview = () => {
    aboutProduct.value = false;
    review.value = true;
    fetchReviews();
};

const flashSale = ref({});
const fetchProductDetails = async () => {
    axios.get("/product-details", {
        params: { product_id: route.params.id },
        headers: {
            Authorization: authStore.token,
            'Accept-Language': masterStore.locale || 'en',
        },
    }).then((response) => {
        product.value = response.data.data.product;
        formData.value.product_id = product.value.id;
        relatedProducts.value = response.data.data.related_products;
        popularProducts.value = response.data.data.popular_products;
        flashSale.value = response.data.data.product.flash_sale;
        recommendedProducts.value = response.data.data.recommended_products;
        selectedRecommendProducts.value = recommendedProducts.value;

        if (flashSale.value) {
            startCountdown();
        }

        if (product.value.colors.length > 0) {
            formData.value.color = product.value.colors[0].id;
        } else {
            formData.value.color = null;
        }
        if (product.value.sizes.length > 0) {
            formData.value.size = product.value.sizes[0].id;
        } else {
            formData.value.size = null;
        }
        calculateProductPrice();
        findProductInCart(product.value.id);

        useHead({
            title: product.value.name,
            meta: [
                { name: 'title', content: product.value.meta_title },
                { name: 'description', content: product.value.meta_description ?? '' },
                { name: 'keywords', content: product.value.meta_keywords ?? '' },
                { name: 'twitter:title', content: product.value.meta_title ?? '' },
                { name: 'twitter:description', content: product.value.meta_description ?? '' },
                { name: 'og:title', content: product.value.meta_title ?? '' },
                { name: 'og:description', content: product.value.meta_description ?? '' },
                { name: 'og:image', content: product.value.thumbnail },
                { name: 'og:url', content: window.location.href },
                { name: 'twitter:image', content: product.value.thumbnail },
                { name: 'twitter:image:alt', content: product.value.name },
                { name: 'twitter:site', content: '@' + masterStore.appName },
                { name: 'twitter:creator', content: '@' + masterStore.appName },
                { name: 'twitter:card', content: 'summary_large_image' },
            ]
        });
    });
};

const averageRatings = ref({});

const totalReviews = ref(0);
const reviews = ref([]);

const currentPage = ref(1);
const perPage = ref(6);

const onClickHandler = (page) => {
    currentPage.value = page;
    fetchReviews();
};

const fetchReviews = async () => {
    axios.get("/reviews", {
        params: {
            product_id: route.params.id,
            page: currentPage.value,
            per_page: perPage.value,
        },
        headers: {
            Authorization: authStore.token,
            'Accept-Language': masterStore.locale || 'en',
        },
    }).then((response) => {
        totalReviews.value = response.data.data.total;
        reviews.value = response.data.data.reviews;
        averageRatings.value = response.data.data.average_rating_percentage;
    });
};


const endDay = ref("");
const endHour = ref("");
const endMinute = ref("");
const endSecond = ref("");
let countdownInterval = null;

const startCountdown = () => {
    const endDate = new Date(flashSale.value?.end_date).getTime();

    if (flashSale.value?.end_date) {
        countdownInterval = setInterval(() => {
            const now = new Date().getTime();
            const timeLeft = endDate - now;

            if (timeLeft <= 0) {
                clearInterval(countdownInterval);
                endDay.value = "00";
                endHour.value = "00";
                endMinute.value = "00";
                endSecond.value = "00";
            } else {
                endDay.value = String(Math.floor(timeLeft / (1000 * 60 * 60 * 24))).padStart(2, "0");
                endHour.value = String(Math.floor((timeLeft % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60))).padStart(2, "0");
                endMinute.value = String(Math.floor((timeLeft % (1000 * 60 * 60)) / (1000 * 60))).padStart(2, "0");
                endSecond.value = String(Math.floor((timeLeft % (1000 * 60)) / 1000)).padStart(2, "0");
            }
        }, 1000);
    }
};
onUnmounted(() => {
    clearInterval(countdownInterval);
});

// Position variables to control zoom position
const mouseX = ref(0);
const mouseY = ref(0);

const handleMouseMove = (event) => {
    const container = event.currentTarget;
    const rect = container.getBoundingClientRect();

    // Calculate mouse position as a percentage of the container dimensions
    mouseX.value = ((event.clientX - rect.left) / rect.width) * 100;
    mouseY.value = ((event.clientY - rect.top) / rect.height) * 100;
};

const resetZoom = () => {
    mouseX.value = 50;
    mouseY.value = 50;
};

watch([mouseX, mouseY], ([x, y]) => {
    document.documentElement.style.setProperty('--mouse-x', `${x}%`);
    document.documentElement.style.setProperty('--mouse-y', `${y}%`);
});
</script>

<style scoped>
.zoom-container {
    overflow: hidden;
    position: relative;
    cursor: zoom-in;
    width: 100%;
    height: 100%;
}

.zoom-image {
    transition: transform 0.3s ease, transform-origin 0.3s ease;
    transform: scale(1);
    transform-origin: center center;
}

.zoom-container:hover .zoom-image {
    transform: scale(3.5);
    transform-origin: calc(var(--mouse-x, 50%)) calc(var(--mouse-y, 50%));
}
</style>

<style>
.product-details-slider .swiper-slide {
    height: auto !important;
}

.product-details-thumbnail .swiper-slide {
    @apply h-20 md:h-[120px] lg:h-[100px];
}

.product-details-thumbnail .swiper-button-prev,
.product-details-thumbnail .swiper-button-next {
    @apply bg-white w-6 h-6 rounded-full shadow border border-slate-200 text-slate-600 -translate-y-1/2 mt-0;
}

.product-details-thumbnail .swiper-button-prev::after,
.product-details-thumbnail .swiper-button-next::after {
    @apply text-base;
}

.product-details-thumbnail .swiper-button-next {
    right: 0px;
}

.product-details-thumbnail .swiper-button-prev {
    left: 0px;
}

.product-details-thumbnail .swiper-slide {
    @apply border border-slate-100 rounded-lg transition overflow-hidden;
}

.product-details-thumbnail .swiper-slide-thumb-active {
    @apply border border-primary;
}
</style>
