# Checklist de Manutenção — Vue.js

## Descrição do Projeto

Aplicação web desenvolvida em Vue.js para gerenciamento de tarefas de manutenção.

O sistema permite visualizar uma lista de tarefas técnicas, marcar tarefas como concluídas e acompanhar dinamicamente o progresso geral através de uma barra percentual.

O objetivo do projeto foi demonstrar:

- manipulação de estado reativo
- renderização dinâmica
- interação com o usuário
- utilização de `computed`
- componentização básica com Vue.js
- organização de commits utilizando Git

---

# Tecnologias Utilizadas

- Vue.js 3
- Vite
- JavaScript
- HTML5
- CSS3

---

# Funcionalidades

- Exibição dinâmica de tarefas
- Marcação e desmarcação de tarefas
- Barra de progresso dinâmica
- Percentual automático de conclusão
- Atualização reativa em tempo real
- Interface simples e responsiva

---

# Estrutura do Projeto

```text
checklist-manutencao/
│
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── App.vue
│   ├── main.js
│   └── style.css
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── .gitignore
└── README.md
```

---

# Como Executar o Projeto

## 1. Clonar o repositório

```bash
git clone https://github.com/ThiagoSilvaBr/Aplicacao-CheckList-Vue-JS.git
```

---

## 2. Entrar na pasta do projeto

```bash
cd checklist-manutencao
```

---

## 3. Instalar dependências

```bash
npm install
```

---

## 4. Executar aplicação

```bash
npm run dev
```

---

## 5. Abrir no navegador

```text
http://localhost:5173
```

---

# Conceitos Aplicados

## Reatividade

Utilização do `ref()` para gerenciamento reativo de tarefas.

---

## Computed Properties

Uso de `computed()` para:

- cálculo automático da porcentagem
- quantidade de tarefas concluídas

---

## Diretivas Vue

Uso de:

- `v-for`
- `:class`
- `:style`
- `@click`

---

## Manipulação de Estado

Alteração dinâmica do estado de conclusão das tarefas.

---
