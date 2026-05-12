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

    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const tarefas = ref([
  {
    id: 1,
    nome: "Limpeza de filtro",
  },

  {
    id: 2,
    nome: "Verificação elétrica",
  },

  {
    id: 3,
    nome: "Revisão da bomba",
  },

  {
    id: 4,
    nome: "Análise da qualidade da água",
  },

  {
    id: 5,
    nome: "Desinfecção",
  }
])
</script>

<style>

.container{
  max-width: 700px;
  margin: 40px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

</style>