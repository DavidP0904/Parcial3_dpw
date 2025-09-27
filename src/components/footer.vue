<template>
  <footer class="footer">
    <p>Acerca de: Proyecto de práctica Vue</p>
    <p>
      Redes Sociales:
      <a href="https://facebook.com" target="_blank">Facebook</a> |
      <a href="https://twitter.com" target="_blank">Twitter</a> |
      <a href="https://instagram.com" target="_blank">Instagram</a>
    </p>
    <p>&copy; 2025 Todos los derechos reservados</p>
  </footer>
</template>

<script>
export default {
  name: "Footer",
};
</script>

<style scoped>
.footer {
  background-color: #222;
  color: #fff;
  padding: 1rem;
  text-align: center;
}
.footer a {
  color: #4da3ff;
  margin: 0 0.5rem;
  text-decoration: none;
}
.footer a:hover {
  text-decoration: underline;
}
</style>
