<template>
  <button @click="handleClick()"  class="py-4 px-8 bg-teal-500 rounded-xl text-white ">Click me</button>
</template>

<script setup>
  import { defineEmits } from 'vue';
  const emit = defineEmits(['handleClick']);

  const handleClick = () => {
    emit('handleClick');
  }
</script>


<style lang="scss" scoped></style>
