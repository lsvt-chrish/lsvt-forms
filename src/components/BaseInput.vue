<script setup>

const props = defineProps({
    label: {
        type: String,
        default: ''
    },
    for: {
        type: String,
        default: ''
    },
    class: {
        type: String,
        default: 'border rounded w-full py-2 px-3 leading-tight focus:outline-none focus:shadow focus:shadow-golds-yellow mt-2'
    },
    id: {
        type: String,
        default: ''
    },
    placeholder: {
        type: String,
        default: ''
    },
    modelValue: {
        type: [String, Number],
        default: '',
        required: true,
    }
})

defineEmits([
    'update:modelValue',
])

</script>

<template>

    <label v-if="label" class="font-bold"> {{ label }}</label>
    <input 
    v-bind="$attrs"
    :class="class"
    :id="id"
    :placeholder="placeholder"
    :value="modelValue"
    @input="$emit('update:modelValue', $event.target.value)">

</template>