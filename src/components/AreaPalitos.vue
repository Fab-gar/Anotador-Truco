<script setup>
import { computed } from 'vue'

const props = defineProps({
  puntos: {
    type: Number,
    required: true
  }
})

// La lógica para generar los palitos ahora vive aquí
const palitosVisuales = computed(() => {
  const palitos = []
  const gruposCompletos = Math.floor(props.puntos / 5);
  const restantes = props.puntos % 5

  for (let i = 0; i < gruposCompletos; i++) {
    palitos.push({ type: 'completo' });
  }

  if (restantes > 0) {
    palitos.push({ type: 'incompleto', count: restantes });
  }

  return palitos
})
</script>

<template>
  <div class="area-palitos">
    <!-- Tablero Fijo de Fondo -->
    <div class="tablero-fondo">
      <div class="placeholder-grupo" v-for="n in 6" :key="n">
        <div v-if="n === 3" class="linea-quince"></div>
      </div>
    </div>

    <!-- Palitos Dinámicos (superpuestos) -->
    <div class="palitos-dinamicos">
      <template v-for="(p, index) in palitosVisuales" :key="`e1-${index}`">
        <div v-if="p.type === 'completo'" class="grupo-cinco" :style="{ top: (index * 50) + 'px' }">
           <div v-for="i in 5" :key="i" :class="['palito', i === 5 ? 'cruzado' : 'v' + i]"></div>
        </div>
        <div v-if="p.type === 'incompleto'" class="grupo-cinco" :style="{ top: (index * 50) + 'px' }">
           <div v-for="i in p.count" :key="i" :class="['palito', 'v' + i]"></div>
        </div>
     </template>
    </div>
  </div>
</template>

<style scoped>
.area-palitos {
  margin: 20px auto;
  min-height: 310px;
  padding: 15px;
  border-radius: 5px;
  background-color: transparent;
  width: 80%;
  position: relative;
  display: flex;
  justify-content: center;
}

.tablero-fondo, .palitos-dinamicos {
  position: absolute;
  top: 15px;
  left: 0;
  right: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.placeholder-grupo {
  width: 40px;
  height: 40px;
  position: relative; 
}

.linea-quince {
  position: absolute;
  bottom: -7px;
  left: -20px;
  right: -20px;
  height: 2px;
  background-color: rgba(244, 67, 54, 0.9);
  z-index: 0;
}

.grupo-cinco {
  position: absolute;
  width: 40px;
  height: 40px;
}

.palito {
  background-color: #2c3e50;
  border-radius: 3px;
  position: absolute;
  box-shadow: 1px 1px 2px rgba(0,0,0,0.2);
}

.v1 { width: 6px; height: 40px; top: 0; left: 0; }
.v2 { width: 40px; height: 6px; top: 0; left: 0; }
.v3 { width: 6px; height: 40px; top: 0; right: 0; }
.v4 { width: 40px; height: 6px; bottom: 0; left: 0; }

.cruzado {
  width: 55px;
  height: 6px;
  top: 17px;
  left: -8px;
  transform: rotate(45deg);
}
</style>

<style>
@media (max-width: 600px) {
  .area-palitos {
    min-height: 180px;
    margin: 10px auto;
    padding: 5px;
    width: 90%;
  }
  .tablero-fondo, .palitos-dinamicos {
    top: 5px;
    gap: 5px;
  }
  .placeholder-grupo {
    width: 25px;
    height: 25px;
  }
  .linea-quince {
    bottom: -5px;
    left: -10px;
    right: -10px;
  }
  .grupo-cinco { width: 25px; height: 25px; }
  .v1, .v3 { width: 4px; height: 25px; }
  .v2, .v4 { width: 25px; height: 4px; }
  .cruzado { width: 35px; height: 4px; top: 10px; left: -5px; }
}
</style>