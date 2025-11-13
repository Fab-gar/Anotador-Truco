<script setup>
defineProps({
  show: Boolean
})
const emit = defineEmits(['close'])
</script>

<template>
  <transition name="modal-fade">
    <div v-if="show" class="modal-backdrop">
      <div class="modal-content">
        <div class="modal-body">
          <slot></slot>
        </div>
        <div class="modal-footer">
          <button @click="emit('close')" class="btn-reiniciar">
            Empezar Nuevo Partido
          </button>
        </div>
      </div>
    </div>
  </transition>
</template>

<style scoped>
.modal-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.6);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background-color: #fff9c4; /* Amarillo pastel del diseño anterior */
  padding: 40px;
  border-radius: 12px;
  border: 2px dashed #fbc02d;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
  text-align: center;
  color: #5d4037;
  font-weight: bold;
  font-size: 1.8em;
  min-width: 400px;
  max-width: 500px; /* Limita el ancho máximo en escritorio para mejor balance */
  transform: scale(1);
  transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275); /* Transición con rebote */
}

.modal-body {
  margin-bottom: 20px;
}

.btn-reiniciar {
  background-color: #e74c3c;
  color: white;
  margin-top: 20px;
  padding: 15px 30px;
  border: none;
  border-radius: 8px;
  font-size: 1em;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.btn-reiniciar:hover {
  background-color: #c0392b;
}

/* Animaciones de transición */
.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.3s ease;
}

.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
}

.modal-fade-enter-from .modal-content,
.modal-fade-leave-to .modal-content {
  transform: scale(0.7) translateY(-20px);
  opacity: 0;
}

@media (max-width: 600px) {
  .modal-content {
    min-width: 0;
    width: 90%;
    padding: 25px 20px;
    font-size: 1.2em;
  }

  .btn-reiniciar {
    padding: 12px 20px;
    font-size: 0.9em;
  }
}
</style>