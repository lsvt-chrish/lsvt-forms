<script setup>
import { RouterLink, RouterView } from 'vue-router'
import Header from './components/Header.vue';
</script>

<template>
  <!-- <header class="w-100 d-flex justify-content-center">
    <img alt="LightSpeed VT logo" class="logo" src="https://static.lightspeedvt.com/themer2-vt/341/images/vt__lsvt-header-logo1-158336A-DD0A941D-9157-3D37-CB1568CD7A4236BF.png" width="50%" />
    <div class="wrapper">
      <nav>
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/consulting-agreements">Consulting Agreements</RouterLink>
      </nav>
    </div>
  </header> -->

  <RouterView />
</template>

<style scoped>
.header{
  position: sticky;
  top: 0;
  background-color: #12355a;
}

</style>
