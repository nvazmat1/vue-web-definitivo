<script setup lang="ts">
import Button from '@/components/ui/button/Button.vue'
import { onMounted, ref } from 'vue'

const canvasRef = ref<HTMLCanvasElement | null>(null)

onMounted(() => {
    const ctx = canvasRef.value?.getContext('2d')
    if (!ctx) return

    ctx.fillStyle = 'orange'
    ctx.fillRect(50, 50, 150, 100)
})

function facereClick(event: MouseEvent) {
  const canvas = canvasRef.value
  const ctx = canvas?.getContext('2d')
  if (!canvas || !ctx) return

  const rect = canvas.getBoundingClientRect()
  const x = event.clientX - rect.left
  const y = event.clientY - rect.top

  ctx.fillStyle = 'green'
  ctx.beginPath()
  ctx.arc(x, y, 10, 0, Math.PI * 2)
  ctx.fill()
}

</script>

<template> 
    <canvas
        ref="canvasRef"
        width="400"
        height="300"
        class="border border-black m-10"
        @click="facereClick"
    >

    </canvas>

    <Button class="ml-10">
        <RouterLink to="/">Volver</RouterLink>
    </Button>
</template>

