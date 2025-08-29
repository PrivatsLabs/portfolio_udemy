<template>
  <div class="container mx-auto max-w-2xl">
    <header class="flex justify-between items-center p-4 mt-2">

      <div>
        <NuxtLink to="/" class="text-xl font-semibold p-2 hover:bg-gray-200">Privat's Labs </NuxtLink>
      </div>

      <Menu />

    </header>
    <main class="p-4">
      <slot />
    </main>
    <footer>
      <p>&copy; 2025 My Portfolio</p>
    </footer>
  </div>
</template>

<style scoped>

*{

  box-sizing: border-box;
  font-family: Poppins, sans-serif;
}

footer {
  text-align: center;
  padding: 1rem;
  background: #f8f8f8;
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  font-family: Impact, Haettenschweiler, 'Arial Narrow Bold', sans-serif;
}
</style>
