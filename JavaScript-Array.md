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
> Dica: a função `includes()` pode ser usada junto a `string`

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

---

## 9. Exercícios Práticos Guiados (Passo a Passo)

### Exercício 1 — Adicionando item a um pedido

> **Pergunta:** Durante o fechamento de um pedido online, o array `["Teclado Mecânico", "Mouse Gamer"]` já contém dois itens e o cliente resolveu incluir `"Headset USB"`. Crie uma função `fnAdicionarProduto(lista, novoItem)` que adicione o novo item ao final do array e mostre a lista atualizada no terminal.

#### Como resolver
1. Declare a função `fnAdicionarProduto` recebendo dois parâmetros: `lista` (o array) e `novoItem` (o produto a ser incluído).
2. Use `.push(novoItem)` para inserir o novo produto no final da lista.
3. Exiba o array atualizado com `console.log()`.

```javascript
function fnAdicionarProduto(lista, novoItem) {
  lista.push(novoItem);
  console.log("Lista atualizada:", lista);
}

const carrinho = ["Teclado Mecânico", "Mouse Gamer"];
fnAdicionarProduto(carrinho, "Headset USB");
// Saída: Lista atualizada: ["Teclado Mecânico", "Mouse Gamer", "Headset USB"]
```

#### Por que foi feito assim?
* **Parâmetros (`lista`, `novoItem`)** tornam a função reutilizável: ela funciona para qualquer array e qualquer produto, não apenas para esse exemplo fixo.
* **`.push()`** é o método padrão para acrescentar elementos no fim de um array mantendo a ordem dos itens que já estavam lá (como um carrinho de compras).
* Arrays declarados com `const` podem ter seu conteúdo alterado com `.push()` — o que não pode ser feito é reatribuir a variável inteira (`carrinho = [...]`).

---

### Exercício 2 — Consultando posição e existência de um item

> **Pergunta:** Em um mercado, os corredores seguem a ordem `["Arroz", "Feijão", "Açúcar", "Café", "Sal"]` e um repositor precisa saber a posição exata de `"Café"` e conferir se `"Macarrão"` consta no array. Crie uma função `fnConsultarCorredor(lista, item)` que retorne ou exiba a posição encontrada ou o aviso de que o item não está no array.

#### Como resolver
1. Crie a função `fnConsultarCorredor(lista, item)`.
2. Use `lista.indexOf(item)` para buscar o índice do item e guarde o resultado em uma variável (ex.: `indice`).
3. Faça uma estrutura `if / else`: se `indice !== -1`, exiba a posição (lembrando que o índice começa em `0`); caso contrário, exiba a mensagem de que o item não foi encontrado.

```javascript
function fnConsultarCorredor(lista, item) {
  const indice = lista.indexOf(item);

  if (indice !== -1) {
    console.log(`O item "${item}" está no índice ${indice} (posição ${indice + 1}).`);
    return indice;
  } else {
    console.log(`Aviso: o item "${item}" não está no array.`);
    return -1;
  }
}

const corredores = ["Arroz", "Feijão", "Açúcar", "Café", "Sal"];

fnConsultarCorredor(corredores, "Café");     // Índice 3 (posição 4)
fnConsultarCorredor(corredores, "Macarrão"); // Aviso: não está no array
```

#### Por que foi feito assim?
* O `.indexOf()` já faz dois trabalhos de uma vez: **verifica se existe** e **devolve o índice**. Quando o item não existe, ele sempre retorna `-1`.
* Testar `indice !== -1` é mais direto do que chamar `.includes()` antes e depois `.indexOf()`, evitando percorrer o array duas vezes.
* Mostrar tanto o **índice** (`3`) quanto a **posição humana** (`indice + 1` = `4º`) ajuda o aluno a não confundir indexação em `0` com contagem comum.

---

### Exercício 3 — Reajustando um valor por índice

> **Pergunta:** A tabela de preços base de um lanche está armazenada em `[15.00, 25.00, 40.00]` e o segundo item sofreu reajuste para `28.50`. Crie uma função `fnAtualizarPreco(lista, indice, novoValor)` que altere o valor na posição informada e exiba o array modificado no terminal.

#### Como resolver
1. Defina `fnAtualizarPreco(lista, indice, novoValor)`.
2. Valide se o `indice` é válido (não é menor que `0` e não passa do tamanho do array).
3. Acesse diretamente `lista[indice] = novoValor` para substituir o preço.
4. Mostre o array modificado no terminal.

