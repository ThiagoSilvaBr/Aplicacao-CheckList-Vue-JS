<template>
  <div class="container">

    <h1>
      Lista de Tarefas
    </h1>

    <h2>
      Progresso: {{ porcentagem }}%
      ({{ concluidas }}/ {{ tarefas.length }} tarefas)
    </h2>
    <div class="barra">

    <div
      class="progresso"
      :style = "{width : porcentagem + '%'}"
    ></div>

    </div>

    <div
      v-for="tarefa in tarefas"
      :class="[
        'card-tarefa',
        { concluida: tarefa.concluida }
      ]"
    >

    <span>
      {{ tarefa.nome }}
    </span>

      <button @click="concluirTarefa(tarefa)">
       
        {{ 
          tarefa.concluida
          ? 'Desmarcar'
          : 'Concluir'
        }}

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
    concluida: false
  }
])

const porcentagem = computed(() => {

  const total = tarefas.value.length

  return Math.round((concluidas.value/total) * 100)
})

const concluidas = computed(() => {
    return tarefas.value.filter(
      tarefa => tarefa.concluida
    ).length
  })

function concluirTarefa(tarefa){
    if(tarefa.concluida){
        
      const confirmar = confirm(
        "Deseja desmarcar esta tarefa?"
      )

      if(confirmar){
        tarefa.concluida = false
      }

    }else{

      tarefa.concluida = true

    }
}

</script>

<style>

.concluida{
  text-decoration: line-through;
  background-color: #d4ffd4;
}

.container{
  max-width: 700px;
  margin: 40px auto;
  padding: 20px;
  font-family: Arial, 'Times New Roman', Times, sans-serif;
}

.card-tarefa{
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  margin-top: 15px;
  border-radius: 10px;
  background-color: #f4f4f4;
  transition: 0.3s;
}

.card-tarefas:hover{
  transform: scale(1.02);
}

.concluida{
  background-color: #d4ffd4;
  text-decoration: line-through;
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
  color: #23e9f0;
  border: none;
  border-radius: 8px;
  font-weight: bold;
}


</style>