<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { Heart } from '@lucide/vue'
import { Button } from '@/components/ui/button'
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from '@/components/ui/dialog'
import { Input } from '@/components/ui/input'
import { useFavoritosStore } from '@/stores/useFavoritos'
import { storeToRefs } from 'pinia'

const dialogApertaEst = ref<boolean>(false)
const quaestio = ref<string>("")

const router = useRouter()

const adIndecisionem = () => {
  const textusItinerans = quaestio.value.trim()

  if (textusItinerans.length > 0 && textusItinerans.endsWith('?')) {
    dialogApertaEst.value = false
    void router.push({
      path: '/indecision',
      state: { quaestio: textusItinerans },
    })
  }
}

const favoritosStore = useFavoritosStore()
const { totalFavoritos } = storeToRefs(favoritosStore)


</script>

<template>

  <div class="bg-domus-navy h-screen text-white font-sans text-center flex flex-col items-center justify-center gap-12 fixed w-screen overflow-hidden">
      <img class="absolute opacity-20" src="/imagines/tonitrui.png"/>
      <h1 class="text-5xl md:text-7xl lg:text-8xl font-bold pb-5 z-10 transition-all">
        <span class="text-domus-cyan">Diseño</span> Web y
        <br>
        Apps <span class="text-domus-cyan">Interactivas</span>

        
      </h1>
      <p class="text-lg md:text-2xl transition-all">
        Aprendiendo a crear aplicaciones web
      </p>


    <div class="scale-z-10 flex items-center justify-center">
      <!--<Button a-child variant="domus" class="mr-2">
         <RouterLink to="/indecision">Sí o no</RouterLink>
       </Button>-->
             <Button a child variant="domus" class="mr-2">
                <RouterLink to="/canvas">Canvas</RouterLink>
                </Button>

                <Dialog 
                  :open="dialogApertaEst" 
                  @update:open="dialogApertaEst = $event"
                >
              <DialogTrigger as-child>
                <Button a-child variant="domus" class="mr-2">
                  Sí o No
                </Button>
              </DialogTrigger>
              <DialogContent class="sm:max-w-[425px] bg-domus-navy text-white border-domus-cyan">
                <DialogHeader>
                  <DialogTitle class="text-white">Pregúntame</DialogTitle>
                  <DialogDescription class="text-gray-300">
                    No sigas con tus dudas, yo te responderé SÍ O NO.
                  </DialogDescription>
                </DialogHeader>
                
                <div class="mt-4">
                  <Input class="bg-domus-navy-input text-white placeholder:text-gray-400" placeholder="Escribe aquítu pregunta..."
                    v-model="quaestio"
                    @keydown.enter.prevent="adIndecisionem"
                  />
                  
                </div>
              </DialogContent>
          </Dialog>
     
       <Button a child variant="domus" class="mr-2">
         <RouterLink to="/batman">Batman</RouterLink>
        </Button>

       <Button a child variant="domus" class="mr-2">
         <RouterLink to="/simpsons">Simpsons</RouterLink>
       </Button>

       <Button a child variant="domus" class="mr-2">
         <a href="https://www.upv.es">UPV</a>
       </Button>

        <Button type="button" variant="domus" class="mr-2 bg-simpsons-red transition-all hover:bg-simpsons-red/80">
          <RouterLink to="" class="flex items-center gap-2">
          <Heart class="h-5 w-5 fill-current text-white" />
          Favoritos
          <span class="absolute -top-3 -right-2 w-6.5 h-6.5 bg-yellow-400 text-black text-base font-bold rounded-full flex items-center justify-center">
            {{ totalFavoritos }}
          </span>
          </RouterLink>
        </Button>
       

    </div>
  </div>
</template>
