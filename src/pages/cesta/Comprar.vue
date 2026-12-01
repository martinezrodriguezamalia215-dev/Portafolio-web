<script setup lang="ts">
import Input from '@/components/ui/input/Input.vue';
import { Select } from 'reka-ui/namespaced';
import { ShoppingCartMinus } from '@lucide/vue';

import { ref, computed } from 'vue'
import { CreditCard, Landmark, Banknote, Wallet } from 'lucide-vue-next'

const metodoPago = ref('')

const metodos = [
  { id: 'tarjeta', nombre: 'Tarjeta de crédito/débito', icono: CreditCard },
  { id: 'paypal', nombre: 'PayPal', icono: Wallet },
]

const tarjeta = ref({ numero: '', titular: '', caducidad: '', cvv: '' })


const puedePagar = computed(() => {
  if (!metodoPago.value) return false
  if (metodoPago.value === 'tarjeta') {
    const t = tarjeta.value
    return !!(t.numero && t.titular && t.caducidad && t.cvv)
  }
  return true
})

const pagar = () => {
  // Aquí iría la lógica real (vaciar cesta, redirigir, etc.)
  alert(`Pedido realizado con: ${metodoPago.value}`)
}

import { useRoute } from 'vue-router'
const route = useRoute()
const total = Number(route.query.total)

</script>


<template>
    <div class="flex justify-center items-start p-8">
        <div class="w-full max-w-4xl h-[90vh] bg-rosa rounded-2xl p-8 flex justify-center items-start mt-13">
          
  <div class="container mx-auto max-w-5xl px-4">

    <h2 class="text-3xl font-bold text-gray-900 mb-8 text-center">Ya casi está listo</h2>
          
    <div class="flex flex-col lg:flex-row gap-8 items-center">

           

           
      <div class="w-full mx-auto ">
        <form  class=" bg-humo p-8 rounded-lg shadow-lg aspect-square ">
          
                

 <div class="bg-willow rounded-2xl p-6 w-full max-w-xl mx-auto">
  <h2 class="text-2xl font-black text-black mb-4">Método de pago</h2>

  <div class="flex flex-col gap-3">
    <label
      v-for="m in metodos"
      :key="m.id"
      class="flex items-center gap-3 p-4 rounded-xl border-2 cursor-pointer bg-crema text-black transition"
      :class="metodoPago === m.id ? 'border-cerulean bg-aqua' : 'border-transparent hover:border-cerulean'"
    >
      <input type="radio" name="metodoPago" :value="m.id" v-model="metodoPago" class="accent-cerulean" />
      <component :is="m.icono" class="w-6 h-6" />
      <span class="text-lg font-semibold">{{ m.nombre }}</span>
    </label>
  </div>

  <!-- Detalles según el método elegido -->
  <div v-if="metodoPago === 'tarjeta'" class="mt-4 flex flex-col gap-3">
    <input v-model="tarjeta.numero" placeholder="Número de tarjeta" maxlength="19"
      class="p-3 rounded-lg bg-crema text-black text-lg" />
    <input v-model="tarjeta.titular" placeholder="Titular"
      class="p-3 rounded-lg bg-crema text-black text-lg" />
    <div class="flex gap-3">
      <input v-model="tarjeta.caducidad" placeholder="MM/AA" maxlength="5"
        class="p-3 rounded-lg bg-crema text-black text-lg w-1/2" />
      <input v-model="tarjeta.cvv" placeholder="CVV" maxlength="4" type="password"
        class="p-3 rounded-lg bg-crema text-black text-lg w-1/2" />
    </div>
  </div>

  <p v-else-if="metodoPago === 'paypal'" class="mt-4 text-lg text-black">
    Te redirigiremos a PayPal para completar el pago.
  </p>
  

 
  <div class="flex items-center justify-between mt-6">
    <p class="text-2xl font-black text-black">Total: {{ total.toFixed(2) }} €</p>
    <button
      :disabled="!puedePagar"
      @click="pagar"
      class="px-6 py-3 rounded-xl text-white font-bold bg-cerulean hover:opacity-90 disabled:opacity-40 disabled:cursor-not-allowed"
    >
      Pagar ahora
    </button>
  </div>
</div>



        </form>
      </div>
    </div>
  </div>


<footer class="w-full bg-vino text-gray-300 py-10 rounded-4xl flex">
   <div class="flex flex-col md:flex-row md:justify-around gap-8 max-w-3xl mx-auto">

    <div class="space-y-4 text-center md:text-left">

      <h3 class="text-xl font-bold text-white">Si tienes alguna pregunta...</h3>
            
        <div class="space-y-2">
          
          <p class="flex items-center gap-2 justify-center md:justify-start">

            informacion@peluches.com

          </p>
          <p class="flex items-center gap-2 justify-center md:justify-start font-semibold">

            Amalia Martinez

            
          </p>

          

          
        </div>

        
        

      </div>

      

              
        </div>
  </footer>

  <div>
        
        <Button as-child class="bg-cerulean hover:bg-cerulean/90 ml-auto" >
            <RouterLink to="/Cesta"><ShoppingCartMinus /></RouterLink>
        </Button>  
        
    </div>
    
    </div>
   
  </div>

      

        
        
     
        
  
</template>



<style scoped>

</style>