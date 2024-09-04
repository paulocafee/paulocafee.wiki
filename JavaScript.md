# O tal do JavaScript

Em 1995, Brendan Eich, um funcionário da Netscape, criou o JavaScript. Originalmente concebida como uma linguagem de script para websites, ela complementava o uso de Java em aplicações web mais complexas. No entanto, sua integração com páginas web e suporte nativo nos navegadores a tornaram mais popular que o Java no **frontend web**.

## Essenciais

No JavaScript para criar um comentário de apenas uma linha utilizamos 2 barras `\\` e para comentar em múltiplas linhas utilizamos barra asterisco para iniciar e asterisco barra para finalizar `\* *\`

``` javascript
    //Aqui eu tenho um comentário de uma linha
    /*
        Agora eu posso comentar
        em mais de uma linha
    */
```

### Tipos de variáveis

No javaScript não precisamos declarar o tipo de variável que vamos utilizar, mas é sempre bom entender quais são os tipos de variáveis primitivas no javascript

``` javascript
    "string"    // utilizando as aspas eu posso declarar o tipo string, o tipo string é utilizado normalmente para guardar e/ou representar um texto
    1           // podemos utilizar números decimais (números 'inteiros') esses são os tipos int
    1.5         // ao utilizar ponto (.) eu declaro o tipo float em algumas linguagens também é conhecida como double ambas tem a mesma funcionalidade primaria, ela é utilizada para guardar números fracionados
    true        // a palavra true é uma das palavras reservadas do sistema ele significa 'verdade' o tipo do dado dele é o booleano ele nos retorna apenas um resultado de verdadeiro(true) ou falso(false)
```

## Operadores

### Operador de atribuição
>Os operadores de atribuição é utilizado para atribuir valores a variáveis.

```javascript
    nome_variavel = "uma variável bem legal..."
    outraVariavel = 25
    numero1 = 36.80
    ativo = true
```

### Operadores aritméticos
>Os operadores aritméticos usam valores numéricos (literais ou variáveis) como seus operandos e retornam um único valor numérico.

```javascript
    2 + 3 = 5   // soma
    2 - 3 = 1   // subtração
    2 * 3 = 6   // multiplicação
    3 / 2 = 1.5 // divisão
    3 % 2 = 1   //  resto da divisão (conhecido também como modulo)
```

### Operadores relacionais
>Um operador de comparação compara seus operandos e retorna um valor com base na veracidade da comparação.`Boolean`

```javascript
    <  // Operador "menor que".
    >  // Operador "maior que".
    <= // Operador "menor ou igual que".
    >= // Operador "maior ou igual que".
    == // Operador de igualdade
    != // Operador de desigualdade
```

Os operadores relacionais sempre vai nos retornar um resultado `Boolean` ou seja um resultado de verdadeiro ou falso.

```javascript
    1 < 10   // true
    1 > 10   // false
    10 <= 10 // true
    10 >= 10 // true
    10 == 10 // true
    10 != 10 // false
```

### Operadores Lógicos Binários
> Operadores lógicos são normalmente usados com boolean (logical) valores, e quando eles são, eles retornam um valor Boolean.


```javascript
    &&  // AND. (E)
    ||  // OR. (OU)
```

Os operadores lógicos é utilizados para termos 2 ou mais condições de validação, o operador `&&`(AND) é utilizado para validar que todas as condições sejam verdadeiras ou seja condição 1 E condição 2 devem ter o resultado `true` para então retornar um verdadeiro. O operador logico `||`(OR) é utilizado para validar que ao menos uma das condições seja verdadeira eu posso ter 3 condições onde duas é falsa e uma é verdadeira se eu estiver utilizando o operador `||` o resultado final seria `true`

```javascript
    10 == 10 && 11 != 11 // false
    //Nesse caso deu falso porque uma das afirmações é falsa
    10 == 10 || 11 != 11 // true
    //Nesse caso deu verdadeiro porque uma das afirmações é verdadeira
```

## Leitura Adicional
O [Mozilla Developer Network](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript) dispõe de uma excelente documentação sobre Javascript e seu uso nos browsers. E mais, é uma wiki, portanto conforme você vai aprendendo, mais você pode ir ajudando os outros compartilhando do seu conhecimento.

[Uma re-introdução do JavaScript](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Language_overview) pela MDN cobre muito dos conceitos abordados aqui em mais detalhes. Este guia fala somente sobre a linguagem JavaScript em si; se você quiser aprender mais sobre e como usar o JavaScript em páginas na web, comece aprendendo sobre Document Object Model

[Aprenda Javascript por Exemplos e com Desafios](https://www.learneroo.com/modules/64/nodes/350) é uma variação desse guia com desafios.


[JavaScript: The Definitive Guide](https://www.amazon.com/gp/product/0596805527/) é o guia clássico / livro de referência.