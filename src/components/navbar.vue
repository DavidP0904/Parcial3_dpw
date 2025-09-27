<template>
  <nav class="navbar">
    <ul>
      <li>
        <router-link to="/">Inicio</router-link>
      </li>
      <li>
        <router-link to="/contador">Contador</router-link>
      </li>
    </ul>
  </nav>
</template>

<script>
export default {
  name: "Navbar",
};
</script>

<style scoped>
.navbar {
  background-color: #333;
  padding: 1rem;
}
.navbar ul {
  display: flex;
  list-style: none;
  margin: 0;
  padding: 0;
}
.navbar li {
  margin-right: 1rem;
}
.navbar a {
  color: white;
  text-decoration: none;
}
.navbar a.router-link-active {
  font-weight: bold;
  text-decoration: underline;
}
</style>
