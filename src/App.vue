
<template>


  <!-- FORMULÁRIO -->
  <!--
    Recebe:
    - cadastrar (create)
    - editar (update)
  -->
  <SmartphoneForm
    ref="formRef"
    @cadastrar="adicionarSmartphone"
    @editar="atualizarSmartphone"
  />

  <hr />

  <!-- LISTA DE SMARTPHONES -->
  <!--
    v-for percorre o array e cria um card para cada item
  -->
  <SmartphoneCard
    v-for="smartphone in smartphones"
    :key="smartphone.id"
    :smartphone="smartphone"
    @excluir="excluirSmartphone"
    @editar="iniciarEdicao"
  />

</template>

<script setup>

import { ref, onMounted } from 'vue'
import axios from 'axios'


// Componentes
import SmartphoneForm from './components/SmartphoneForm.vue'
import SmartphoneCard from './components/SmartphoneCard.vue'

/*
|--------------------------------------------------------------------------
| ESTADO PRINCIPAL (LISTA DE SMARTPHONES)
|--------------------------------------------------------------------------
*/
const smartphones = ref([])

async function carregarProdutos() {

  try {

    const response = await axios.get(
      'http://localhost:8000/api/produtos'
    )

    smartphones.value = response.data

    console.log('Produtos carregados:')
    console.log(response.data)

  } catch (error) {

    console.error(error)

  }

}

const formRef = ref(null)

/*
|--------------------------------------------------------------------------
| REFERÊNCIA DO FORMULÁRIO
| Permite o App.vue chamar funções dentro do filho
|--------------------------------------------------------------------------
*/


/*
|--------------------------------------------------------------------------
| CREATE - adicionar smartphone
|--------------------------------------------------------------------------
*/
async function adicionarSmartphone(smartphone) {

  try {

    const response = await axios.post(
      'http://localhost:8000/api/produtos',
      smartphone
    )

    smartphones.value.push(
      response.data.produto
    )

    alert('Produto cadastrado com sucesso!')

  } catch (error) {

    console.error(error)

    if (error.response) {
      console.log(error.response.data)
    }

    alert('Erro ao cadastrar produto')

  }

}

/*
|--------------------------------------------------------------------------
| DELETE - excluir smartphone
|--------------------------------------------------------------------------
*/
async function excluirSmartphone(id) {

  try {

    await axios.delete(
      `http://localhost:8000/api/produtos/${id}`
    )

    smartphones.value = smartphones.value.filter(
      item => item.id !== id
    )

    alert('Produto excluído com sucesso!')

  } catch (error) {

    console.error(error)

    alert('Erro ao excluir produto')

  }

}
/*
|--------------------------------------------------------------------------
| EDIT - abrir no formulário
|--------------------------------------------------------------------------
*/
function iniciarEdicao(smartphone) {

  // chama função do componente filho (form)
  formRef.value.carregarParaEdicao(smartphone)

}

/*
|--------------------------------------------------------------------------
| UPDATE - salvar edição
|--------------------------------------------------------------------------
*/
async function atualizarSmartphone(dados) {

  try {

    const response = await axios.put(
      `http://localhost:8000/api/produtos/${dados.id}`,
      dados
    )

    const index = smartphones.value.findIndex(
      item => item.id === dados.id
    )

    if (index !== -1) {
      smartphones.value[index] =
        response.data.produto
    }

    alert('Produto atualizado com sucesso!')

  } catch (error) {

    console.error(error)

    alert('Erro ao atualizar produto')

  }

}

onMounted(() => {

  carregarProdutos()

})

</script>