<script setup lang="ts">
import Button from '@/components/ui/button/Button.vue';
import { Input } from '@/components/ui/input'
import { Heart, Search,} from 'lucide-vue-next';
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
import {computed } from 'vue'


const router = useRouter()


const listaPersonajes = ref(personajes)



const busqueda = ref('')

const categoriaSeleccionada = ref('Todas')
const normalizar = (texto: string) =>
  texto.normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase().trim()

const personajesFiltrados = computed(() =>
  listaPersonajes.value.filter((p) => {
    const coincideNombre = normalizar(p.nomen).includes(normalizar(busqueda.value))
    const coincideCategoria =
      categoriaSeleccionada.value === 'Todas' ||
      p.categoria === categoriaSeleccionada.value
    return coincideNombre && coincideCategoria
  })
)







</script>


<template>
    <div class="bg-crema w-full min-h-screen text-3xl">
        
        <div class="flex gap-1 p-4">
        <Button as-child>
            <RouterLink to="/Inicio">Inicio</RouterLink>
        </Button> 

        <div class="flex w-[95%] ml-4 items-center gap-2 ">
            <Input v-model="busqueda" type="search"placeholder="Quiero a..." class="flex-1 bg-willow opacity-80"/>
            <Button type="submit" class="bg-cerulean hover:bg-aqua hover:text-black">
              <Search />
            </Button>
        </div>

          <div class="flex w-[80%] ml-4 items-center gap-2 ">
            <DropdownMenu>
                <DropdownMenuTrigger>
                    <Button type="submit" class="bg-cerulean hover:bg-aqua hover:text-black">
                                        {{ categoriaSeleccionada == 'Todas' ? "Categorías" : categoriaSeleccionada }}

                    </Button>
                
                </DropdownMenuTrigger>
                <DropdownMenuContent>
                    <DropdownMenuLabel>Categorías</DropdownMenuLabel>
                    <DropdownMenuSeparator />
                    <DropdownMenuItem @click="categoriaSeleccionada = 'Todas'">Todas</DropdownMenuItem>
                    <DropdownMenuItem @click="categoriaSeleccionada = 'Videojuegos'">Videojuegos</DropdownMenuItem>
                    <DropdownMenuItem @click="categoriaSeleccionada = 'Animes'">Animes</DropdownMenuItem>
                    <DropdownMenuItem @click="categoriaSeleccionada = 'Películas'">Películas</DropdownMenuItem>
                    <DropdownMenuItem @click="categoriaSeleccionada = 'OCs'">OCs</DropdownMenuItem>
                </DropdownMenuContent>
            </DropdownMenu>
        </div>

        <Button as-child class="ml-auto">
            <RouterLink to="/Cesta"><ShoppingCartMinus /></RouterLink>
        </Button>

        <Button as-child >
            <RouterLink to="/favoritos"><Heart /></RouterLink>
        </Button>

     </div>
    
        <span class="flex ml-8 ">
            <h1>Aqui estan todos los productos disponibles</h1>
        </span>
    
<div class="bg-rosa mx-auto w-11/12 min-h-screen mt-4 p-2 content-start">
    
 <div 
 class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2 mx-auto"
 >

 <p v-if="personajesFiltrados.length === 0" class="text-center p-4">
  No se encontró ningún personaje 
</p>
    <Card 
    class="bg-aqua w-[220px] h-auto m-2 cursor-pointer hover:bg-cerulean hover:text-white"
    v-for="personajes in personajesFiltrados"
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
        
        
      
 </div>

 
    
    </div>

        
           

        



    </div>
    
     

</template>


<style scoped>

</style>