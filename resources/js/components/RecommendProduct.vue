<template>
    <div class="rounded-lg max-w-56 border transition-all duration-300 group bg-white overflow-hidden relative"
        :class="props.product?.quantity > 0 ? 'hover:border-primary' : ''">

        <div class="flex flex-col">
            <div class="bg-white">
                <div class="w-full h-36 sm:h-52 overflow-hidden relative bg-slate-100"
                    :class="props.product?.quantity > 0 ? '' : 'opacity-30'">
                    <div>
                        <!-- thumbnail -->
                        <img :src="props.product?.thumbnail" loading="lazy"
                            class="w-full h-full group-hover:scale-110 transition duration-500 object-cover" />
                    </div>

                    <!--discount--->
                    <div
                        class="rounded text-white text-xs font-medium absolute top-2 right-2">
                        <input type="checkbox" class="form-checkbox m-0" v-model="checked" @click="checkedItem()" />
                    </div>
                </div>
                <div :class="(props.mainProduct?.id != props.product?.id) ? 'cursor-pointer' : ''" @click="(props.mainProduct?.id != props.product?.id) ? showProductDetails() : ''">
                    <div class="bg-white p-2 flex flex-col items-start gap-2 col-span-2">

                        <div class="text-slate-950 text-base font-normal leading-normal w-full"
                            :class="props.product?.quantity > 0 ? '' : 'opacity-30'">
                            {{ props.product?.name }}
                        </div>

                        <div class="flex items-center gap-2" :class="props.product?.quantity > 0 ? '' : 'opacity-30'">
                            <!-- price -->
                            <div class="text-primary text-base font-bold leading-normal">
                                {{ masterStore.showCurrency(props.product?.discount_price > 0 ?
                                    props.product?.discount_price : props.product?.price) }}
                            </div>
                            <!-- discount price -->
                            <div v-if="props.product?.discount_price > 0"
                                class="text-slate-400 text-sm font-normal line-through leading-tight">
                                {{ masterStore.showCurrency(props.product?.price) }}
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div v-if="!props.isLast">
        <PlusIcon class="w-6 h-6 text-slate-800" />
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { useToast } from 'vue-toastification';
import { useAuth } from '../stores/AuthStore';
import { useBaskerStore } from '../stores/BasketStore';
import { useMaster } from '../stores/MasterStore';
import { PlusIcon } from '@heroicons/vue/24/solid';

const router = useRouter();

const masterStore = useMaster();

const baskerStore = useBaskerStore();
const authStore = useAuth();

const toast = useToast();

const emits = defineEmits(['checkOrUncheck']);

const props = defineProps({
    product: Object,
    mainProduct: Object,
    isLast: Boolean
});

const checked = ref(true);

const checkedItem = () => {
    checked.value = !checked.value;
    emits('checkOrUncheck', checked.value, props.product);
}

const showProductDetails = () => {
    if (props.product.quantity > 0) {
        router.push({ name: 'productDetails', params: { id: props.product.slug ? props.product.slug : props.product.id } })
    }
}
</script>
<style scoped>
/* Hide the default checkbox */
input[type="checkbox"] {
    appearance: none;
    -webkit-appearance: none;
    -moz-appearance: none;
    width: 22px !important;
    height: 22px !important;
    border: 1px solid #c4c4c4;
    outline: none;
    cursor: pointer;
    position: relative;
    background-color: white;
    border-radius: 3px;
    margin: 0px !important;

}

/* When checkbox is checked */
input[type="checkbox"]:checked {
    background-color: var(--primary-500);
    border-color: var(--primary-500);
}

input[type="checkbox"]:checked::after {
    content: "✔";
    color: white;
    font-size: 16px;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}
</style>
