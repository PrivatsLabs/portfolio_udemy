<template>
  <div>
    <h2 class="text-3xl font-bold underline text-green-600">
   liste des projets
    </h2>

    <section v-if="pending">Loading...</section>
    <section v-if="error">Something went wrong...</section>
    <section v-if="data">Here we display the projects</section>


  </div>
</template>

<script setup>

const { error, pending, data } = await useFetch('https://api.github.com/users/piotr-jura-udemy/repos');

</script>