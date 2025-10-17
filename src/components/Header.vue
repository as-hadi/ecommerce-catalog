<template>
  <div class="header">
    <h1 id="logo">Fake E-Commerce</h1>
    <nav class="nav">
      <ul>
        <li class="link"><a href="">Home</a></li>
        <li class="link"><a href="">Men</a></li>
        <li class="link"><a href="">Women</a></li>
        <li class="link"><a href="">All Products</a></li>
      </ul>
    </nav>
  </div>
</template>

<script>

</script>

<style scoped>
.header {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-weight: bold;
  box-shadow: 0 2px 5px rgba(0,0,0,0.2);
  position: sticky;
  top: 0;
  background-color: rgb(0, 0, 0);
}

#logo {
  padding: 10px;
  color: white;
}

.nav {
  background-color: rgb(219, 219, 219);
  width: 100%;
}

.nav ul {
  display: flex;
  flex-direction: row;
  justify-content: center;
  gap: 40px;
  padding: 10px;
}

.link {
  list-style: none;
}

.link a {
  list-style: none;
  text-decoration: none;
  color: black;
}


</style>