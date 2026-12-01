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
import { Heart,  } from 'lucide-vue-next';
import {computed } from 'vue'


const router = useRouter()

const productosCesta = computed(() =>
  listaPersonajes.value.filter((p) => p.cesta)
)
const total = computed(() =>
  productosCesta.value.reduce((suma, p) => suma + Number(p.precio), 0)
)


const listaPersonajes = ref(personajes)



</script>

<template>
<div class="bg-crema w-full h-screen">

      
    <div class="flex gap-1 p-4">
        <Button as-child>
            <RouterLink to="/Principal">Tienda</RouterLink>
        </Button> 

       
       <h1 class="flex-1 text-center text-3xl md:text-4xl font-extrabold bg-gradient-to-r from-cerulean to-aqua bg-clip-text text-transparent">
       ¡¡Tus productos listos para comprar!!
       </h1>


        <Button as-child class="ml-auto">
            <RouterLink to="/favoritos"><Heart /></RouterLink>
        </Button>

     </div>

<div class="bg-rosa mx-auto w-11/12 min-h-screen mt-4 p-2 content-start">
    
 <div 
 class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2 mx-auto"
 >
    
     <Card 
    class="bg-aqua w-[220px] h-auto m-2 cursor-pointer hover:bg-cerulean hover:text-white"
    v-for="personajes in listaPersonajes.filter((p) => p.cesta)"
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
    v-if="listaPersonajes.filter((p) => p.cesta).length === 0"
    class="col-span-full"
    >
        <p class="text-cyan-100 text-center ">Aún no tienes ningún producto en la cesta</p>
    </div>
        
       
 </div>


<Button as-child class="bg-cerulean hover:bg-vino oppacity-70 ml-2 ">
    <RouterLink :to="{ path: '/Comprar', query: { total: total } }">Comprar</RouterLink>
</Button>
<div v-if="productosCesta.length > 0" class="flex justify-end p-4">
  <p class="text-2xl font-black text-black">
    Total: {{ total.toFixed(2) }} €
  </p>
</div>
 <p></p>
    
</div>
       
</div>
</template>

<style scoped>

</style>