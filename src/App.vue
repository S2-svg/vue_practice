<template>
  <div>
   <Button @handleClick="eventClick">

   </Button>
  </div>
</template>

<script setup>
import Button from './components/ui/Button.vue';
const eventClick = () => {
  console.log("Hello world")
}

</script>

<style lang="scss" scoped>

</style>