<template>
    <div class="main-container">

        <!-- Breakcrumbs -->
        <div class="flex items-center gap-2 overflow-hidden pt-4">
            <router-link to="/" class="w-6 h-6">
                <HomeIcon class="w-5 h-5 text-slate-600" />
            </router-link>

            <div class="grow w-full overflow-hidden">
                <div class="space-x-1 text-slate-600 text-sm font-normal truncate">
                    <span>{{ $t('Home') }} </span>
                    <span>/</span>
                    <span>{{ $t('Cart') }}</span>
                    <span>/</span>
                    <span>{{ $t('Checkout') }}</span>
                </div>
            </div>
        </div>

        <div class="grid grid-cols-1 xl:grid-cols-3 my-3 gap-8">

            <div class="col-span-1 xl:col-span-2">

                <div class="py-4 border-b tran" :class="showProductItems ? 'border-primary' : 'border-slate-200'">
                    <!-- checkout -->
                    <div class="flex gap-2 justify-between items-center">
                        <div class="text-slate-950 text-lg sm:text-3xl font-medium leading-10">{{ $t('Checkout') }}
                        </div>
                        <div class="flex items-center gap-2 cursor-pointer"
                            @click="showProductItems = !showProductItems">
                            <div class="text-primary-600 text-lg font-medium leading-normal tracking-tight">
                                ({{ basketStore.checkoutTotalItems }} {{ $t('items') }})
                            </div>
                            <ChevronDownIcon class="w-5 h-5 text-primary-600 transition duration-300"
                                :class="showProductItems ? 'rotate-180' : ''" />
                        </div>
                    </div>

                    <!-- Product items -->
                    <div v-if="showProductItems">
                        <checkoutProducts />
                    </div>
                </div>

                <!-- Shipping Address -->
                <div class="p-6 bg-white rounded-2xl border border-slate-200 mt-3">
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">
                        <div>
                            <label for="name" class="form-label mb-2"> {{ $t('Name') }}
                                <small class="text-red-500">*</small>
                            </label>
                            <input type="text" id="name" v-model="shippingAddress.name" :placeholder="$t('Enter name')"
                                class="form-input"
                                :class="errors && errors['shipping.name'] ? 'border-red-500' : 'border-slate-200'">
                            <span v-if="errors && errors['shipping.name']" class="text-red-500 text-sm">{{
                                errors['shipping.name'][0]
                                }}</span>
                        </div>
                        <div>
                            <label for="name" class="form-label mb-2"> {{ $t('Country') }}</label>
                                <v-select :options="countries" label="name" :reduce="country => country.name"
                                    v-model="shippingAddress.country" placeholder="Select Country" />
                                <span v-if="errors && errors['shipping.country']"
                                    class="text-red-500 text-sm">{{ errors['shipping.country'][0] }}</span>
                        </div>
                        <div>
                            <label for="name" class="form-label mb-2">{{ $t('City') }}</label>
                                <v-select :options="cities" label="name" :reduce="city => city.id"
                                    v-model="shippingAddress.city_id" placeholder="Select City" autofocus="off" />
                                <span v-if="errors && errors['shipping.city_id']"
                                    class="text-red-500 text-sm">{{ errors['shipping.city_id'][0] }}</span>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 mt-6">
                        <div>
                            <label for="Phone" class="form-label mb-2"> {{ $t('Phone') }}
                                <small class="text-red-500">*</small>
                            </label>
                            <div class="flex">
                                <span
                                    class="text-slate-700 text-base font-normal leading-normal bg-slate-100 p-2 border-y border-l rounded-tl-lg rounded-bl-lg flex items-center">
                                    +{{ shippingAddress.phone_code || '00' }}
                                </span>
                                <input type="text" v-model="shippingAddress.phone"
                                    placeholder="Enter phone number"
                                    class="text-base font-normal w-full p-3 placeholder:text-slate-400 rounded-tr-lg rounded-br-lg border focus:border-primary outline-none"
                                    :class="errors && errors['shipping.phone'] ? 'border-red-500' : 'border-slate-200'">
                            </div>
                            <span v-if="errors && errors['shipping.phone']" class="text-red-500 text-sm">{{
                                errors['shipping.phone'][0]
                                }}</span>
                        </div>

                        <div>
                            <label for="Area" class="form-label mb-2"> {{ $t('Area') }}
                                <small class="text-red-500">*</small>
                            </label>
                            <input type="text" id="Area" :placeholder="$t('Enter Area')" class="form-input"
                                v-model="shippingAddress.area"
                                :class="errors && errors['shipping.area'] ? 'border-red-500' : 'border-slate-200'">
                            <span v-if="errors && errors['shipping.area']" class="text-red-500 text-sm">{{
                                errors['shipping.area'][0]
                            }}</span>
                        </div>
                        <div>
                            <label for="Flat" class="form-label mb-2"> {{ $t('Flat') }}</label>
                            <input type="text" id="Flat" :placeholder="$t('Enter Flat no')" value="" class="form-input"
                                v-model="shippingAddress.flat_no"
                                :class="errors && errors['shipping.flat_no'] ? 'border-red-500' : 'border-slate-200'" />
                            <span v-if="errors && errors['shipping.flat_no']" class="text-red-500 text-sm">{{
                                errors['shipping.flat_no'][0] }}</span>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 mt-6">
                        <div>
                            <label for="address" class="form-label mb-2"> {{ $t('Address Line 1') }}
                                <small class="text-red-500">*</small>
                            </label>
                            <input type="text" id="address" v-model="shippingAddress.address_line"
                                :placeholder="$t('Enter address 1')" class="form-input"
                                :class="errors && errors['shipping.address_line'] ? 'border-red-500' : 'border-slate-200'" />
                            <span v-if="errors && errors['shipping.address_line']" class="text-red-500 text-sm">{{
                                errors['shipping.address_line'][0]
                            }}</span>
                        </div>
                        <div>
                            <label for="address2" class="form-label mb-2"> {{ $t('Address Line 2') }}</label>
                            <input type="text" id="address2" v-model="shippingAddress.address_line2"
                                :placeholder="$t('Enter address 2')" value="" class="form-input"
                                :class="errors && errors['shipping.address_line2'] ? 'border-red-500' : 'border-slate-200'" />
                            <span v-if="errors && errors['shipping.address_line2']" class="text-red-500 text-sm">{{
                                errors['shipping.address_line2'][0] }}</span>
                        </div>
                    </div>
                </div>

                <div class="mt-6">
                    <div class="mb-1">
                        <span class="text-slate-950 text-xl font-medium leading-7">{{ $t('Note') }}</span>
                        <span class="text-slate-500 text-lg font-normal leading-7 tracking-tight">
                            ({{ $t('Optional') }})
                        </span>
                    </div>
                    <textarea v-model="note" rows="3" class="form-input"
                        :placeholder="$t('Write your note') + '...'"></textarea>
                </div>

                <!-- Payment Method -->
                <div class="p-6 mt-4 bg-white rounded-2xl border border-slate-200">
                    <div class="text-slate-950 text-xl font-medium leading-7">
                        {{ $t('Payment Method') }}
                    </div>

                    <div class="mt-4 flex flex-wrap gap-4">

                        <label for="cash" class="flex items-center gap-4 xl:min-w-80">
                            <input v-model="paymentType" id="cash" name="payment" type="radio" class="radioBtn2"
                                value="cash" checked />
                            <div class="p-2 bg-white rounded-xl border border-slate-200">
                                <img :src="'assets/icons/money-2.svg'" alt="" class="w-7 h-7">
                            </div>
                            <span class="text-slate-500 text-base font-normal leading-normal">{{ $t('Cash on delivery')
                                }}</span>
                        </label>

                        <label for="card" class="flex items-center gap-4 xl:min-w-80">
                            <input v-model="paymentType" id="card" name="payment" type="radio" class="radioBtn2"
                                value="card" />
                            <div class="p-2 bg-white rounded-xl border border-slate-200">
                                <img :src="'assets/icons/card.svg'" alt="" class="w-7 h-7">
                            </div>
                            <span class="text-slate-500 text-base font-normal leading-normal">
                                {{ $t('Credit or Debit Card') }}
                            </span>
                        </label>

                    </div>
                    <!-- Payment Gateways -->
                    <Transition leave-active-class="transition ease-in duration-300"
                        enter-active-class="transition ease-out duration-300"
                        enter-from-class="transform opacity-0 scale-95" enter-to-class="transform opacity-100 scale-100"
                        leave-from-class="transform opacity-100 scale-100"
                        leave-to-class="transform opacity-0 scale-95">

                        <div v-if="paymentType === 'card'" class="mt-5 border-t border-slate-200">
                            <span class="text-slate-600 pt-2 block text-md font-medium leading-7">
                                {{ $t('Available Payment Gateways') }}
                            </span>
                            <div class="mt-3 flex flex-wrap gap-4">
                                <label v-for="gateway in master.paymentGateways" :key="gateway.id" :for="gateway.name"
                                    class="flex items-center gap-4 border relative has-[:checked]:border-primary has-[:checked]:shadow-lg p-2 rounded-md border-slate-200 cursor-pointer">
                                    <input v-model="paymentGateway" :id="gateway.name" name="paymentGateway"
                                        type="radio" class="sr-only" :value="gateway.name" />
                                    <div class="">
                                        <img :src="gateway.logo" alt="" class="w-32 h-16 object-contain">
                                    </div>
                                </label>
                            </div>
                        </div>
                    </Transition>

                </div>

            </div>

            <!-- Order Summary -->
            <div>
                <div class="p-6 bg-white rounded-2xl border border-slate-200">
                    <div class="text-slate-950 text-xl font-medium leading-7">
                        {{ $t('Order Summary') }}
                    </div>

                    <!-- Subtotal -->
                    <div class="my-4 flex justify-between gap-4">
                        <div class="text-slate-950 text-base font-normal leading-normal">
                            {{ $t('Subtotal') }}
                        </div>
                        <div class="text-slate-950 text-base font-normal leading-normal">
                            {{ master.showCurrency(basketStore.total_amount) }}
                        </div>
                    </div>

                    <!-- Discount -->
                    <div v-if="basketStore.coupon_discount > 0" class="my-4 flex justify-between gap-4">
                        <div class="text-red-500 text-base font-normal leading-normal">
                            {{ $t('Discount') }}
                        </div>
                        <div class="text-slate-950 text-base font-normal leading-normal">
                            -{{ master.showCurrency(basketStore.coupon_discount) }}
                        </div>
                    </div>

                    <div class="w-full h-[0px] border-t border-dashed border-slate-400"></div>

                    <!-- Subtotal After Discount -->
                    <div class="my-4 flex justify-between gap-4">
                        <div class="text-slate-950 text-base font-normal leading-normal">
                            {{ $t('Subtotal After Discount') }}
                        </div>
                        <div class="text-slate-950 text-base font-normal leading-normal">
                            {{ master.showCurrency((basketStore.total_amount - basketStore.coupon_discount).toFixed(2))
                            }}
                        </div>
                    </div>

                    <!-- Shipping Charge -->
                    <div class="my-4 flex justify-between gap-4">
                        <div class="text-slate-950 text-base font-normal leading-normal">
                            {{ $t('Shipping Charge') }}
                        </div>
                        <div class="text-slate-950 text-base font-normal leading-normal">
                            {{ master.showCurrency(basketStore.delivery_charge) }}
                        </div>
                    </div>

                    <!-- vat and taxes -->
                    <div class="my-4 flex justify-between gap-4">
                        <div class="text-slate-950 text-base font-normal leading-normal">
                            {{ $t('Vat & Tax') }}
                        </div>
                        <div class="text-slate-950 text-base font-normal leading-normal">
                            {{ master.showCurrency(basketStore.order_tax_amount) }}
                        </div>
                    </div>

                    <div class="w-full h-[0px] border border-slate-500"></div>

                    <!-- Total Payable -->
                    <div class="my-4 flex justify-between gap-4">
                        <div class="text-slate-950 text-lg font-medium leading-normal tracking-tight">
                            {{ $t('Total Payable') }}
                        </div>
                        <div class="text-slate-950 text-lg font-medium leading-normal tracking-tight">
                            {{ master.showCurrency(basketStore.payable_amount) }}
                        </div>
                    </div>

                    <!-- Have a coupon -->
                    <div class="p-4 mt-6 bg-slate-100 rounded-xl">
                        <div class="text-black text-base font-normal leading-normal">
                            {{ $t('Have a coupon') }}?
                        </div>

                        <!-- Coupon Input -->
                        <div class="relative mt-2">
                            <input type="text" v-model="coupon" class="formInputCoupon pr-14 p-3"
                                :placeholder="$t('Enter coupon code')"
                                :class="hasCoupon ? 'text-green-500 pl-10' : ''" />

                            <button v-if="!hasCoupon"
                                class="bg-slate-700 absolute top-1/2 -translate-y-1/2 right-1.5 h-10 w-10 rounded flex justify-center items-center"
                                @click="ApplyCoupon">
                                <ArrowRightIcon class="w-6 h-6 text-white" />
                            </button>

                            <button v-else
                                class="bg-slate-100 absolute top-1/2 -translate-y-1/2 right-1.5 h-10 w-10 rounded flex justify-center items-center"
                                @click="removeCoupon">
                                <TrashIcon class="w-6 h-6 text-red-500" />
                            </button>

                            <span class="absolute top-1/2 -translate-y-1/2 left-3">
                                <CheckCircleIcon class="w-6 h-6 text-green-500" v-if="hasCoupon" />
                            </span>
                        </div>
                    </div>
                </div>

                <button class="px-6 py-4 w-full mt-4 bg-primary rounded-[10px] text-white text-base font-medium"
                    @click="processOrderConfirm">
                    {{ $t('Place Order') }}
                </button>

                <!-- End Order Confirm Dialog Modal -->
                <OrderConfirmModal />
            </div>

        </div>

    </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue';
