# JavaScript

## Introdução

JavaScript é uma linguagem de programação muito usada no desenvolvimento web. Ela permite criar interatividade em páginas, validar formulários, alterar conteúdos da página e até construir aplicações mais complexas.

## O que ele faz?

JavaScript pode ser usado para:

- alterar texto e elementos HTML;
- responder a eventos do usuário, como clique e teclado;
- validar campos de formulário;
- criar animações e efeitos visuais;
- trabalhar com dados e lógica de programação;
- conectar a APIs e integrar sistemas.

Em resumo, HTML define a estrutura, CSS define o visual e JavaScript define o comportamento.

## Comentários

Comentários são úteis para explicar trechos do código ou deixar anotações para o futuro.

```javascript
// Comentário de uma linha

/*
Comentário em
várias linhas
*/
```

## Variáveis

Em JavaScript, usamos variáveis para guardar valores. Podemos armazenar textos, números, valores lógicos e outros tipos de dados.

```javascript
let nome = "João";
let idade = 18;
let aprovado = true;
let altura = 1.75;
```

### Tipos básicos

```javascript
"texto" // string
25 // number
1.75 // number decimal
true // boolean
false // boolean
null // valor vazio
undefined // valor não definido
```

## Operadores de atribuição

O operador `=` serve para atribuir valor a uma variável.

```javascript
let nome = "Maria";
let numero = 10;
let ativo = true;
```

## Operadores aritméticos

Esses operadores fazem cálculos matemáticos.

```javascript
let soma = 2 + 3;       // 5
let subtracao = 5 - 2; // 3
let multiplicacao = 4 * 2; // 8
let divisao = 10 / 2;   // 5
let resto = 10 % 3;    // 1
```

## Operadores relacionais

Comparações retornam `true` ou `false`.

```javascript
console.log(5 > 3);     // true
console.log(3 < 1);     // false
console.log(10 >= 10);  // true
console.log(7 <= 5);    // false
console.log(4 == 4);    // true
console.log(4 != 5);    // true
```

> O operador `==` compara valores. O `===` compara também o tipo do valor.

## Operadores lógicos

Usados para combinar condições.

```javascript
let idade = 20;
let maiorDeIdade = idade >= 18;
let aluno = true;

console.log(maiorDeIdade && aluno); // true
console.log(maiorDeIdade || aluno); // true
```

### `&&` (AND)
Retorna verdadeiro somente se todas as condições forem verdadeiras.

### `||` (OR)
Retorna verdadeiro se pelo menos uma condição for verdadeira.

## Estruturas condicionais

Condicionais permitem tomar decisões no código.

### `if`

```javascript
let idade = 18;

if (idade >= 18) {
  console.log("Você é maior de idade.");
}
```

### `if / else`

```javascript
let nota = 7;

if (nota >= 6) {
  console.log("Aprovado");
} else {
  console.log("Reprovado");
}
```

### `else if`

```javascript
let nota = 8;

if (nota >= 9) {
  console.log("Excelente");
} else if (nota >= 6) {
  console.log("Bom");
} else {
  console.log("Precisa estudar mais");
}
```

## Laços de repetição

Laços são usados quando queremos repetir uma ação várias vezes.

### `for`

```javascript
for (let i = 0; i < 5; i++) {
  console.log(i);
}
```

Esse laço imprime os valores 0, 1, 2, 3 e 4.

### `while`

```javascript
let contador = 0;

while (contador < 3) {
  console.log(contador);
  contador++;
}
```

## Funções

Funções ajudam a organizar o código e reaproveitar trechos de lógica.

```javascript
function saudacao(nome) {
  return "Olá, " + nome + "!";
}

console.log(saudacao("Ana"));
```

Uma função pode receber parâmetros e retornar um valor.

## Console

O `console.log()` é muito usado para mostrar informações no console do navegador ou no terminal.

```javascript
console.log("Mensagem de teste");
console.log(10 + 5);
```

## Exemplo completo

```javascript
let nome = "Carlos";
let idade = 20;

if (idade >= 18) {
  console.log("Olá, " + nome + ". Você é maior de idade.");
} else {
  console.log("Olá, " + nome + ". Você ainda é menor de idade.");
}
```

## Boas práticas

- use nomes de variáveis claros;
- evite códigos confusos e repetitivos;
- sempre indente o código corretamente;
- teste o programa em pequenas partes;
- comente trechos importantes quando necessário.

## Relacionados

- [Home](Home)
- [HTML](HTML)
- [PHP](PHP)
- [SQL](SQL)

## Leitura complementar

- [MDN - JavaScript](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
- [Uma reintrodução ao JavaScript](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/A_re-introduction_to_JavaScript)
- [W3Schools - JavaScript](https://www.w3schools.com/js/)

> A melhor forma de aprender JavaScript é escrever código, testar e corrigir erros. Erro faz parte do processo e é uma etapa importante da aprendizagem.