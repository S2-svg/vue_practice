<template>
    <div>
        <h1 class="text-2xl font-bold mb-4">Post Card</h1>
        <div class="bg-white rounded-lg shadow-md p-4 border">
          <p>{{ user.username }}</p>
          <p>{{ user.date }}</p>
          <p>{{ user.caption }}</p>
          <p>{{ user.likes }}</p>
          <button @click="handleLike">Like</button>
        </div>
           
    </div>
</template>

<script setup>
const user = defineProps({
  username: String,
  date: String,
  desc: String,
  likes: Number
  
});

const emit = defineEmits(['like'])

const handleLike = () => {
  emit('like')
}

</script>

<style lang="scss" scoped>

</style>