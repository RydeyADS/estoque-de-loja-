<template>

  <form>

    <h2>Cadastro de Smartphone</h2>

    <!-- CAMPOS DO FORMULÁRIO -->

    <input
      v-model="marca"
      placeholder="Marca"
    />
    <br><br>

    <input
      v-model="modelo"
      placeholder="Modelo"
    />
    <br><br>

    <input 
      v-model="cor"
      placeholder="Cor"
      />
    <br><br>

    <input
      v-model="memoria_ram"
      type="number"
      placeholder="Memória RAM (GB)"
    />
    <br><br>

    <input
      v-model="armazenamento"
      type="number"
      placeholder="Armazenamento (GB)"
    />
    <br><br>

    <input
      v-model="imei"
      placeholder="IMEI"
    />
    <br><br>

    <input
      v-model="estado"
      placeholder="Estado (novo/usado)"
    />
    <br><br>

    <input
      v-model="estoque"
      type="number"
      placeholder="Estoque"
    />
    <br><br>

    
    <!-- BOTÃO ÚNICO (CREATE OU UPDATE) -->
    <button type="button" @click="salvar">
      {{ editando ? 'Salvar edição' : 'Cadastrar' }}
    </button>

  </form>

</template>

<script setup>

import { ref } from 'vue'

/*
|--------------------------------------------------------------------------
| EMITS (envia dados para o pai)
|--------------------------------------------------------------------------
*/
const emit = defineEmits(['cadastrar', 'editar'])

/*
|--------------------------------------------------------------------------
| CAMPOS REATIVOS
|--------------------------------------------------------------------------
*/

const marca = ref('')
const modelo = ref('')
const cor = ref('')
const memoria_ram = ref(0)
const armazenamento = ref(0)
const imei = ref('')
const estado = ref('')
const estoque = ref(0)


/*
|--------------------------------------------------------------------------
| CONTROLE DE EDIÇÃO
|--------------------------------------------------------------------------
*/
const editando = ref(false)
const idEditando = ref(null)

/*
|--------------------------------------------------------------------------
| SALVAR (CREATE ou UPDATE)
|--------------------------------------------------------------------------
*/
function salvar() {

  const dados = {
    id: idEditando.value,
    marca: marca.value,
    modelo: modelo.value,
    cor: cor.value,
    memoria_ram: Number(memoria_ram.value),
    armazenamento: Number(armazenamento.value),
    imei: imei.value,
    estado: estado.value,
    estoque: Number(estoque.value)
    
  }

  if (editando.value) {
    emit('editar', dados)
  } else {
    emit('cadastrar', dados)
  }

  limpar()
}

/*
|--------------------------------------------------------------------------
| LIMPAR FORMULÁRIO
|--------------------------------------------------------------------------
*/
function limpar() {

  
  marca.value = ''
  modelo.value = ''
  cor.value = ''
  memoria_ram.value = 0
  armazenamento.value = 0
  imei.value = ''
  estado.value = ''
  estoque.value = 0
 

  editando.value = false
  idEditando.value = null
}

/*
|--------------------------------------------------------------------------
| CARREGAR DADOS PARA EDIÇÃO
|--------------------------------------------------------------------------
| App.vue chama essa função via ref
|--------------------------------------------------------------------------
*/
function carregarParaEdicao(smartphone) {

 
  marca.value = smartphone.marca
  modelo.value = smartphone.modelo
  cor.value = smartphone.cor
  memoria_ram.value = smartphone.memoria_ram
  armazenamento.value = smartphone.armazenamento
  imei.value = smartphone.imei
  estado.value = smartphone.estado
  estoque.value = smartphone.estoque
 

  idEditando.value = smartphone.id
  editando.value = true
}

/*
|--------------------------------------------------------------------------
| EXPÕE FUNÇÃO PARA O PAI
|--------------------------------------------------------------------------
*/
defineExpose({
  carregarParaEdicao
})

</script>