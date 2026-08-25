# Acordo de colaboração

## Introdução

> Este documento reúne alguns padrões simples que ajudam a manter o código organizado, legível e mais fácil de manter em grupo. A ideia não é complicar o trabalho, e sim criar uma base comum para todos.

## 1. Nomeação de variáveis

Na programação, os nomes usados para variáveis, funções e arquivos precisam ser claros e consistentes. Existem alguns padrões comuns:

- **snake_case**: usa underline para separar palavras.
  - Exemplo: `nome_completo`
- **camelCase**: a primeira palavra fica em minúsculo e as seguintes começam com maiúscula.
  - Exemplo: `nomeCompleto`
- **PascalCase**: semelhante ao camelCase, mas começa com maiúscula.
  - Exemplo: `NomeCompleto`
- **kebab-case**: usa hífen para separar palavras.
  - Exemplo: `nome-completo`

### Quando usar cada um?

- **snake_case** e **camelCase**: normalmente para variáveis.
- **PascalCase**: usado em classes e funções.
- **kebab-case**: usado principalmente em nomes de arquivos e recursos como imagens.

### Exemplos

```php
// PHP
$snake_case
$camelCase
PascalCase()
```

```javascript
// JavaScript
var snake_case
var camelCase
PascalCase()
```

> Em HTML, o termo mais comum é “classe”, então a ideia é seguir o padrão visual e organizacional da linguagem, sem perder a consistência.

## 2. Indentação

Indentação é a organização visual do código. Ela mostra claramente onde cada bloco começa e termina. Isso facilita muito a leitura e ajuda a evitar erros.

### Regra geral

Quando um bloco de código estiver dentro de outro, ele deve ser recuado.

```php
if (condicao) {
    // código dentro do if
    if (outraCondicao) {
        // código dentro do if interno
    }
}
```

Esse recuo pode ser feito com espaços ou com a tecla `TAB`. O importante é manter a sequência e a organização do código.

## 3. Nomes claros

Evite nomes muito curtos ou pouco explicativos, como `x`, `a`, `dado`. Prefira nomes que deixem claro a função do elemento.

Exemplos:

```php
$nome = "João";
$idade = 18;
$valor_total = 150.00;
```

## 4. Comentários

Comentários ajudam a documentar partes importantes do código. Use-os para explicar trechos mais complexos, mas sem exagerar.

```php
// Calcula a média das notas do aluno
$media = ($n1 + $n2 + $n3) / 3;
```

## 5. Organização do projeto

- mantenha arquivos e pastas com nomes coerentes;
- organize o código por partes e funções;
- evite misturar responsabilidades em um único bloco;
- sempre que possível, separe lógica, visual e dados.

## 6. Boas práticas para o grupo

- escreva código de forma legível;
- mantenha a consistência de nomes;
- use indentação corretamente;
- deixe o código fácil de entender para outra pessoa;
- prefira clareza em vez de “gambiarra”.

> O objetivo desta wiki e deste acordo é facilitar a colaboração entre alunos, professores e projetos. Código bom não é apenas aquele que funciona, mas também aquele que consegue ser lido com facilidade por outras pessoas.

---

[Voltar para a Home](Home)
