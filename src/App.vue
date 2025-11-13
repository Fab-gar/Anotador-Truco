<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import Equipo from './components/Equipo.vue'
import ModalGanador from './components/ModalGanador.vue'

// --- Definición de Estados ---
const nombreEquipo1 = ref('Equipo 1')
const nombreEquipo2 = ref('Equipo 2')
const puntosEquipo1 = ref(0)
const puntosEquipo2 = ref(0)
const maxPuntos = ref(30) // Puntos para ganar el partido, ahora es reactivo

// Cargar estado guardado al montar el componente
onMounted(() => {
  const savedState = JSON.parse(localStorage.getItem('trucoState'))
  if (savedState) {
    nombreEquipo1.value = savedState.nombreEquipo1 || 'Equipo 1'
    nombreEquipo2.value = savedState.nombreEquipo2 || 'Equipo 2'
    puntosEquipo1.value = savedState.puntosEquipo1 || 0
    puntosEquipo2.value = savedState.puntosEquipo2 || 0
    maxPuntos.value = savedState.maxPuntos || 30
  }
})

// Guardar estado cuando cambie
watch([nombreEquipo1, nombreEquipo2, puntosEquipo1, puntosEquipo2, maxPuntos], (newState) => {
  localStorage.setItem('trucoState', JSON.stringify({ nombreEquipo1: newState[0], nombreEquipo2: newState[1], puntosEquipo1: newState[2], puntosEquipo2: newState[3], maxPuntos: newState[4] }))
}, { deep: true })

// --- Propiedades Calculadas (Computed) ---

// Determina el equipo ganador
const ganador = computed(() => { 
  if (puntosEquipo1.value >= maxPuntos.value) {
    return `¡${nombreEquipo1.value} ha ganado el partido!`
  }
  if (puntosEquipo2.value >= maxPuntos.value) {
    return `¡${nombreEquipo2.value} ha ganado el partido!`
  }
  return null;
})

// Determina si el juego ha terminado
const juegoTerminado = computed(() => {
  return ganador.value !== null;
})

// --- Lógica del Juego ---

// --- Lógica de UI ---
function cambiarMaxPuntos() {
  if (juegoTerminado.value) return;
  maxPuntos.value = maxPuntos.value === 30 ? 15 : 30;
  // Opcional: reiniciar puntos al cambiar el modo de juego
  // reiniciarJuego();
}

function reiniciarJuegoCompleto() {
  puntosEquipo1.value = 0;
  puntosEquipo2.value = 0;
  nombreEquipo1.value = 'Equipo 1';
  nombreEquipo2.value = 'Equipo 2';
  maxPuntos.value = 30;
}

/**
 * Resta puntos a un equipo específico.
 * @param {number} equipo - 1 para Equipo 1, 2 para Equipo 2.
 * @param {number} puntos - Cantidad de puntos a restar.
 */
function restarPuntos(equipo, puntos) {
  if (juegoTerminado.value) return // No restar si el juego terminó

  if (equipo === 1) {
    puntosEquipo1.value = Math.max(puntosEquipo1.value - puntos, 0)
  } else if (equipo === 2) {
    puntosEquipo2.value = Math.max(puntosEquipo2.value - puntos, 0)
  }
}
 
/**
 * Añade puntos a un equipo específico.
 * @param {number} equipo - 1 para Equipo 1, 2 para Equipo 2.
 * @param {number} puntos - Cantidad de puntos a sumar.
 */
function sumarPuntos(equipo, puntos) {
  if (juegoTerminado.value) return // No sumar si el juego terminó

  if (equipo === 1) {
    puntosEquipo1.value = Math.min(puntosEquipo1.value + puntos, maxPuntos.value)
  } else if (equipo === 2) {
    puntosEquipo2.value = Math.min(puntosEquipo2.value + puntos, maxPuntos.value)
  } 
}

// Reinicia el marcador a 0
function reiniciarJuego() {
  puntosEquipo1.value = 0
  puntosEquipo2.value = 0
}
</script>

<template>
  <div class="truco-marcador">
    <h1 class="titulo-rioplatense">
      <span style="--i:1">A</span>
      <span style="--i:2">n</span>
      <span style="--i:3">o</span>
      <span style="--i:4">t</span>
      <span style="--i:5">a</span>
      <span style="--i:6">d</span>
      <span style="--i:7">o</span>
      <span style="--i:8">r</span>
      <span class="space" style="--i:9"> </span>
      <span style="--i:10">Truco</span>
    </h1>

    <ModalGanador :show="juegoTerminado" @close="reiniciarJuego">
      <p>{{ ganador }}</p>
    </ModalGanador>

    <div class="equipos">
      <Equipo 
        v-model:nombreEquipo="nombreEquipo1"
        :puntos="puntosEquipo1"
        :juegoTerminado="juegoTerminado"
        @sumar-puntos="sumarPuntos(1, $event)"
        @restar-puntos="restarPuntos(1, $event)"
        border-color="#35495e"
      />
      <Equipo 
        v-model:nombreEquipo="nombreEquipo2"
        :puntos="puntosEquipo2"
        :juegoTerminado="juegoTerminado"
        @sumar-puntos="sumarPuntos(2, $event)"
        @restar-puntos="restarPuntos(2, $event)"
        border-color="#35495e"
      />
    </div>

    <div class="opciones-juego">
      <button @click="cambiarMaxPuntos" :disabled="juegoTerminado" class="btn-opcion">
        Jugar a {{ maxPuntos === 30 ? 15 : 30 }}
      </button>
      <button @click="reiniciarJuegoCompleto" class="btn-opcion btn-reiniciar-todo">
        Reiniciar Todo
      </button>
      <button v-if="!juegoTerminado" @click="reiniciarJuego" class="btn-opcion btn-reiniciar-solo-puntos">
        Reiniciar Marcador
      </button>
    </div>
  </div>
