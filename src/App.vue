<template>
  <!-- Navbar fixo no topo -->
  <Navbar />

  <!-- Conteúdo principal -->
  <main class="conteudo">
    <router-view />
  </main>

  <!-- Floating Contact (WPP, Insta, Telefone) -->
  <FloatingContact />

  <!-- Rodapé -->
  <footer class="rodape">
    <p>© 2025 Clínica OdontoBem — Todos os direitos reservados.</p>
  </footer>
</template>

<script setup>
import Navbar from './components/NavBar.vue'
import FloatingContact from './components/FloatingContact.vue'
</script>

<style>
/* Reset básico */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f8f9fb;
  color: #333;
  overflow-x: hidden;
}

#app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* Conteúdo principal */
.conteudo {
  flex: 1;
  padding-top: 80px; /* espaço para navbar fixo */
  padding-bottom: 60px; /* espaço para footer */
  max-width: 1200px;
  margin: 0 auto;
  padding-left: 20px;
  padding-right: 20px;
}

/* Rodapé */
.rodape {
  background-color: #007bff;
  color: white;
  text-align: center;
  padding: 15px 0;
  font-size: 0.95rem;
  box-shadow: 0 -2px 6px rgba(0,0,0,0.1);
}

/* Responsividade */
@media (max-width: 768px) {
  .conteudo {
    padding-top: 100px;
    padding-bottom: 70px;
  }
}
</style>
