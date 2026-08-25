# Banco de dados: consulta e manipulação de dados

Nesta atividade, vamos trabalhar com formulários em PHP e consultas SQL para manipular informações de filmes e artistas. A ideia é praticar a relação entre banco de dados, lógica de programação e interface web.

## 1. Formulários em PHP

### Atividade 1: radio button
Crie um formulário com opções de gênero de filmes usando `radio button`. Ao enviar, o PHP deve exibir a opção selecionada.

Exemplo de resultado:

```text
Você escolheu o gênero Ação
```

### Atividade 2: checkbox
Crie um formulário com opções de gênero usando `checkbox`, permitindo selecionar mais de uma opção. Ao enviar, o PHP deve mostrar todas as opções escolhidas.

Exemplo de resultado:

```text
Você escolheu o gênero Ação, aventura e ficção
```

### Atividade 3: radio button em tabela
Agora, ao enviar a seleção do `radio button`, exiba o resultado em formato de tabela.

### Atividade 4: checkbox em tabela
Agora, ao enviar as opções do `checkbox`, exiba o resultado em formato de tabela.

## 2. Consulta de filmes

Crie um sistema que permita consultar dados em uma base de filmes. A busca pode ser feita por:

- nome do filme;
- nome do artista;
- ano de lançamento;
- ano de nascimento do artista.

### Estrutura do banco de dados

```sql
CREATE DATABASE IF NOT EXISTS bd_filmes;
USE bd_filmes;
```

```sql
CREATE TABLE tb_filme (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    genero VARCHAR(50) NOT NULL,
    ano_lancamento INT NOT NULL,
    diretor VARCHAR(100) NOT NULL
);

CREATE TABLE tb_artista (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    ano_nascimento INT NOT NULL
);

CREATE TABLE tb_filme_artista (
    id INT AUTO_INCREMENT PRIMARY KEY,
    id_filme INT,
    id_artista INT,
    FOREIGN KEY (id_filme) REFERENCES tb_filme(id),
    FOREIGN KEY (id_artista) REFERENCES tb_artista(id)
);
```

### Inserindo dados

```sql
INSERT INTO tb_filme (nome, genero, ano_lancamento, diretor) VALUES
    ('Pulp Fiction', 'Drama', 1994, 'Quentin Tarantino'),
    ('Inception', 'Sci-Fi', 2010, 'Christopher Nolan'),
    ('The Matrix', 'Sci-Fi', 1999, 'The Wachowskis'),
    ('Forrest Gump', 'Drama', 1994, 'Robert Zemeckis'),
    ('The Shawshank Redemption', 'Drama', 1994, 'Frank Darabont'),
    ('Interstellar', 'Sci-Fi', 2014, 'Christopher Nolan'),
    ('Titanic', 'Romance', 1997, 'James Cameron'),
    ('The Dark Knight', 'Action', 2008, 'Christopher Nolan'),
    ('Avatar', 'Sci-Fi', 2009, 'James Cameron'),
    ('The Godfather', 'Crime', 1972, 'Francis Ford Coppola'),
    ('Schindler''s List', 'Biography', 1993, 'Steven Spielberg'),
    ('Gladiator', 'Action', 2000, 'Ridley Scott'),
    ('The Silence of the Lambs', 'Crime', 1991, 'Jonathan Demme'),
    ('The Lord of the Rings: The Fellowship of the Ring', 'Fantasy', 2001, 'Peter Jackson'),
    ('Inglourious Basterds', 'Adventure', 2009, 'Quentin Tarantino'),
    ('Fight Club', 'Drama', 1999, 'David Fincher'),
    ('The Departed', 'Crime', 2006, 'Martin Scorsese'),
    ('The Dark Knight Rises', 'Action', 2012, 'Christopher Nolan'),
    ('Goodfellas', 'Biography', 1990, 'Martin Scorsese'),
    ('The Green Mile', 'Crime', 1999, 'Frank Darabont'),
    ('The Revenant', 'Adventure', 2015, 'Alejandro González Iñárritu'),
    ('Forrest Gump', 'Drama', 1994, 'Robert Zemeckis'),
    ('The Prestige', 'Drama', 2006, 'Christopher Nolan'),
    ('The Usual Suspects', 'Crime', 1995, 'Bryan Singer'),
    ('Léon: The Professional', 'Crime', 1994, 'Luc Besson'),
    ('The Sixth Sense', 'Drama', 1999, 'M. Night Shyamalan'),
    ('American History X', 'Drama', 1998, 'Tony Kaye'),
    ('Saving Private Ryan', 'Drama', 1998, 'Steven Spielberg'),
    ('City of God', 'Crime', 2002, 'Fernando Meirelles'),
    ('The Intouchables', 'Biography', 2011, 'Olivier Nakache');
```

```sql
INSERT INTO tb_artista (nome, ano_nascimento) VALUES
    ('John Travolta', 1954),
    ('Uma Thurman', 1970),
    ('Leonardo DiCaprio', 1974),
    ('Ellen Page', 1987),
    ('Keanu Reeves', 1964),
    ('Laurence Fishburne', 1961),
    ('Anne Hathaway', 1982),
    ('Tom Hanks', 1956),
    ('Morgan Freeman', 1937),
    ('Al Pacino', 1940),
    ('Quentin Tarantino', 1963),
    ('Christopher Nolan', 1970),
    ('James Cameron', 1954),
    ('Robert Zemeckis', 1952),
    ('Steven Spielberg', 1946),
    ('Martin Scorsese', 1942),
    ('Frank Darabont', 1959),
    ('Peter Jackson', 1961),
    ('David Fincher', 1962),
    ('Jonathan Demme', 1944),
    ('Ridley Scott', 1937),
    ('Alejandro González Iñárritu', 1963),
    ('Luc Besson', 1959),
    ('M. Night Shyamalan', 1970),
    ('Tony Kaye', 1952),
    ('Bryan Singer', 1965),
    ('Fernando Meirelles', 1955),
    ('Olivier Nakache', 1973);
```

```sql
INSERT INTO tb_filme_artista (id_filme, id_artista) VALUES
    (1, 11),
    (1, 12),
    (2, 13),
    (2, 3),
    (3, 14),
    (3, 5),
    (4, 15),
    (4, 7),
    (5, 16),
    (5, 9),
    (6, 12),
    (6, 17),
    (7, 13),
    (7, 18),
    (8, 12),
    (8, 19),
    (9, 13),
    (9, 20),
    (10, 14),
    (10, 21),
    (11, 11),
    (11, 22);
```

## 3. Desafio final

Crie um campo de busca que permita consultar o banco por:

- nome do filme;
- nome do artista;
- ano de lançamento;
- ano de nascimento do artista.

Esse desafio ajuda a entender melhor como funciona a pesquisa em sistemas reais e como os dados ficam organizados em tabelas relacionadas.

> O principal objetivo aqui é entender a lógica de relacionamento entre tabelas e a prática de consultas em bancos de dados.

- [SQL](SQL)
- [PHP](PHP)
- [HTML](HTML)
```