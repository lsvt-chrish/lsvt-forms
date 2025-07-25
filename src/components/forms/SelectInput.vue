<script setup>

    const props = defineProps({
        list: {
            type: Array,
            default: []
        },
        label: {
            type: String,
            default: ''
        },
        for: {
            type: String,
            default: ''
        },
        id: {
            type: String,
            default: ''
        },
        modelValue: {
            type: String,
            default: ''
        }
    })

    const emit = defineEmits(['update:modelValue'])


</script>

<template>

    <label v-if="label" :for="id" class="font-bold"> {{ label }}</label>

    <select 
    v-bind="$attrs" 
    :value="modelValue"
    class="border rounded w-full py-1.5 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline form-select form-control"
    @change="$emit('update:modelValue', $event.target.value)">

        <option value="">Select</option>
        <option v-for="item in list" :value="Array.isArray(item) ? `${item[0]}: ${item[1]}` : item">{{ Array.isArray(item) ? item[1] : item }}</option>

    </select>

</template>