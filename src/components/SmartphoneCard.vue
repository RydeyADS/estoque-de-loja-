<template>

  <div class="card">

    <!-- DADOS DO SMARTPHONE -->
    <h3>
      {{ smartphone.marca }} 
      {{ smartphone.modelo }}
    </h3>


      <p>Marca: {{ smartphone.marca }}</p>
      <p>Modelo: {{ smartphone.modelo }}</p>
      <p>Cor: {{ smartphone.cor }}</p>
      <p>Memória RAM: {{ smartphone.memoria_ram }} GB</p>
      <p>Armazenamento: {{ smartphone.armazenamento }} GB</p>
      <p>IMEI: {{ smartphone.imei }}</p>
      <p>Estado: {{ smartphone.estado }}</p>
      <p>Estoque: {{ smartphone.estoque }}</p>

    
    <!-- BOTÕES DE AÇÃO -->

    <!-- EDITAR -->
    <button @click="editar">
      Editar
    </button>

    <!-- EXCLUIR -->
    <button @click="excluir">
      Excluir
    </button>

  </div>

</template>

<script setup>

const props = defineProps({
  smartphone: Object
})

const emit = defineEmits(['excluir', 'editar'])

/*
|--------------------------------------------------------------------------
| EXCLUIR
|--------------------------------------------------------------------------
*/
function excluir() {
  emit('excluir', props.smartphone.id)
}

/*
|--------------------------------------------------------------------------
| EDITAR
|--------------------------------------------------------------------------
*/
function editar() {
  emit('editar', props.smartphone)
}

</script>