import { HomeIcon, ChevronDownIcon, ArrowRightIcon, TrashIcon } from "@heroicons/vue/24/outline";
import { CheckCircleIcon } from "@heroicons/vue/24/solid";

import OrderConfirmModal from "../components/OrderConfirmModal.vue";
import checkoutProducts from '../components/checkoutProducts.vue';
import ToastSuccessMessage from "../components/ToastSuccessMessage.vue";

import { useToast } from 'vue-toastification';
import { useMaster } from '../stores/MasterStore';
import { useBaskerStore } from '../stores/BasketStore';
import { useAuth } from '../stores/AuthStore';
import { useGuestStore } from '../stores/GuestStore';

const toast = useToast();
const master = useMaster();
const basketStore = useBaskerStore();
const authStore = useAuth();
const guestStore = useGuestStore();

const showProductItems = ref(false);

const note = ref("");
const paymentType = ref('cash');
const paymentMethod = ref(null);
const paymentGateway = ref(null);
const hasCoupon = ref(false);
const coupon = ref('');
const countries = ref([]);
const cities = ref([]);

const shippingAddress = ref({
    name: '',
    country: null,
    phone_code: null,
    city_id: null,
    phone: '',
    email: '',
    area: '',
    flat_no: '',
    post_code: '',
    address_line: '',
    address_line2: '',
    address_type: 'home',
    langitude: '',
    longitude: ''
});

