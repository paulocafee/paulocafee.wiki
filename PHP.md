# PHP

## Introdução

PHP é uma linguagem de programação muito utilizada no desenvolvimento web. Ela permite processar dados, trabalhar com formulários, acessar banco de dados e gerar conteúdo dinâmico em páginas.

## O que o PHP faz?

Enquanto HTML define a estrutura da página, o PHP pode gerar conteúdo de forma dinâmica. Por exemplo, ele pode ler dados de um formulário, consultar informações em um banco e montar uma tabela ou página com essas informações.

## Estrutura básica

```php
<?php
$nome = "João";
echo "Olá, $nome!";
?>
```

## Conceitos importantes

- variável: guarda um valor;
- laço: repete instruções;
- condição: executa trechos conforme uma regra;
- array: guarda vários valores em uma mesma estrutura;
- função: organiza e reutiliza trechos de código.

## Relação com outras tecnologias

- [HTML](HTML) cria a estrutura da página;
- [JavaScript](JavaScript) trabalha a interatividade no navegador;
- [SQL](SQL) acessa e manipula dados armazenados;
- [Git](Git) controla versões do projeto.

> Em PHP, o aprendizado se torna mais forte quando você pratica com listas, tabelas e estruturas repetitivas. Isso ajuda a entender como a lógica se transforma em páginas dinâmicas.

## Relacionados

- [Home](Home)
- [HTML](HTML)
- [JavaScript](JavaScript)
- [SQL](SQL)

---

# Atividade de laço em PHP
1. Crie uma lista de informações contendo o modelo, cor, placa, ano, marca, quantidade de portas, tipo (Automóvel, Ciclomotor, Motocicleta...) de veículos, preencha essa lista com ao menos 20 modelo de veículos 

2. Utilizando o laço em PHP crie uma tabela usando essas informações
    - `resultado esperado`
    - ![image](./img/resultado_php.png)
    - personalize a tabela ao seu gosto... 
    
3. Crie 2 botões de ações em cada linha da tabela
    - primeiro botão editar
    - segundo botão excluir

4. **Desenvolva a função dos dois botões a cima (Desafio)**
    - Dicas:
    - [unset](https://www.php.net/manual/en/function.unset.php)
    - [array_replace](https://www.php.net/manual/en/function.unset.php)
    - Documente o uso dessas ferramentas em suas palavras
