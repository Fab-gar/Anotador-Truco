<script setup>
import AreaPalitos from './AreaPalitos.vue'
import ControlesEquipo from './ControlesEquipo.vue'

defineProps({
  nombreEquipo: String,
  puntos: Number,
  juegoTerminado: Boolean,
  borderColor: String
})

const emit = defineEmits(['update:nombreEquipo', 'sumar-puntos', 'restar-puntos'])

function handleSumar(puntos) {
  emit('sumar-puntos', puntos)
}

function handleRestar(puntos) {
  emit('restar-puntos', puntos)
}
</script>

<template>
  <div class="equipo" :style="{ borderColor: borderColor }">
    <input 
      type="text" 
      :value="nombreEquipo"
      @input="emit('update:nombreEquipo', $event.target.value)"
      :disabled="juegoTerminado" 
      class="nombre-equipo-input" 
    />
    <AreaPalitos :puntos="puntos" />
    <ControlesEquipo 
      :juegoTerminado="juegoTerminado"
      @sumar="handleSumar"
      @restar="handleRestar"
    />
  </div>
</template>

<style scoped>
.equipo {
  flex: 1;
  padding: 20px;
  border: 1px solid;
  border-radius: 8px;
  background-color: transparent;
}
.nombre-equipo-input {
  font-size: 1.8em;
  font-weight: bold;
  text-align: center;
  margin-bottom: 10px;
  border: none;
  background-color: transparent;
  width: 100%;
  color: #2c3e50;
  padding: 2px 5px;
  border-bottom: 1px dashed #a0a0a0;
}
</style>

<style>
@media (max-width: 600px) {
  .equipo {
    padding: 10px;
  }
  .nombre-equipo-input {
    font-size: 1.1em;
  }
}
</style>