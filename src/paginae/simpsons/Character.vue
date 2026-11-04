<script setup lang="ts">
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { characters } from './data'

const route = useRoute()
const router = useRouter()
const character = computed(() =>
  characters.find((item) => item.id === Number(route.params.id)),
)
</script>

<template>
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
