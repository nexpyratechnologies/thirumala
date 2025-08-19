<template>
    <div class="main-container py-6">
        <div class="faq-item pb-4">
            <div class="font-bold text-lg text-slate-800">
                What is the return policy?
            </div>
            <div class="mt-2 text-slate-600">
                Our return policy allows returns within 30 days of delivery. Items must be in original condition.
            </div>
        </div>
        <div class="faq-item pb-4">
            <div class="font-bold text-lg text-slate-800">
                How do I track my order?
            </div>
            <div class="mt-2 text-slate-600">
                You can track your order using the tracking link in the confirmation email or by logging into your account.
            </div>
        </div>
        <div class="faq-item pb-4">
            <div class="font-bold text-lg text-slate-800">
                What payment methods do you accept?
            </div>
            <div class="mt-2 text-slate-600">
                We accept all major credit cards, PayPal, and bank transfer.
            </div>
        </div>
        <div class="faq-item pb-4">
            <div class="font-bold text-lg text-slate-800">
                How do I reset my password?
            </div>
            <div class="mt-2 text-slate-600">
                You can reset your password by going to the login page and clicking on the "Forgot password" link.
            </div>
        </div>
        <div class="faq-item pb-4">
            <div class="font-bold text-lg text-slate-800">
                How do I change my shipping address?
            </div>
            <div class="mt-2 text-slate-600">
                You can change your shipping address by going to the "My Account" page and clicking on the "Edit" button next to your address.
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const content = ref({});

onMounted(() => {
    // fetchData();
    window.scrollTo(0, 0);
});

const fetchData = () => {
    axios.get('/legal-pages/'+slug).then((response) => {
        content.value = response.data.data.content;
    });
}

</script>
