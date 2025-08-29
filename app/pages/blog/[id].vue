<template>
  <div>
    <h1>Blog Post {{ id }}</h1>
    <p>This is the blog post content.</p>
  </div>
</template>

<script setup>

const route = useRoute();

const id = route.params.id

</script>


