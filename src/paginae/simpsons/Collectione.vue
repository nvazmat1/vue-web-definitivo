<script setup lang="ts">
import { Card, CardContent } from '@/components/ui/card'
import { ref } from 'vue'
import { characters, type Character } from './data'


const listaSimpsons = ref<Character[]>( characters.slice(0, 6) )

</script>

<template>
  <div class="mx-auto flex w-full max-w-page flex-col items-center pt-16">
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
      <CardContent class="flex flex-col items-center px-0 w-full gap-1">
        <img
          :src="`/imagines/simpsons/${character.imago}`"
          class="w-48 h-42 object-cover object-top mt-2 bg-simpsons-yellow border border-black rounded-t-md"
          :alt="character.nomen"
        >
        <h2 class="font-medium text-black text-lg">{{ character.nomen }}</h2>
      </CardContent>
    </Card>


      
</div>

  </div>
</template>
