<template>
  <div class="contador">
    <h1>Página de Contador</h1>
    <HelloWorld />
  </div>
</template>

<script>
import HelloWorld from "../components/HelloWorld.vue";

export default {
  name: "Contador",
  components: {
    HelloWorld,
  },
};
</script>

<style scoped>
.contador {
  text-align: center;
  padding: 2rem;
}
</style>
