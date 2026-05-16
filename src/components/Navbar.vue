<script setup>
import { ref } from 'vue';

const isMenuOpen = ref(false);

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};
</script>

<template>
  <section
    class="relative w-full md:h-96 h-[500px] bg-no-repeat bg-cover bg-center bg-[url(assets/mobile/image-hero.jpg)] md:bg-[url(assets/desktop/image-hero.jpg)]"
  >
    <div
      class="max-w-6xl mx-auto px-6 py-12"
      style="container-type: inline-size;"
    >
      <nav class="flex justify-between items-center font-bold text-white relative z-50">
        
        <img src="../assets/logo.svg" alt="logo" class="h-6" />

        <div class="hidden md:flex h-10 items-center font-sans space-x-6">
            <div class="group">
                <a href="#">About</a>
                <div class="h-0.5 w-0 bg-white group-hover:w-full transition-all duration-300"></div>
            </div>
            <div class="group">
                <a href="#">Careers</a>
                <div class="h-0.5 w-0 bg-white group-hover:w-full transition-all duration-300"></div>
            </div>
            <div class="group">
                <a href="#">Events</a>
                <div class="h-0.5 w-0 bg-white group-hover:w-full transition-all duration-300"></div>
            </div>
            <div class="group">
                <a href="#">Products</a>
                <div class="h-0.5 w-0 bg-white group-hover:w-full transition-all duration-300"></div>
            </div>
            <div class="group">
                <a href="#">Support</a>
                <div class="h-0.5 w-0 bg-white group-hover:w-full transition-all duration-300"></div>
            </div>
        </div>

        <button @click="toggleMenu" class="md:hidden focus:outline-none">
          <img v-if="isMenuOpen" src="../assets/icon-close.svg" alt="Close Menu" class="w-6 h-6" />
          <img v-else src="../assets/icon-hamburger.svg" alt="Open Menu" class="w-6 h-6" />
        </button>

      </nav>

      <div class="relative z-10 mx-2 mt-10 text-white border border-white p-6 max-w-md">
          <h1 class="text-3xl md:text-5xl font-thin uppercase tracking-widest">
              Immersive experiences that deliver
          </h1>
      </div>
    </div>

    <div 
        v-show="isMenuOpen" 
        class="absolute top-0 left-0 w-full h-[890px] bg-black text-white px-6 py-12 md:hidden z-40 flex flex-col"
    >
        <div class="flex justify-between items-center mb-40">
            <img src="../assets/logo.svg" alt="logo" class="h-6" />
            </div>

        <ul class="flex flex-col space-y-6 text-3xl font-light uppercase tracking-widest">
            <li><a href="#" @click="toggleMenu" class="hover:text-gray-400">About</a></li>
            <li><a href="#" @click="toggleMenu" class="hover:text-gray-400">Careers</a></li>
            <li><a href="#" @click="toggleMenu" class="hover:text-gray-400">Events</a></li>
            <li><a href="#" @click="toggleMenu" class="hover:text-gray-400">Products</a></li>
            <li><a href="#" @click="toggleMenu" class="hover:text-gray-400">Support</a></li>
        </ul>
    </div>

  </section>
</template>