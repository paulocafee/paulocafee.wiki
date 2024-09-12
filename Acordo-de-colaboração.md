> Durante nossas aulas iremos desenvolver muitos códigos, e por isso precisamos criar alguns acordos por isso desenvolvi esse padrão para podemos nos ajudar internamente


## Nomes Variáveis 
Os nomes de variáveis podem ser criados de várias formas. Esses nomes podem ser usados para se referir a diferentes elementos no código. Aqui vamos listar os tipos de padrões e onde usar cada um deles.

Na programação nos temos alguns padrões de nomes eles são: `snake case, camel case, pascal case e kebab case`

- **snake_case**
    - snake case é o padrão que utiliza underline para separar as palavras então se eu tiver uma variável composta ela ficará: `nome_completo`.
- **camelCase**
    - camel case utiliza letras Maiúsculas para separar as palavras então ficaria: `nomeCompleto`, note que a primeira letra é minuscula.
- **PascalCase**
    - Pascal Case é semelhante ao camel case, mas diferente do seu antecessor ele começa com letra maiúscula `NomeCompleto`
- **kebab-case**
    - kebab case, ele utiliza o travessão '-' para separar as palavras: `nome-completo`, diferente dos nossos padrões anteriores esse é utilizado para nome de arquivos, principalmente arquivos de imagens e audios. 

*Onde utilizamos cada um?*
- snake_case e camelCase utilizamos para criar variáveis, o uso fica mais a gosto particular de qual usar
- PascalCase utilizamos em funções e classes
- kebab-case vamos utilizar para nomear os arquivos de `assets`

***exemplos***:
```php
//PHP
$snake_case   // variáveis
$camelCase    // variáveis
PascalCase()  // funções, classes

/** Outras regrinhas que podemos seguir
* palavra singular: variáveis, classes  
* palavra plural: arrays, json, object */
```

```javascript
// JavaScript
var snake_case   // variáveis
var camelCase    // variáveis
PascalCase()     // funções, classes

/** Outras regrinhas que podemos seguir
* palavra singular: variáveis, classes  
* palavra plural: arrays, json, object */

```

*observação:* em `html` utilizamos a terminologia classe para a identificação de um grupo de elemento, a  gente acaba por adota o padrão de variáveis   

## Indentação

para criar uma boa leitura de cada bloco de código utilizamos a identação, ela é feita utilizando 2 espaços ou a tecla TAB que também equivale a 4 espaços, vamos colocar esse espaçamento sempre que tivemos um comando dentro do outro exemplos

```php

if(condição){
    //aqui eu escrevo meu código
    //notem que eu não começo no mesmo nível que o IF
}

while(condição){
    //aqui eu escrevo meu código
    //notem que eu não começo no mesmo nível que o WHILE
}
```

Na maioria das linguagens, usamos chaves `{}`. Sempre que houver código dentro delas, vamos indentar o conteúdo para demonstrar que estamos dentro daquele bloco de código. Com isso, criamos níveis de indentação, um dentro do outro.

```php
if(condição){
    // Identação 'nível 1'
    // 1 TAB
    if (condição){
        // Identação 'nível 2'
        // note que agora eu estou 2 TABs a frente
        if (condição){
            // Identação 'nível 3'
            // note que agora eu estou 3 TABs a frente
        }
    }
}
while(condição){
    //1 TAB
    while (condição){
        //2 TABs
        while(condição){
            //3 TABs
        }
    }
}

```
Conforme formos codando, vamos indentando o código. Dessa forma, conseguimos identificar com mais clareza onde cada coisa se encontra


```bash
/projeto
│
├── /assets
│   ├── /images
│   ├── /audios
│   ├── /videos
│   ├── /css
│   │   ├── styles.css
│   │   └── styles.min.css
│   ├── /js
│   │   ├── main.js
│   │   └── main.min.js
│   └── /fonts (opcional)
│
├── /php
│   ├── /includes
│   ├── /templates
│   └── config.php
│
├── /sass (ou /scss)
│   ├── /partials
│   └── main.scss
│
├── /lib
│   ├── /bootstrap
│   └── /jquery
│
├── /dist (opcional)
│   ├── /css
│   ├── /js
│   ├── /images
│   └── /fonts
│
├── index.html
└── README.md

```