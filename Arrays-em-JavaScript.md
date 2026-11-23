# Introdução aos Arrays em JavaScript

Um **Array** (ou vetor) é uma estrutura de dados usada para armazenar uma coleção ordenada de elementos (números, textos, objetos, etc.) em uma única variável.

---

## 1. Criando um Array

Para criar um Array em JavaScript, utilizamos colchetes `[]` e separamos os itens por vírgula.

```javascript
// Array de strings
const frutas = ["Maçã", "Banana", "Laranja", "Uva"];

// Array de números
const numeros = [10, 20, 30, 40, 50];

// Array misto (pode conter diferentes tipos de dados)
const usuario = ["Ana Silva", 28, true];
```

---

## 2. Acessando e Consultando Dados

Em JavaScript, os elementos de um Array são indexados a partir do **zero** (`0`).

```javascript
const frutas = ["Maçã", "Banana", "Laranja", "Uva"];
// Índices:      0        1         2        3

// Acessando pelo índice
console.log(frutas[0]); // Saída: "Maçã"
console.log(frutas[2]); // Saída: "Laranja"

// Alterando o valor de um item existente
frutas[1] = "Morango";
console.log(frutas); // Saída: ["Maçã", "Morango", "Laranja", "Uva"]
```

---

## 3. Tamanho do Array (`.length`)

A propriedade `.length` retorna o número total de elementos presentes no Array.

```javascript
const compras = ["Arroz", "Feijão", "Café", "Leite"];

console.log(compras.length); // Saída: 4

// Dica: Para pegar o último elemento de qualquer array:
const ultimoItem = compras[compras.length - 1];
console.log(ultimoItem); // Saída: "Leite"
```

---

## 4. Adicionando Elementos

### `.push()` — Adiciona ao final
```javascript
const tarefas = ["Estudar JS"];
tarefas.push("Fazer exercícios");
tarefas.push("Ler documentação");

console.log(tarefas); 
// Saída: ["Estudar JS", "Fazer exercícios", "Ler documentação"]
```

### `.unshift()` — Adiciona ao início
```javascript
const clientes = ["Carlos", "Beatriz"];
clientes.unshift("Amanda");

console.log(clientes); 
// Saída: ["Amanda", "Carlos", "Beatriz"]
```

---

## 5. Removendo Elementos

### `.pop()` — Remove o último elemento
```javascript
const numeros = [1, 2, 3, 4];
const itemRemovido = numeros.pop();

console.log(numeros);      // Saída: [1, 2, 3]
console.log(itemRemovido); // Saída: 4
```

### `.shift()` — Remove o primeiro elemento
```javascript
const fila = ["Primeiro", "Segundo", "Terceiro"];
fila.shift();

console.log(fila); // Saída: ["Segundo", "Terceiro"]
```

---

## 6. Buscando e Verificando Elementos

### `.includes()` — Verifica se o item existe (retorna `true` ou `false`)
```javascript
const linguagens = ["HTML", "CSS", "JavaScript"];

console.log(linguagens.includes("JavaScript")); // Saída: true
console.log(linguagens.includes("Python"));     // Saída: false
```

### `.indexOf()` — Retorna o índice da primeira ocorrência do item (ou `-1` se não encontrar)
```javascript
const cidades = ["São Paulo", "Campinas", "Americana"];

console.log(cidades.indexOf("Campinas")); // Saída: 1
console.log(cidades.indexOf("Santos"));   // Saída: -1
```

---

## 7. Percorrendo um Array

### Usando `.forEach()`
O método `forEach` executa uma função para cada elemento do Array.

```javascript
const alunos = ["Lucas", "Mariana", "Pedro"];

alunos.forEach((aluno, indice) => {
  console.log(`${indice + 1}º Aluno: ${aluno}`);
});

/* Saída:
1º Aluno: Lucas
2º Aluno: Mariana
3º Aluno: Pedro
*/
```

---

## 8. Transformando e Filtrando Dados

### `.map()` — Cria um novo array transformando os itens
```javascript
const precos = [10, 20, 30];
const precosComDesconto = precos.map(preco => preco * 0.9);

console.log(precosComDesconto); // Saída: [9, 18, 27]
```

### `.filter()` — Cria um novo array apenas com os itens que passam em um teste
```javascript
const idades = [12, 18, 25, 15, 30];
const maioresDeIdade = idades.filter(idade => idade >= 18);

console.log(maioresDeIdade); // Saída: [18, 25, 30]
```

---

## Resumo Rápido dos Métodos

| Método / Propriedade | Descrição | Exemplo |
| :--- | :--- | :--- |
| `.length` | Retorna o tamanho do array | `arr.length` |
| `.push(item)` | Adiciona no final | `arr.push("Novo")` |
| `.unshift(item)` | Adiciona no início | `arr.unshift("Novo")` |
| `.pop()` | Remove do final | `arr.pop()` |
| `.shift()` | Remove do início | `arr.shift()` |
| `.includes(item)` | Checa se contém o item | `arr.includes("X")` |
| `.indexOf(item)` | Retorna a posição do item | `arr.indexOf("X")` |
| `.forEach()` | Executa uma ação para cada item | `arr.forEach(...)` |
| `.map()` | Modifica e retorna um novo array | `arr.map(...)` |
| `.filter()` | Filtra os itens por condição | `arr.filter(...)` |