const errors = ref({});

onMounted(() => {
    window.scrollTo(0, 0);
    basketStore.coupon_code = "";
    paymentMethod.value = paymentType.value;
    fetchCountries();
    basketStore.city_id = null
});

watch(paymentType, () => {
    if (paymentType.value === 'card') {
        paymentMethod.value = paymentGateway.value;
    } else {
        paymentMethod.value = paymentType.value;
    }
});

watch(paymentGateway, () => {
    if (paymentType.value === 'card') {
        paymentMethod.value = paymentGateway.value;
    }
});

watch(() => shippingAddress.value.country, () => {
    var findCountry = countries.value.find((country) => country.name == shippingAddress.value.country);
    shippingAddress.value.phone_code = findCountry?.phone_code
    fetchCities();
});

watch(() => shippingAddress.value.city_id, () => {
   basketStore.city_id = shippingAddress.value.city_id
   basketStore.fetchCheckoutProducts();
});

const fetchCountries = () => {
    axios.get('/countries').then((response) => {
        countries.value = response.data.data.countries
    })
}

const ApplyCoupon = () => {
    if (coupon.value.length > 0) {
        fetchCouponApply();
    }
};

const removeCoupon = () => {
    coupon.value = "";
    hasCoupon.value = false;
    basketStore.coupon_code = "";
    fetchCouponApply();
};

