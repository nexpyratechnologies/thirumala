<template>
    <div class="p-6 bg-white rounded-2xl border border-slate-200 mt-3">
        <form @submit.prevent="addressFormSubmit()">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div>
                    <label for="name" class="form-label mb-2"> {{ $t('Name') }}
                        <small class="text-red-500">*</small>
                    </label>
                    <input type="text" id="name" v-model="formData.name" :placeholder="$t('Enter name')" class="form-input"
                        :class="(errors && errors?.name) ? 'border-red-500' : 'border-slate-200'">
                    <span v-if="errors && errors?.name" class="text-red-500 text-sm">{{ errors?.name[0] }}</span>
                </div>
                <div>
                    <label for="name" class="form-label mb-2"> {{ $t('Country') }}</label>
                        <v-select :options="countries" label="name" :reduce="country => country.id"
                            v-model="formData.country_id" placeholder="Select Country" />
                        <span v-if="errors && errors['country_id']"
                            class="text-red-500 text-sm">{{ errors['country_id'][0] }}</span>
                </div>
                <div>
                    <label for="name" class="form-label mb-2">{{ $t('City') }}</label>
                        <v-select :options="cities" label="name" :reduce="city => city.id"
                            v-model="formData.city_id" placeholder="Select City" autofocus="off" />
                        <span v-if="errors && errors['city_id']"
                            class="text-red-500 text-sm">{{ errors['city_id'][0] }}</span>
                </div>
                <div>
                    <label for="Phone" class="form-label mb-2"> {{ $t('Phone') }}
                        <small class="text-red-500">*</small>
                    </label>
                    <div class="flex">
                        <span class="text-slate-700 text-base font-normal leading-normal bg-slate-100 p-2 border-y border-l rounded-tl-lg rounded-bl-lg flex items-center">
                            +{{ formData.phone_code || '00' }}
                        </span>
                        <input type="text" v-model="formData.phone"
                            placeholder="Enter phone number"
                            class="text-base font-normal w-full p-3 placeholder:text-slate-400 rounded-tr-lg rounded-br-lg border focus:border-primary outline-none"
                            :class="errors && errors['phone'] ? 'border-red-500' : 'border-slate-200'">
                    </div>
                    <span v-if="errors && errors?.phone" class="text-red-500 text-sm">{{ errors?.phone[0] }}</span>
                </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 mt-6">
                <div>
                    <label for="Area" class="form-label mb-2"> {{ $t('Area') }}
                        <small class="text-red-500">*</small>
                    </label>
                    <input type="text" id="Area" :placeholder="$t('Enter Area')" class="form-input" v-model="formData.area"
                        :class="errors && errors?.area ? 'border-red-500' : 'border-slate-200'">
                    <span v-if="errors && errors?.area" class="text-red-500 text-sm">{{ errors?.area[0] }}</span>
                </div>
                <div>
                    <label for="Flat" class="form-label mb-2"> {{ $t('Flat') }}</label>
                    <input type="text" id="Flat" :placeholder="$t('Enter Flat no')" value="" class="form-input"
                        v-model="formData.flat_no"
                        :class="errors && errors?.flat_no ? 'border-red-500' : 'border-slate-200'" />
                    <span v-if="errors && errors?.flat_no" class="text-red-500 text-sm">{{ errors?.flat_no[0] }}</span>
                </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 mt-6">
                <div>
                    <label for="address" class="form-label mb-2"> {{ $t('Address Line 1') }}
                        <small class="text-red-500">*</small>
                    </label>
                    <input type="text" id="address" v-model="formData.address_line" :placeholder="$t('Enter address 1')"
                        class="form-input"
                        :class="errors && errors?.address_line ? 'border-red-500' : 'border-slate-200'" />
                    <span v-if="errors && errors?.address_line" class="text-red-500 text-sm">{{ errors?.address_line[0]
                        }}</span>
                </div>
                <div>
                    <label for="address2" class="form-label mb-2"> {{ $t('Address Line 2') }}</label>
                    <input type="text" id="address2" v-model="formData.address_line2" :placeholder="$t('Enter address 2')"
                        value="" class="form-input"
                        :class="errors && errors?.address_line2 ? 'border-red-500' : 'border-slate-200'" />
                    <span v-if="errors && errors?.address_line2" class="text-red-500 text-sm">{{
            errors?.address_line2[0] }}</span>
                </div>
            </div>

            <div class="mt-4">
                <div class="text-slate-950 text-base font-medium leading-normal">
                    {{ $t('Address Tag') }}
                </div>

                <div class="flex justify-between items-center gap-2 mt-2 flex-wrap">
                    <div class="flex items-center gap-2">
                        <label for="home"
                            class="px-3 py-2 bg-white rounded-[42px] border flex gap-2 items-center text-slate-600 text-base font-normal leading-normal cursor-pointer has-[:checked]:border-primary has-[:checked]:text-primary">
                            <input type="radio" id="home" v-model="formData.address_type" name="tag" value="home"
                                class="radio-btn" :checked="formData.address_type === 'home'">
                            <span class="text-base font-normal">{{ $t('HOME') }}</span>
                        </label>

                        <label for="office"
                            class="px-3 py-2 bg-white rounded-[42px] border flex gap-2 items-center text-slate-600 text-base font-normal leading-normal cursor-pointer has-[:checked]:border-primary has-[:checked]:text-primary">
                            <input type="radio" id="office" v-model="formData.address_type" name="tag" value="office"
                                class="radio-btn" :checked="formData.address_type === 'office'">
                            <span class="text-base font-normal">{{ $t('OFFICE') }}</span>
                        </label>

                        <label for="other"
                            class="px-3 py-2 bg-white rounded-[42px] border flex gap-2 items-center text-slate-600 text-base font-normal leading-normal cursor-pointer has-[:checked]:border-primary has-[:checked]:text-primary">
                            <input type="radio" id="other" v-model="formData.address_type" name="tag" value="other"
                                class="radio-btn" :checked="formData.address_type === 'other'">
                            <span class="text-base font-normal">{{ $t('OTHER') }}</span>
                        </label>

                    </div>
                    <div class="flex items-center gap-2">
                        <input id="default" v-model="formData.is_default" name="default" type="checkbox" class="w-4 h-4"
                            :checked="formData.is_default" />
                        <label for="default" class="text-slate-500 text-sm font-normal leading-tight m-0">
                            {{ $t('Make it default address') }}
                        </label>
                    </div>

                    <button v-if="route.name != 'add-new-address'" type="submit"
                        class="px-8 py-2 bg-primary text-white rounded-[42px]">
                        {{ $t('Update') }}
                    </button>
                </div>
                <button v-if="route.name === 'add-new-address'" type="submit"
                    class="px-4 py-3 md:px-6 md:py-4 bg-primary text-white text-sm md:text-base rounded-[10px] mt-6">
                    {{ $t('Save') }}
                </button>
            </div>
        </form>
    </div>
