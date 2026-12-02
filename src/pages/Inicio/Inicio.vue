<script setup lang="ts">
import { Button } from '@/components/ui/button'

</script>

<template>
  
  <div class="min-h-screen bg-yellow-100 flex flex-col items-center px-8 py-4">

  <!-- Encabezado -->
  <div class="flex flex-col items-center gap-2 mb-4">
    <h1 class="font-bold text-lg">Título aquí</h1>
      <Button as-child>
            <RouterLink to="/Principal">Tienda</RouterLink>
        </Button>
  </div>

  <!-- Dos cuadros -->
  <div class="grid grid-cols-2 gap-12 w-full max-w-6xl flex-1">
    <div class="bg-willow"></div>
    <div class="bg-willow"></div>
  </div>

</div>
    
 
  
  

</template>


<style scoped>

</style>