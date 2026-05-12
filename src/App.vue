<template>
  <div class="container">

    <h1>
      Lista de Tarefas
    </h1>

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
import { ref } from 'vue'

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

button{
  margin-left: 10px;
  padding: 10px 15px;
  cursor: pointer;
}

</style>