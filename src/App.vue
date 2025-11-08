<template>
  <div id="app">
    <div class="container">
      <img src="/vite.svg" class="logo" alt="Vite logo" />
      <h1>{{ message }}</h1>
      <p>Vue 3 + Vite + Docker環境へようこそ!</p>
      <button @click="count++">カウント: {{ count }}</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      message: 'Hello Vue 3!',
      count: 0
    }
  }
}
</script>

<style scoped>
.container {
  text-align: center;
  padding: 2rem;
}

.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}

.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}

h1 {
  font-size: 3.2em;
  line-height: 1.1;
  color: #42b883;
}

button {
  border-radius: 8px;
  border: 1px solid transparent;
  padding: 0.6em 1.2em;
  font-size: 1em;
  font-weight: 500;
  font-family: inherit;
  background-color: #42b883;
  color: white;
  cursor: pointer;
  transition: border-color 0.25s;
  margin-top: 1rem;
}

button:hover {
  border-color: #42b883;
  background-color: #35a372;
}

button:focus,
button:focus-visible {
  outline: 4px auto -webkit-focus-ring-color;
}
</style>