```javascript
function fnAtualizarPreco(lista, indice, novoValor) {
  if (indice < 0 || indice >= lista.length) {
    console.log("Erro: índice inválido para esta tabela de preços.");
    return;
  }

  lista[indice] = novoValor;
  console.log("Tabela atualizada:", lista);
}

const precosLanches = [15.00, 25.00, 40.00];

// "Segundo item" = índice 1 (já que começa em 0)
fnAtualizarPreco(precosLanches, 1, 28.50);
// Saída: Tabela atualizada: [15, 28.5, 40]
```

#### Por que foi feito assim?
* Como o array começa no índice `0`, o **primeiro** item é `0` (`15.00`) e o **segundo** item é `1` (`25.00`). Deixar isso explícito evita um dos erros mais comuns de quem começa.
* Atribuição direta (`lista[indice] = novoValor`) é o jeito mais simples e natural de sobrescrever um valor quando você já sabe a posição exata.
* A checagem de limites (`indice < 0 || indice >= lista.length`) é uma boa prática de segurança para evitar passar um índice inexistente.

---

### Exercício 4 — Validando login antes de cadastrar

> **Pergunta:** Um sistema de cadastro recebe novos logins e já possui `"joao.silva"`, `"maria.souza"` e `"pedro.lima"` em um array. Verifique se um novo login já existe antes de inserir: se não existir, adicione ao array e confirme; se já existir, informe que o login está indisponível.

#### Como resolver
1. Crie um array com os logins já cadastrados.
2. Verifique com `.includes(novoLogin)` se o login já está presente.
3. Se retornar `true`, avise que o login está indisponível.
4. Se retornar `false`, use `.push(novoLogin)` para cadastrar e exiba uma mensagem de confirmação.

```javascript
const loginsCadastrados = ["joao.silva", "maria.souza", "pedro.lima"];

function fnCadastrarLogin(listaLogins, novoLogin) {
  if (listaLogins.includes(novoLogin)) {
    console.log(`O login "${novoLogin}" já está em uso e está indisponível.`);
  } else {
    listaLogins.push(novoLogin);
    console.log(`Login "${novoLogin}" cadastrado com sucesso!`);
  }
}

fnCadastrarLogin(loginsCadastrados, "maria.souza"); // Indisponível
fnCadastrarLogin(loginsCadastrados, "ana.costa");   // Cadastrado com sucesso
console.log("Logins atuais:", loginsCadastrados);
```

#### Por que foi feito assim?
* O `.includes()` retorna um booleano (`true` ou `false`), o que encaixa perfeitamente na condição de um `if / else`.
* Fazer a validação **antes** do `.push()` impede duplicidades no sistema — uma regra de negócio clássica em cadastros.
* *(Dica extra)*: em sistemas reais, costuma-se normalizar strings com `.trim().toLowerCase()` antes de comparar, para que `"Maria.Souza "` não burle a verificação.

---

### Exercício 5 — Filtrando nomes por letra inicial

> **Pergunta:** A partir de um array com os nomes `"Amanda"`, `"Carlos"`, `"Arthur"`, `"Bruna"`, `"Alice"` e `"Diego"`, a secretaria quer listar apenas quem começa com uma letra específica, como `"A"`. Filtre os nomes pela inicial informada e exiba o resultado no terminal.

#### Como resolver
1. Crie uma função que receba a lista de nomes e a letra inicial desejada (ex.: `fnFiltrarPorInicial(nomes, inicial)`).
2. Utilize `.filter()` para percorrer o array e manter apenas os itens cuja primeira letra (`nome[0]`) corresponda à inicial.
3. Exiba o novo array filtrado no terminal.

```javascript
const nomes = ["Amanda", "Carlos", "Arthur", "Bruna", "Alice", "Diego"];

function fnFiltrarPorInicial(listaNomes, inicial) {
  const letraAlvo = inicial.toUpperCase();

  const filtrados = listaNomes.filter((nome) => {
    return nome[0].toUpperCase() === letraAlvo;
  });

  console.log(`Nomes iniciados com "${letraAlvo}":`, filtrados);
  return filtrados;
}

fnFiltrarPorInicial(nomes, "A");
// Saída: Nomes iniciados com "A": ["Amanda", "Arthur", "Alice"]
```

#### Por que foi feito assim?
* O `.filter()` foi criado exatamente para gerar um **novo array** contendo só os elementos que atendem a uma condição — sem alterar o array original `nomes`.
* Acessar `nome[0]` funciona porque, em JavaScript, uma string também pode ser consultada por índice (o caractere na posição `0` é a primeira letra).
* Aplicar `.toUpperCase()` tanto na inicial quanto em `nome[0]` evita que a busca falhe se alguém digitar `"a"` minúsculo ou se houver variação de caixa.