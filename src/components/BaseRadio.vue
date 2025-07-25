<script setup>
const props = defineProps({
    label: String,
    name: String,
    id: String,
    value: String,
    checked: String,
    modelValue: {
        type: [String, Object],
        default: '',
        required: true,
    }
})

defineEmits([
    "update:modelValue"
])
</script>

<template>
    <div class="form-check">
        <input class="form-check-input" type="radio" :name="name" :id="id" :value="value" :checked="checked" @change="$emit('update:modelValue', $event.target.value)">
        <label class="form-check-label" :for="id">
            <slot></slot>
        </label>
    </div>
</template>

<style scoped></style>