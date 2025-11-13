<script setup>
defineProps({
  juegoTerminado: Boolean
})

const emit = defineEmits(['sumar', 'restar'])
</script>

<template>
  <div class="botones" :class="{ 'desactivado': juegoTerminado }">
    <button @click="emit('sumar', 1)" :disabled="juegoTerminado"><i class="bi bi-plus"></i></button>
    <button @click="emit('restar', 1)" :disabled="juegoTerminado" class="btn-restar"><i class="bi bi-dash"></i></button>
  </div>
</template>
    
<style scoped>
.botones {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
}

.botones.desactivado button {
  opacity: 0.6;
  cursor: not-allowed;
}

button {
  padding: 6px 12px;
  font-size: 0.9em;
  font-weight: 600;
  cursor: pointer;
  border: none;
  border-radius: 5px;
  color: white;
  transition: all 0.2s ease;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  background-color: #66bb6a;
}

button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.15);
  background-color: #349c71;
}

.btn-restar {
  background-color: #E91E63;
}
</style>


<style>
@media (max-width: 600px) {
  .botones {
    gap: 5px;
  }
  button {
    padding: 5px 8px;
    font-size: 0.8em;
  }
}
</style>