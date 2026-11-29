<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router';
import { personajes, type Personaje } from '../Productos/data';
import { ref } from 'vue';
import Button from '@/components/ui/button/Button.vue';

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


</script>

<template>
    <div class="flex flex-col lg:flex-row lg:justify-between lg:items-center gap-8 m-8"
        v-if="personaje"
    >
        <div>
        <h1 class="titulus-quote"> 
            {{ personaje.nomen }}
        </h1>

        <div >
            <p class="descriptione text font-serif">
                {{ personaje.descriptione }}
            </p>
                    
            <div class="arca-quote text font-serif">
                <p class="quote"> « {{personaje.quote}} »</p>
            </div>
        </div>
    </div>

        <figure class="figure-quote flex items-end grid-cols-1 bg-willow rounded-full">
         <img :src="`/imagenes/peluches/${personaje.imago}`" alt="" />
        </figure>

    <div class="fixed bottom-20 left-10 top-auto right-auto">
    
         <Button as-child>
            <RouterLink to="/Cesta">Cesta</RouterLink>
        </Button>
    </div>
    <div class="fixed bottom-20 left-30 top-auto right-auto">
    
        <Button @click="toggleFav">
            {{ personaje.fav ? "♥ Quitar de favoritos" : "♡ Añadir a favoritos" }}
        </Button>

    </div>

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

