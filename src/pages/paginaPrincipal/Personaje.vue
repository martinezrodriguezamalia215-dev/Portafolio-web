<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router';
import { personajes, type Personaje } from '../Productos/data';
import { ref } from 'vue';
import Button from '@/components/ui/button/Button.vue';
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuLabel,
  DropdownMenuSeparator,
  DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu'
import { Input } from '@/components/ui/input'
import { Heart, Search,  } from 'lucide-vue-next';
import { ShoppingCartMinus, } from '@lucide/vue';

const route = useRoute()

const router = useRouter()

const personaje = ref<Personaje | undefined>(
    personajes.find(per=> per.id === Number(route.params.id))
)

const toggleFav = () => {
  if (personaje.value) {
    personaje.value.fav = !personaje.value.fav;
  }
};

const toggleCesta = () => {
  if (personaje.value) {
    personaje.value.cesta = !personaje.value.cesta;
  }
};


</script>

<template>

     <div class="flex gap-1 p-4">
        <Button as-child>
            <RouterLink to="/Principal">Tienda</RouterLink>
        </Button> 

       

        <Button as-child class="ml-auto">
            <RouterLink to="/Cesta"><ShoppingCartMinus /></RouterLink>
        </Button>

        <Button as-child >
            <RouterLink to="/favoritos"><Heart /></RouterLink>
        </Button>

     </div>

   <div class="grid grid-cols-1 lg:grid-cols-2 items-center gap-12 w-full  mx-auto px-8 lg:px-16 py-8" v-if="personaje">
        <div>
        <h1 class="text-6xl font-black text-pink-900 mb-8 text-center"> 
            {{ personaje.nomen }}
        </h1>

        <div >
            
                    
            <div class=" bg-cerulean rounded-full text font-serif text-white px-4 py-5 mb-4">
                <p class=" text-xl  text-white text-center">
                 {{personaje.quote}}</p>
            </div>
            
            <p class="text-4xl font-semibold text-black ml-6">
                {{ personaje.precio }} €
            </p>
        </div>
        <div class="flex flex-row mt-7 gap-3">
            <div>
    
            <Button @click="toggleCesta">
                {{ personaje.cesta ? "Quitar de la cesta" : "Añadir a la cesta" }}
            </Button>
        </div>
        <div>
        
            <Button @click="toggleFav">
                {{ personaje.fav ? "♥ " : "♡ " }}
            </Button>

        </div>
        </div>
        
    </div>

            <figure class="figure-quote w-full aspect-square bg-willow rounded-full overflow-hidden">
      <img :src="`/imagenes/peluches/${personaje.imago}`" alt="" class="w-full h-full object-contain p-4" />
    </figure>

    

    </div>

       


</template>



<style scoped>

.figure-quote img {
  width: 100%;
  height: auto;
  max-width: 800px;
}
.figure-quote {
  display: flex;
  justify-content: center;
}

.titulus-quote {
  font-weight: 700;
  font-size: 1.875rem;
  line-height: 2.25rem;
  margin-bottom: 1.25rem;
}

@media (min-width: 1024px) {
  .titulus-quote {
    font-size: 3rem;
    line-height: 1;
  }
}

.arca-quote {
  background-color: rgb(239 68 68);
  padding: 1.25rem;
  border-radius: 0.5rem;
  cursor: pointer;
  border: 1px solid black;
  display: flex;
  justify-content: center;
  align-items: center;
  max-width: 48rem;
}
 
.quote {
  color: white;
  text-align: center;
  font-weight: 200;
  font-size: 1.8rem;
  line-height: 2.2rem;
  margin-bottom: 1.25rem; 
}
 
@media (min-width: 1024px) {
  .quote {
    font-size: 2.2rem;
    line-height: 2.5rem;
  }
}
 
.descriptione {
  font-size: 1.25rem;
  line-height: 1.75rem;
  font-weight: 300;
  margin-bottom: 2.5rem;
  max-width: 48rem;
}
 
@media (min-width: 1024px) {
  .descriptione {
    font-size: 1.5rem;
    line-height: 2rem;
  }
}
 
@media (min-width: 1024px) {
  .info-quote {
    max-width: 48rem;
  }
}

.figure-quote {
  display: flex;
  justify-content: center;
  min-width: min-content;
}

.figure-quote > img {
  object-fit: contain;
}
</style>

