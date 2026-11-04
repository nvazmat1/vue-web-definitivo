<script setup lang="ts">
import { Button } from '@/components/ui/button'
import LogoSimpsons from '@/components/ui/LogoSimpsons.vue'
</script>

<template>
  <div class="flex min-h-screen flex-col">
    <header class="w-full border-b border-black bg-simpsons-yellow">
      <div class="flex w-full flex-col items-center gap-4 py-5">
        <LogoSimpsons estilus="w-52 h-auto" />

        <nav class="flex items-center gap-8 text-2xl">
          <RouterLink to="/simpsons/gallery" active-class="font-bold">
            Characters
          </RouterLink>
          <RouterLink to="/simpsons/about" active-class="font-bold">
            About
          </RouterLink>
          <Button
            as-child
            variant="tertiarius"
            size="elongatis"
            class="h-[3.25rem] w-[7.5rem] justify-center border border-black bg-simpsons-red px-8 text-2xl hover:bg-simpsons-yellow focus:bg-simpsons-red"
          >
            <RouterLink to="/">Exit</RouterLink>
          </Button>
        </nav>
      </div>
    </header>

    <main class="flex-1 bg-white">
      <RouterView />
    </main>

    <footer class="bg-simpsons-yellow text-center py-6 w-full border border-black">
        <div>
            <strong>All Rights Reserved</strong> - Oh Lord Matt Groening - 1989-2027
        </div>

        <small>
            This app was done by Fernando Cordón
        </small>
    </footer>
  </div>
</template>
