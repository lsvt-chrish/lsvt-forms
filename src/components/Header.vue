<script setup>

const props = defineProps({
    image: {
        type: String,
        default: 'https://static.lightspeedvt.com/themer2-vt/341/images/vt__lsvt-header-logo1-158336A-12661928-A2D2-FF88-7267CF1A1B571A94.png'
    },
    class: {
        type: String,
    },
    id:{
        type: String,
    }
})

</script>

<template>

    <header
    v-bind="$attrs"
    :class="class"
    :id="id">
    <img :src="image" class="m-2" alt="logo">
    </header>


</template>

<style scoped>
    header{
        margin-bottom: 4rem;
        z-index: 1;
    }
</style>