const fetchCouponApply = () => {
    axios.post("/guest/cart/checkout",
        {
            carts: guestStore.getCarts(),
            collected_coupons: guestStore.getColllectedCoupons(),
            shop_ids: basketStore.selectedShopIds,
            coupon_code: coupon.value,
        }).then((response) => {
            hasCoupon.value = response.data.data.apply_coupon;
            basketStore.total_amount = response.data.data.checkout.total_amount;
            basketStore.delivery_charge = response.data.data.checkout.delivery_charge;
            basketStore.coupon_discount = response.data.data.checkout.coupon_discount;
            basketStore.payable_amount = response.data.data.checkout.payable_amount;

            if (hasCoupon.value) {
                toast.success(response.data.message, {
                    position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
                });
                basketStore.coupon_code = coupon.value;
            } else {
                toast.error(response.data.message, {
                    position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
                });
                basketStore.coupon_code = '';
            }

            guestStore.updateCollectedCoupons(response.data.data.collected_coupons);
        })
        .catch((error) => {
            toast.error(error.response.data.message, {
                position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
            });
        });
};

const fetchCities = () => {
    axios.get('/country/' + shippingAddress.value.country + '/cities').then((response) => {
        cities.value = response.data.data.cities
    })
}

const content = {
    component: ToastSuccessMessage,
    props: {
        title: 'Order Placed',
        message: 'Your order has been placed successfully.',
    },
};

