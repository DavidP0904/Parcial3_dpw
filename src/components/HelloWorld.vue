<script setup>
import { ref } from 'vue'

defineProps({
  msg: String,
})

const count = ref(0)
</script>

<style scoped>
.read-the-docs {
  color: #888;
}
</style>
<template>
  <div class="hello">
    <h2>Contador: {{ count }}</h2>
    <button @click="increment">Incrementar +2</button>
    <button @click="decrement">Disminuir -2</button>
  </div>
</template>

<script>
export default {
  name: "HelloWorld",
  data() {
    return {
      count: 0,
    };
  },
  methods: {
    increment() {
      this.count += 2;
    },
    decrement() {
      this.count -= 2;
    },
  },
};
</script>

<style scoped>
.hello {
  text-align: center;
}
button {
  margin: 0.5rem;
  padding: 0.5rem 1rem;
  font-size: 1rem;
}
</style>

