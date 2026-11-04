<script setup lang="ts">
import { Card, CardContent } from '@/components/ui/card'
import { computed, ref } from 'vue';
import { characters, type Character } from './data';
import { useRouter } from 'vue-router';


const router = useRouter()


const inPagina = 6

const nuncPagina = ref(1)

const totalPaginae = Math.ceil(characters.length / inPagina)

const listaSimpsons = computed(() => {
  const inicio = (nuncPagina.value - 1) * inPagina
  const fin = inicio + inPagina
  return characters.slice(inicio, fin)
})

const ireAdPaginam = (pagina: number) => {
  if (pagina >= 1 && pagina <= totalPaginae) {
    nuncPagina.value = pagina
  }
}

const paginaNumeris: number[] = [...Array(totalPaginae) ].map((_, i) => i + 1)

</script>

<template>
  <div class="mx-auto flex w-full max-w-page flex-col items-center pt-16 pb-20">
    <div class="text-center">
      <h1 class="mb-10 text-3xl font-bold">
        The Simpsons Quote App
      </h1>
      <p class="mb-[5.5rem] text-2xl">
        Click on the quote of your favorite character
      </p>
    </div>


  <div class="grid grid-cols-2 md:grid-cols-3 gap-8 mx-auto">
    <Card 
    class="cursor-pointer h-[240px] w-[220px] hover:bg-simpsons-red hover:text-white transition-colors"
    v-for="character in listaSimpsons"
    :key="character.id"
    >
      <CardContent 
      @click="router.push(`/simpsons/gallery/${character.id}`)"

        class="flex flex-col items-center px-0 w-full gap-1"
        >
        <img
          :src="`/imagines/simpsons/${character.imago}`"
          class="w-48 h-42 object-cover object-top mt-2 bg-simpsons-yellow border border-black rounded-t-md"
          :alt="character.nomen"
        >
        <h2 class="font-medium text-black text-lg">{{ character.nomen }}</h2>
      </CardContent>
    </Card>
</div>

    <div class="mt-12 flex items-center justify-center gap-2">
    <button
      @click="ireAdPaginam(nuncPagina - 1)"
      :disabled="nuncPagina === 1"
      :class="[
         'px-4 py-2 rounded-md font-medium transition-colors',
        nuncPagina === 1 
          ? 'bg-gray-200 text-gray-400 cursor-not-allowed'
          : 'bg-simpsons-yellow hover:bg-simpsons-red hover:text-white'
      ]"

    >
      Anterior
    </button>

    <button
      v-for="pagina in paginaNumeris"
      @click="ireAdPaginam(pagina)"
      :class="[
      'w-10 h-10 rounded-md font-medium transition-colors',
      nuncPagina === pagina
        ? 'bg-simpsons-red text-white'
        : 'bg-simpsons-yellow hover:bg-simpsons-red hover:text-white'
      ]"  
    >
      {{ pagina }}

    </button>

    <button
      @click="ireAdPaginam(nuncPagina + 1)"
      :disabled="nuncPagina === totalPaginae"
       :class="
       ['px-4 py-2 rounded-md font-medium transition-colors',
        nuncPagina === totalPaginae
          ? 'bg-gray-200 text-gray-400 cursor-not-allowed'
          : 'bg-simpsons-yellow hover:bg-simpsons-red hover:text-white'
          ]"    
      >
      Siguiente
    </button>
  </div>

  </div>
</template>
