<script setup lang="ts">
import Input from '@/components/ui/input/Input.vue';
import { Select } from 'reka-ui/namespaced';


</script>


<template>
    <div class="flex justify-center items-start p-8">
        <div class="w-full max-w-4xl h-[80vh] bg-rosa rounded-2xl p-8 flex justify-center items-start mt-13">
            <section id="contactus" class="w-full py-12 bg-willow">

  <div class="container mx-auto max-w-5xl px-4">

    <h2 class="text-3xl font-bold text-gray-900 mb-8 text-center">Contacta con Batman</h2>
          
    <div class="flex flex-col lg:flex-row gap-8 items-center">

           

            <!-- Formulario -->
      <div class="w-full max-w-md mx-auto lg:max-w-none lg:w-1/2 ">
        <form  class="space-y-6 bg-humo p-8 rounded-lg shadow-lg aspect-square">
          <div class="space-y-2">
                  
            <Input label="Nombre" placeholder="Ingresa tu nombre" class=""/>

          </div>
                
          <div class="space-y-2">
              
            <Input label="Apellidos" placeholder="Ingresa tus apellidos" />

          </div>

          <div class="space-y-2">

            <Input label="Pago" placeholder="Ingresa el monto a pagar" />

            

          </div>

          <div class="space-y-2">

            

          </div>

          <div class="flex justify-center">
            <button type="submit" class="bg-rosa hover:bg-rosa-dark text-white font-bold py-2 px-4 rounded">
              Compra confirmada
            </button>
          </div>

        </form>
      </div>
    </div>
  </div>
</section>

<footer class="w-full bg-gray-900 text-gray-300 py-12">
   <div class="flex flex-col md:flex-row md:justify-around gap-8 max-w-3xl mx-auto">

    <div class="space-y-4 text-center md:text-left">

      <h3 class="text-xl font-bold text-white">Información de Contacto</h3>
            
        <div class="space-y-2">
          <p class="flex items-center gap-2 justify-center md:justify-start">

            +1 (555) 123-4567

          </p>
          <p class="flex items-center gap-2 justify-center md:justify-start">

            batman@wayneenterprises.com

          </p>
          <p class="flex items-center gap-2 justify-center md:justify-start">

            Wayne Manor, Gotham City

          </p>
        </div>
      </div>

      

              
        </div>
  </footer>
    </div>
  </div>

        
        
        
     
        
  
</template>



<style scoped>

</style>