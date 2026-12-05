<script setup lang="ts">
import Button from '@/components/ui/button/Button.vue';
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from '@/components/ui/dialog'
import { Input } from '@/components/ui/input'
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import { Heart } from '@lucide/vue';
import { useFavoritosStore } from '@/stores/useFavoritos';
import { storeToRefs } from 'pinia';
const dialogApertaEst = ref<boolean>(false)

const quaestio =ref<string>("")

const router = useRouter()

const cumKeyPresumEnter = (eventus: KeyboardEvent) => {
 if (eventus.key === "Enter"){
   const textusItinerans = quaestio.value.trim()

 if (textusItinerans.length > 0 && textusItinerans.endsWith("?") ){
    dialogApertaEst.value = false
    router.push({
      path: '/dubitatio',
      state: {quaestio: textusItinerans }
    }

    )

  

    
 } 
 }
}

const favoritosStore = useFavoritosStore ()
const {totalFavoritos} = storeToRefs(favoritosStore)

</script>

<template>
  <!-- Este apartado me divide el bloque "fondo-home" que es donde se ubican los links a las otras páginas. -->
  <div class="bg-black flex-gap 4 justify-center ">
 
  <Button  variant="domus" class="mr-2">
  <RouterLink to='/canvas'>Canvas</RouterLink>
  </Button>
     <Dialog
     :open="dialogApertaEst"
     @update:open="dialogApertaEst = $event"
     >
      <DialogTrigger as-child>
        <Button variant="domus" class="mr-2">
          Sí o no
        </Button>
      </DialogTrigger>
      <DialogContent class="sm:max-w-[425px] bg-domus-navy text-white border-domus-cyan">
        <DialogHeader>
          <DialogTitle>Pregúntame</DialogTitle>
          <DialogDescription class="text-gray-300" >
            No sigas con tus dudas, yo te responderé SÍ o NO.
          </DialogDescription>
        </DialogHeader>
          <div class="mt-4 ">
            <Input 
            class="bg-domus-navy-input text-white placeholder:text-gray-400" 
            placeholder="Escribe aquí tu pregunta..."
            v-model="quaestio"
            @keydown="cumKeyPresumEnter"
            />

          </div>
        
      </DialogContent>
     </Dialog>


    <Button  variant="domus" class="mr-2">
  <RouterLink to='/Pavlvs'>Pavlvs</RouterLink>
  </Button>
  
  
  <Button  variant="domus" class="mr-2">
    <RouterLink to='/Simpsons'>Simpsons</RouterLink>
  </Button>
  
  <Button  variant="domus" class="mr-2">
    <a href='https://catholic.net/'>Catholicnet</a>
  </Button>

  <Button  variant="default" class=" relative mr-2 bg-simpsons-red md:py-5 md:px-6 md:text-lg hover:bg-simpsons-red/80 transition-all">
     <RouterLink class="flex items-center gap-2" to=''>
      Favoritos
      <span class="absolute -top-1 -right-2 w-6.5 h-6.5 bg-yellow-400 text-black text-base font-bold rounded-full flex items-center justify-center">
        {{ totalFavoritos }}
      </span>
      <Heart class="w-5 h-5 fill-current "/>
     </RouterLink>
  </Button>

<!-- <Button variant="domus" class="mr-2" >
<RouterLink to='/dubitatio'>?</RouterLink>
</Button> -->

  </div>

  <div class ="bg-domus-navy h-screen text-white font-sans text-center flex flex-col items-center justify-center gap-4 fixed w-screen overflow-hidden" >
    
    <img class="absolute opacity-17" src="/imagines/Jesuitasdescalzoslogo.png"/>
    
    <h1 class= "gap-4 justify-center items-center text-5xl md:text-7xl  lg:text-8xl font-bold pb-5 md:pb-20 z-10 transition-all">
      <span class="text-domus-cyan">Diseño</span> Web y
      <br />
      Apps <span class="text-domus-cyan">Interactivas</span>
    </h1>
    <p class="text-lg md:tex-3xl transition-all">
      Enseñando a crear aplicaciones web.
    </p>
  </div>

    
  


    

</template>

<!-- <style scoped> -->
/* TODO ESTO ERA EL CÓDIGO DE DISEÑO CON CSS */
/* Esta orden determina el estilo visual de los objetos "fondo-home".
.fondo-home {
    background-color: rgb(21,21,21);
    height: 100vh;
    color: rgb(24,182,264);
}   
/* Este objeto de cóigo determina el estilo para los objetos tipo botones que sean un objeto tipo "Button". */
/* .botones > Button{
  background-color: rgb(24,182,246);
  margin-right: 0.5rem; 
   ; */
/* } */
/* Este objeto determina un estilo cuando un objeto de la clase "botones" y del tipo "button" se le pasa el cursor por encima. */
  /* .botones > Button:hover{
  background-color: rgba(24,182,246,0.7);
  
   
} */ */
    <!-- /* </style> */ -->