</template>

<script setup>
import axios from 'axios';
import { onMounted, ref, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { useToast } from 'vue-toastification';
import { useAuth } from '../stores/AuthStore';
import ToastSuccessMessage from './ToastSuccessMessage.vue';

import { useMaster } from '../stores/MasterStore';
const master = useMaster();

const toast = useToast();
const route = useRoute();
const router = useRouter();
const authStore = useAuth();

const countries = ref([]);
const cities = ref([]);

const formData = ref({
    name: '',
    phone: '',
    country_id: '',
    city_id: '',
    area: '',
    phone_code: '',
    flat_no: '',
    post_code: '',
    address_line: '',
    address_line2: '',
    address_type: 'home',
    langitude: '',
    longitude: '',
    is_default: false
});

const errors = ref({});

const content = {
    component: ToastSuccessMessage,
    props: {
        title: 'Address Added',
        message: 'Address added successfully',
    },
};

onMounted(() => {
    fetchCountries();
});

watch(() => formData.value.country_id, () => {
    var findCountry = countries.value.find((country) => country.id == formData.value.country_id);
    formData.value.phone_code = findCountry?.phone_code
    fetchCities();
})

const fetchCountries = () => {
    axios.get('/countries').then((response) => {
        countries.value = response.data.data.countries
    })
}
const fetchCities = () => {
    axios.get('/country/' + formData.value.country_id + '/cities').then((response) => {
        cities.value = response.data.data.cities
    })
}

const addressFormSubmit = () => {
    axios.post('/address/store', formData.value, {
        headers: {
            'Authorization': authStore.token,
            'Accept': 'application/json',
            'Accept-Language': master.locale || 'en',
        }
    }).then(() => {
        formData.value = {};
        authStore.fetchAddresses();
        toast(content, {
            type: "default",
            hideProgressBar: true,
            icon: false,
            position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
            toastClassName: "vue-toastification-alert",
            timeout: 2000,
        });
        if (route.name === 'add-new-address') {
            router.push({ name: 'manage-address' })
        }
    }).catch((error) => {
        errors.value = error.response.data.errors
        toast.error(error.response.data.message, {
            position: master.langDirection === 'rtl' ? "bottom-right" : "bottom-left",
        });
    })
}

</script>

<style scoped>
.form-label {
    @apply text-slate-700 text-base font-normal leading-normal;
}

.form-input {
    @apply p-3 rounded-lg border focus:border-primary w-full outline-none text-base font-normal leading-normal placeholder:text-slate-400;
}

.formInputCoupon {
    @apply rounded-lg border border-slate-200 focus:border-primary w-full outline-none text-base font-normal leading-normal placeholder:text-slate-400;
}

.radio-btn {
    @apply w-4 h-4 border appearance-none border-slate-300 rounded-full checked:bg-primary ring-primary checked:outline-1 outline-offset-1 checked:outline-primary checked:outline transition duration-100 ease-in-out m-0;
}

.radioBtn2 {
    @apply w-4 h-4 border appearance-none border-slate-300 rounded-full checked:bg-primary ring-primary checked:outline-1 outline-offset-1 checked:outline-primary checked:outline transition duration-100 ease-in-out m-0;
}
</style>
