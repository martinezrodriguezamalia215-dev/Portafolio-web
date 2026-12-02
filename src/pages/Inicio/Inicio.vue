<script setup lang="ts">

import { Button } from '@/components/ui/button'

import {
  Carousel,
  CarouselContent,
  CarouselItem,
  CarouselNext,
  CarouselPrevious,
} from '@/components/ui/carousel'
import Autoplay from 'embla-carousel-autoplay'

const imagenes = [
  '/imagenes/peluches/claire.png',
  '/imagenes/peluches/luffy.png',
  '/imagenes/peluches/racoon.png',
  '/imagenes/peluches/maki.png',
  '/imagenes/peluches/the boss.png',
  
]

const autoplay = Autoplay({
  delay: 3000,              
  stopOnMouseEnter: true,   
  stopOnInteraction: false,  
})
</script>



<template>
  
  <div class="min-h-screen bg-yellow-100 flex flex-col items-center px-8 py-4">
    
 
  <div class="w-full max-w-6xl mx-auto flex items-center justify-between py-8 gap-4">
     <h1 class="text-5xl font-black text-pink-900">Los peluches frikis de Amalia</h1>
      <img src="/imagenes/peluches/logo.png" alt="Logo" class="w-90 h-90 object-contain " />

    
  </div>

  
  <div class="grid grid-cols-2 gap-x-8 w-full max-w-[1400px] mx-auto items-center flex-1">
    <div class="bg-willow aspect-square w-full rounded-3xl overflow-hidden
              border-4 border-white/70 shadow-xl">
  <Carousel
    class="w-full h-full"
    :opts="{ loop: true }"
    :plugins="[autoplay]"
  >
    <CarouselContent class="ml-0 h-full">
      <CarouselItem
        v-for="(img, index) in imagenes"
        :key="index"
        class="pl-0 basis-full h-full"
      >
        <img :src="img" alt="" class="w-full h-full object-contain p-4" />
      </CarouselItem>
    </CarouselContent>
    <CarouselPrevious class="left-4" />
    <CarouselNext class="right-4" />
  </Carousel>
</div>
    
   
      <div class="flex flex-col items-center">
    
        <Button as-child class=" text-white hover:bg-cerulean/80 mt-3 px-8 py-6 text-lg mb-4 ">
            <RouterLink to="/Principal">Tienda</RouterLink>
        </Button>


        <div class="bg-willow p-6 w-40px h-40px">
    <p class="text-xl text-gray-700 text-center sm:text-lg md:text-xl lg:text-2xl">
      
Peluches inspirados en los personajes más cohnocidos de series, videojuegos, animes... Hechos a mano para poner todo el cariño posible en esos detalles que los hacen a cada uno de ellos tan único, y siendo estos los motivos por el que al final les cogemos un cariño especial. Cada pieza está confeccionada con dedicación, utilizando materiales de calidad y poniendo especial atención en los acabados para ofrecer un producto único y lleno de personalidad.
Además , tambien se pueden encontrar algunos de mis personajes originales con historias propias y diseños especiales.

    </p>

    
  </div>
</div>
      </div>

  
  </div>

  



    
 
  
  

</template>


<style scoped>

</style>