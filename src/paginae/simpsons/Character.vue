<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { characters } from './data'
import { CheckIcon, ChevronsUpDownIcon } from '@lucide/vue'
import { cn } from '@/lib/utils'
import { Button } from '@/components/ui/button'

import {
  Command,
  CommandEmpty,
  CommandGroup,
  CommandInput,
  CommandItem,
  CommandList,
} from '@/components/ui/command'
import {
  Popover,
  PopoverContent,
  PopoverTrigger,
} from '@/components/ui/popover'



const route = useRoute()
const router = useRouter()

const simpsons = characters.map((char) => ({
  value: String(char.id),
  label: char.nomen,
}))

const open = ref(false)
const value = ref(typeof route.params.id === 'string' ? route.params.id : '')

watch(
  () => route.params.id,
  (newId) => {
    value.value = typeof newId === 'string' ? newId : ''
  },
)

const selectedLabel = computed(() => {
  if (!value.value) return 'Select un personaje...'
  return simpsons.find((simpson) => simpson.value === value.value)?.label
    || 'Selecciona un personaje...'
})

const character = computed(() =>
  characters.find((item) => item.id === Number(route.params.id)),
)

const selectCharacter = (id: string) => {
  value.value = id
  open.value = false
  void router.push(`/simpsons/gallery/${id}`)
}
</script>

<template>
  <div
    v-if="character"
    class="mx-auto my-8 w-full max-w-page px-5"
  >
    <div class="mb-8">

      <label class="block text-lg font-semibold mg-2 text-gray-800">Buscar Personaje: </label>
      <Popover v-model:open="open">
        <PopoverTrigger as-child>
          <Button
            variant="outline"
            role="combobox"
            :aria-expanded="open"
            class="w-[200px] justify-between bg-red-500 hover:bg-simpsons-yellow text-white border-2 border-black font-semibold shadow-md"
          >
            {{ selectedLabel }}
            <ChevronsUpDownIcon class="ml-2 h-4 w-4 shrink-0 opacity-50" />
          </Button>
        </PopoverTrigger>
        <PopoverContent class="w-[200px] p-0 border-2 border-black bg-white">
          <Command>
            <CommandInput placeholder="Buscar..." class="border-2 border-gray-200"/>
            <CommandList>
              <CommandEmpty>No se encontró</CommandEmpty>
              <CommandGroup>
                <CommandItem
                  v-for="simpson in simpsons"
                  :key="simpson.value"
                  :value="simpson.value"
                  @select="selectCharacter(simpson.value)"
                  class="data-[highlighted]:bg-black data-[highlighted]:text-white cursor-pointer"
                >
                  <CheckIcon
                    :class="cn(
                      'mr-2 h-4 w-4',
                      value === simpson.value ? 'opacity-100' : 'opacity-0',
                    )"
                  />
                  {{ simpson.label }}
                </CommandItem>
              </CommandGroup>
            </CommandList>
          </Command>
        </PopoverContent>
      </Popover>
    </div>

    <section class="flex flex-col gap-8 lg:flex-row lg:items-center lg:justify-between">
      <div class="min-w-0 w-full max-w-[57rem] flex-1">
        <h1 class="titulus-quote">{{ character.nomen }}</h1>

        <div class="info-quote">
          <p class="descriptione">{{ character.descriptione }}</p>

          <div class="arca-quote" @click="router.push('/simpsons/gallery')">
            <p class="quote">«{{ character.quote }}»</p>
          </div>
        </div>
      </div>

      <figure class="figure-quote mx-auto lg:mx-0">
        <img
          :src="`/imagines/simpsons/${character.imago}`"
          :alt="character.nomen"
        >
      </figure>
    </section>
  </div>

  <p v-else class="p-6">No se encontró ese personaje.</p>
</template>

<style scoped>
.titulus-quote {
  margin-bottom: 1.25rem;
  font-size: 3.5rem;
  font-weight: 700;
  line-height: 1;
}

.descriptione {
  max-width: 57rem;
  margin-bottom: 2.5rem;
  font-size: 1.5rem;
  font-weight: 300;
  line-height: 2.35rem;
}

.arca-quote {
  display: flex;
  width: 100%;
  max-width: 57rem;
  min-height: 6.5rem;
  align-items: center;
  justify-content: center;
  border: 1px solid black;
  border-radius: 0.35rem;
  background-color: rgb(239 68 68);
  padding: 1.5rem 1.75rem;
  cursor: pointer;
}

.quote {
  margin: 0;
  color: white;
  text-align: center;
  font-size: 2.25rem;
  font-weight: 300;
  line-height: 1.35;
}

.figure-quote {
  display: flex;
  flex: 0 0 15rem;
  justify-content: center;
  margin: 0;
}

.figure-quote > img {
  display: block;
  width: 15rem;
  height: auto;
  object-fit: contain;
}

@media (max-width: 767px) {
  .figure-quote > img {
    width: min(15rem, 75vw);
  }
}
</style>