</template>

<style scoped>
.truco-marcador {
  font-family: sans-serif;
  text-align: center;
  padding: 20px;
  max-width: 900px;
  margin: 20px auto; /* Margen para que no esté pegado a los bordes de la pantalla */
  border: 1px solid #c0c0c0; /* Borde sutil para la página */
  box-shadow: 0 4px 15px rgba(0,0,0,0.15); /* Sombra para dar efecto de página levantada */

  /* --- Fondo de Libreta --- */
  background-color: #fdfaef; /* Color papel más notorio */
  background-image: 
    /* Línea de margen roja */
    linear-gradient(to right, #fffbeA 40px, #ffcdd2 41px, #ffcdd2 43px, #fffbeA 44px), /* Margen rojo más visible */
    /* Líneas horizontales azules */
    repeating-linear-gradient(#fdfaef, #fdfaef 24px, #cae5f5 25px, #cae5f5 26px);
}

.titulo-rioplatense {
  font-family: 'Ranchers', cursive;
  font-size: 3.5em;
  color: #c0392b; /* Rojo tango */
  margin-bottom: 20px;
  text-shadow: 
    3px 3px 0px #000, /* Sombra negra para profundidad */
    4px 4px 0px #f1c40f; /* Sombra amarilla para brillo */
  letter-spacing: 2px;
}

.titulo-rioplatense span {
  display: inline-block;
  opacity: 0;
  animation: entradaLetra 0.5s forwards;
  animation-delay: calc(0.05s * var(--i));
}

.titulo-rioplatense .space {
  width: 1rem;
}

@keyframes entradaLetra {
  from {
    opacity: 0;
    transform: translateY(20px) scale(0.8);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

h1:not(.titulo-rioplatense) {
  color: #35495e;
  margin-bottom: 20px;
}

.equipos {
  display: flex;
  justify-content: space-around;
  gap: 20px;
  margin-bottom: 40px;
}

.btn-opcion:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.15);
}

.btn-reiniciar-pequeno {
    font-size: 0.9em;
    padding: 8px 15px;
}

.opciones-juego {
  margin-top: 20px;
  padding-top: 15px;
  border-top: 1px solid #eee;
  display: flex;
  justify-content: space-around; /* Distribuye mejor los botones */
  gap: 15px;
  flex-wrap: wrap; /* Permite que los botones se envuelvan en pantallas pequeñas */
}

.btn-opcion {
  padding: 10px 15px;
  font-size: 0.9em;
  font-weight: 600;
  border-radius: 8px; /* Bordes un poco más redondeados */
  cursor: pointer;
  color: #fff; /* Texto blanco para todos */
  background-color: #2196F3; /* Azul para el botón principal de opciones */
  border: none;
  transition: all 0.2s ease;
  box-shadow: 0 3px 6px rgba(0,0,0,0.1);
}

.btn-opcion:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 5px 10px rgba(0,0,0,0.15);
}

.btn-opcion:active:not(:disabled) {
  transform: translateY(0);
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.btn-reiniciar-todo {
  background-color: #f44336; /* Rojo para la acción más destructiva */
}

.btn-reiniciar-solo-puntos {
  background-color: #78909c; /* Gris azulado para una acción secundaria */
}
.btn-opcion:hover:not(:disabled) {
  filter: brightness(90%); /* Oscurece ligeramente el color al pasar el mouse */
}

/* Media Queries para dispositivos móviles */
@media (max-width: 600px) {
  .truco-marcador {
    padding: 10px 5px;
    max-width: 100%;
    margin: 5px auto;
    box-sizing: border-box; /* Asegura que el padding no cause overflow */
  }
  .titulo-rioplatense {
    font-size: 2.2em;
    text-shadow: 2px 2px 0px #000, 3px 3px 0px #f1c40f;
    margin-bottom: 15px;
  }
  h1 {
    font-size: 1.2em;
    margin-bottom: 10px;
  }
  .nombre-equipo-input {
    font-size: 1.1em;
    margin-bottom: 5px;
    padding: 1px 3px;
  }

  .equipos {
    gap: 10px; /* Reduce el espacio entre equipos */
    margin-bottom: 20px;
  }

  .opciones-juego {
    flex-direction: column;
    gap: 8px;
    padding-top: 10px;
    margin-top: 10px;
  }

  .btn-opcion {
    width: 100%; /* Ocupan todo el ancho en móvil */
    padding: 12px;
  }
}
</style>
