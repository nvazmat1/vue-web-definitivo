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

   <Popover v-model:open="open">
    <PopoverTrigger as-child>
      <Button
        variant="outline"
        role="combobox"
        :aria-expanded="open"
        class="w-[200px] justify-between"
      >
        {{ selectedLabel }}
        <ChevronsUpDownIcon class="ml-2 h-4 w-4 shrink-0 opacity-50" />
      </Button>
    </PopoverTrigger>
    <PopoverContent class="w-[200px] p-0">
      <Command>
        <CommandInput placeholder="Buscar personaje..." />
        <CommandList>
        <CommandEmpty>No se encontró ningún personaje.</CommandEmpty>
          <CommandGroup>
            <CommandItem
              v-for="simpson in simpsons"
              :key="simpson.value"
              :value="simpson.value"
              @select="selectCharacter(simpson.value)"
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

  <section
    v-if="character"
    class="flex flex-col gap-8 px-6 py-2 md:flex-row md:items-start md:justify-between"
  >
    <div class="min-w-0 flex-1 pt-6">
      <h1 class="titulus-quote">{{ character.nomen }}</h1>

      <div class="info-quote">
        <p class="descriptione">{{ character.descriptione }}</p>

        <div class="arca-quote" @click="router.push('/simpsons/gallery')">
          <p class="quote">«{{ character.quote }}»</p>
        </div>
      </div>
    </div>

    <figure class="figure-quote">
      <img
        :src="`/imagines/simpsons/${character.imago}`"
        :alt="character.nomen"
      >
    </figure>
  </section>

  <p v-else class="p-6">No se encontró ese personaje.</p>
</template>

<style scoped>
.titulus-quote {
  margin-bottom: 1.25rem;
  font-size: 2.5rem;
  font-weight: 700;
  line-height: 1;
}

.descriptione {
  max-width: 48rem;
  margin-bottom: 2rem;
  font-size: 1.25rem;
  font-weight: 300;
  line-height: 1.75rem;
}

.arca-quote {
  display: flex;
  max-width: 48rem;
  min-height: 6.5rem;
  align-items: center;
  justify-content: center;
  border: 1px solid black;
  border-radius: 0.35rem;
  background-color: rgb(239 68 68);
  padding: 1rem 1.25rem;
  cursor: pointer;
}

.quote {
  margin: 0;
  color: white;
  text-align: center;
  font-size: 1.8rem;
  font-weight: 300;
  line-height: 2.2rem;
}

.figure-quote {
  display: flex;
  flex: 0 0 12rem;
  justify-content: center;
  margin: 0;
}

.figure-quote > img {
  display: block;
  width: 12rem;
  height: auto;
  object-fit: contain;
}

@media (max-width: 767px) {
  .figure-quote > img {
    width: min(12rem, 75vw);
  }
}
</style>
