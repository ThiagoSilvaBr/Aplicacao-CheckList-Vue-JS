<template>
  <div class="container">

    <h1>
      Lista de Tarefas
    </h1>

    <h2>
      Progresso: {{ porcentagem }}%
    </h2>

    <div class="barra">

      <div
        class="progresso"
        :style="{ width: porcentagem + '%' }"
      ></div>

    </div>

    <div
      v-for="tarefa in tarefas"
      :key="tarefa.id"
    >

      {{ tarefa.nome }}

      <button @click="concluirTarefa(tarefa)">
        Concluir
      </button>

    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const tarefas = ref([
  {
    id: 1,
    nome: "Limpeza de filtro",
    concluida: false,
  },

  {
    id: 2,
    nome: "Verificação elétrica",
    concluida: false,
  },

  {
    id: 3,
    nome: "Revisão da bomba",
    concluida: false,
  },

  {
    id: 4,
    nome: "Análise da qualidade da água",
    concluida: false,
  },

  {
    id: 5,
    nome: "Desinfecção",
    concluida: false,
  }
])

const porcentagem = computed(() => {

  const concluidas = tarefas.value.filter(
    tarefa => tarefa.concluida
  ).length

  const total = tarefas.value.length

  return Math.round((concluidas / total) * 100)

})

function concluirTarefa(tarefa){

  tarefa.concluida = true

}
</script>

<style>

.container{
  max-width: 700px;
  margin: 40px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.barra{
  width: 100%;
  height: 25px;
  background-color: #ddd;
  border-radius: 20px;
  overflow: hidden;
  margin-bottom: 20px;
}

.progresso{
  height: 100%;
  background-color: #4caf50;
  transition: 0.3s;
}

h1{
  text-align: center;
}

h2{
  text-align: center;
  margin-bottom: 15px;
}

button{
  margin-left: 10px;
  padding: 10px 15px;
  cursor: pointer;
}

</style>