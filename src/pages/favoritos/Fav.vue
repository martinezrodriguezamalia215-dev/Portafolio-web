<script setup lang="ts">
import Button from '@/components/ui/button/Button.vue';
import { Input } from '@/components/ui/input'
import { Search } from 'lucide-vue-next';
import {
  Card,
  CardContent,
  CardDescription,
  CardHeader,
  CardTitle,
} from '@/components/ui/card'
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuLabel,
  DropdownMenuSeparator,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu'
import { ref } from 'vue';
import { personajes } from '../Productos/data';
import { useRouter } from 'vue-router';

import { ShoppingCartMinus, } from '@lucide/vue';

const router = useRouter()


const listaPersonajes = ref(personajes)


</script>

<template>
<div>
    <div class="bg-crema w-full h-screen">
     
       
        <div class="flex items-centergap-1 p-4">
        <Button as-child>
            <RouterLink to="/Principal">Tienda</RouterLink>
        </Button> 

       <h1 class="flex-1 text-center text-3xl md:text-4xl font-extrabold bg-gradient-to-r from-aqua to-cerulean bg-clip-text text-transparent">
       ¡¡Tus productos favoritos!!
       </h1>

        <Button as-child class="ml-auto">
            <RouterLink to="/Cesta"><ShoppingCartMinus /></RouterLink>
        </Button>

       

     </div>


    <div class="bg-rosa mx-auto w-11/12 min-h-screen mt-4 p-2 content-start">
    
 <div 
 class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2 mx-auto"
 >
    <Card 
    class="bg-aqua w-[220px] h-auto m-2 cursor-pointer hover:bg-cerulean hover:text-white"
    v-for="personajes in listaPersonajes.filter((p) => p.fav)"
    :key="personajes.id"
    
    >
        <CardHeader class="pb-2">
            <CardTitle class="text-xl font-black text-pink-900">{{ personajes.nomen }}</CardTitle>
        </CardHeader>
        <CardContent 
        @click="router.push(`/personaje/${personajes.id}`)"
        class="pt-0 px-0">
            <img
            :src="`/imagenes/peluches/${ personajes.imago}`"
            class="w-full aspect-square object-contain bg-crema rounded-b-md"
            />

            <p class="text-lg font-semibold text-black ml-6">{{ personajes.precio }} €</p>
        </CardContent>
    </Card>
    <div 
    v-if="listaPersonajes.filter((p) => p.fav).length === 0"
    class="col-span-full"
    >
        <p class="text-cyan-100 text-center">Aún no tienes favoritos</p>
    </div>
        
      
 </div>

 
    
    </div>

       
    </div>

    </div>


</template>



<style scoped>

</style>