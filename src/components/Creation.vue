<script setup>
import { ref } from 'vue';

const getImage = (folder, file) => {
  return new URL(`../assets/${folder}/${file}`, import.meta.url).href
}


const creations = ref([
  { title: 'Deep Earth', image: 'image-deep-earth.jpg' },
  { title: 'Night Arcade', image: 'image-night-arcade.jpg' },
  { title: 'Soccer Team VR', image: 'image-soccer-team.jpg' },
  { title: 'The Grid', image: 'image-grid.jpg' },
  { title: 'From Up Above VR', image: 'image-from-above.jpg' },
  { title: 'Pocket Borealis', image: 'image-pocket-borealis.jpg' },
  { title: 'The Curiosity', image: 'image-curiosity.jpg' },
  { title: 'Make It Fisheye', image: 'image-fisheye.jpg' }
]);
</script>

<template>
    <section>
        <div class="max-w-6xl mx-auto my-64 px-6 md:px-0 text-gray-800">

            <!-- Header -->
            <div class="flex justify-center md:justify-between mb-10">
                <h2 class="text-4xl md:text-5xl text-center md:text-left uppercase">
                    Our Creations
                </h2>

                <button class="hidden md:block px-10 py-2 font-bold tracking-widest uppercase border-2 border-black hover:bg-black hover:text-white">
                    See All
                </button>
            </div>

            <!-- Items -->
            <div class="flex flex-col md:flex-row md:flex-wrap space-y-6 md:space-y-0 md:gap-8 text-2xl text-white uppercase">

                <div 
                    v-for="(item, index) in creations" 
                    :key="index" 
                    class="group relative overflow-hidden md:w-[calc(25%-1.5rem)]"
                >
                    <img :src="getImage('desktop', item.image)"
                        :alt="item.title"
                        class="hidden md:block w-full transition duration-200 group-hover:scale-110"/>

                    <img :src="getImage('mobile', item.image)"
                        :alt="item.title"
                        class="w-full md:hidden"/>

                    <div class="absolute inset-0 bg-gradient-to-b from-transparent to-gray-800/80 group-hover:from-gray-200/50 group-hover:to-gray-400/50">
                        <h5 class="absolute bottom-4 md:bottom-8 px-6 md:px-10 w-52 transition duration-200 group-hover:scale-110 group-hover:text-black">
                            {{ item.title }}
                        </h5>
                    </div>
                </div>

            </div>

            <!-- Mobile Button -->
            <div class="flex justify-center mt-10 md:hidden">
                <button class="w-full px-10 py-2 font-bold tracking-widest uppercase border-2 border-black hover:bg-black hover:text-white">
                    See All
                </button>
            </div>

        </div>
    </section>
</template>