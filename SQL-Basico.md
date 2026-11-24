# SQL — Guia Básico de Consulta e Manipulação

## Introdução

**SQL** (*Structured Query Language*) é a linguagem padrão para trabalhar com bancos de dados relacionais. Com ela, você pode criar estruturas, inserir registros, consultar, filtrar, organizar e relacionar informações armazenadas em tabelas.

---

## O que você aprende com SQL?

Em projetos reais, os dados ficam armazenados em bancos. O SQL permite:

- **estruturar** bancos e tabelas com chaves primárias e estrangeiras;
- **localizar** informações específicas;
- **juntar** dados de diferentes tabelas relacionadas;
- **filtrar** registros por regras e condições;
- **ordenar** e **agrupar** resultados para relatórios e análises.

---

## Comandos Essenciais (O Básico do Básico)

### 1. Estrutura e Inserção (DDL e DML)
- `CREATE DATABASE` / `CREATE TABLE`: cria o banco de dados e suas tabelas.
- `INSERT INTO`: insere novos registros nas tabelas.
- `PRIMARY KEY` / `FOREIGN KEY`: garante a identificação única e o relacionamento entre tabelas.

### 2. Consulta e Filtragem (DQL)
- `SELECT`: define quais colunas você quer visualizar (`SELECT *` traz todas).
- `FROM`: indica de qual tabela os dados virão.
- `WHERE`: aplica filtros e condições para buscar registros específicos.
- `LIKE`: busca por padrões em textos (ex.: `'A%'` para nomes que começam com A).
- `ORDER BY`: ordena os resultados de forma crescente (`ASC`) ou decrescente (`DESC`).
- `JOIN` (`INNER JOIN`, `LEFT JOIN`): combina dados de duas ou mais tabelas relacionadas por chaves.

### 3. Agregação e Agrupamento
- `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()`: funções matemáticas para contar, somar ou tirar médias.
- `GROUP BY`: agrupa linhas com valores iguais para aplicar funções de agregação.
- `HAVING`: filtra os resultados *após* o agrupamento (funciona como um `WHERE` para grupos).

---

## Relação com Outras Tecnologias Web

- **[HTML](HTML)**: organiza a estrutura e os formulários da interface.
- **[JavaScript](JavaScript)**: traz interatividade e validações no navegador.
- **[PHP](PHP)**: conecta a aplicação web ao banco, recebe dados de formulários (`$_POST` / `$_GET`) e executa consultas SQL.
- **[Git](Git)**: controla o histórico e as versões do projeto.

> A linguagem SQL é fundamental para quem quer trabalhar com sistemas, relatórios, cadastros e aplicações web que dependem de dados.

---

## Relacionados

- [Home](Home)
- [HTML](HTML)
- [JavaScript](JavaScript)
- [PHP](PHP)
- [Git](Git)