const processOrderConfirm = () => {
    if (paymentMethod.value == null) {
        toast.error("Please select payment method", {
            position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
        });
        return;
    }

    if (basketStore.checkoutProducts.length > 0) {
        axios.post('guest/place-order', {
            carts: guestStore.getCarts(),
            collected_coupons: guestStore.getColllectedCoupons(),
            shop_ids: basketStore.selectedShopIds,
            shipping: shippingAddress.value,
            payment_method: paymentMethod.value,
            note: note.value,
            city_id: basketStore.city_id
        }).then((response) => {
            basketStore.checkoutProducts = [];
            basketStore.selectedShopIds = [];
            basketStore.coupon_code = '';
            basketStore.total_amount = 0;
            basketStore.delivery_charge = 0;
            basketStore.coupon_discount = 0;
            basketStore.payable_amount = 0;
            guestStore.updateCarts([]);
            authStore.guestUser = false
            basketStore.city_id = null
            guestStore.carts = [];
            basketStore.total = 0;
            basketStore.products = [];

            if (response.data.data.access) {
                authStore.setToken(response.data.data.access.token);
                authStore.setUser(response.data.data.user);
            }

            basketStore.fetchCart();

            toast(content, {
                type: "default",
                hideProgressBar: true,
                icon: false,
                position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
                toastClassName: "vue-toastification-alert",
                timeout: 2000,
            });

            let paymentUrl = response.data.data.order_payment_url;

            if (paymentUrl != null) {
                openPaymentPopupWindow(paymentUrl);
                return;
            } else {
                basketStore.showOrderConfirmModal = true
            }
        }).catch((error) => {
            errors.value = error.response.data.errors

            toast.error(error.response.data.message, {
                position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
            });
        })
    } else {
        toast.error("Please select at least one product", {
            position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
        });
    }
};

const openPaymentPopupWindow = (url) => {
    let winWidth = 700;
    let winHeight = 700;
    let left = (screen.width / 2) - (winWidth / 2);
    let top = (screen.height / 2) - (winHeight / 2);

    let options = "popup,resizable,height=" + winHeight + ",width=" + winWidth + ",top=" + top + ",left=" + left;

    let win = window.open(url, null, options);

    win.title = "Payment Window Screen - Make Payment";

    win.onload = () => {
        win.title = "Payment Window Screen - Make Payment";
        if (win.closed) {
            console.log('close window');
        }
    };

    win.focus();

    if (win.closed) {
        toast.error('Payment Canceled', {
            position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
        });
        router.push({ name: 'home' });
        return
    }

    var intervalID = setInterval(trackURLChanges, 1000);
    function trackURLChanges() {
        try {
            const pathname = win.location.pathname;

            var currentPath = pathname.replace(/\/order\/\d+/, "");

            var setTime = ref(false);

            if (currentPath == '/payment/cancel') {
                win.close();
                clearInterval(intervalID);
                basketStore.orderPaymentCancelModal = true
                toast.error('Payment Canceled', {
                    position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
                });
                router.push({ name: 'home' });
                return
            }

            if (currentPath == '/payment/success') {
                win.close();
                clearInterval(intervalID);
                basketStore.showOrderConfirmModal = true;
                return
            }

            if (win.closed || !win.location) {
                clearInterval(intervalID);
                win.close();
                basketStore.orderPaymentCancelModal = true
            }
        } catch (e) { }
    }

    // payment close after 3 minutes
    setTimeout(() => {
        clearInterval(intervalID);
        win.close();
    }, 180000);

};

</script>
<style scoped>
.form-label {
    @apply text-slate-700 text-base font-normal leading-normal;
}

.form-input {
    @apply p-3 rounded-lg border border-slate-200 focus:border-primary w-full outline-none text-base font-normal leading-normal placeholder:text-slate-400;
}

.formInputCoupon {
    @apply rounded-lg border border-slate-200 focus:border-primary w-full outline-none text-base font-normal leading-normal placeholder:text-slate-400;
}

.radio-btn {
    @apply w-5 h-5 border appearance-none border-slate-300 rounded-full checked:bg-primary ring-primary checked:outline-1 outline-offset-1 checked:outline-primary checked:outline transition duration-100 ease-in-out m-0;
}

.radioBtn2 {
    @apply w-4 h-4 border appearance-none border-slate-300 rounded-full checked:bg-primary ring-primary checked:outline-1 outline-offset-1 checked:outline-primary checked:outline transition duration-100 ease-in-out m-0;
}
</style>
