# SQL

## Introdução

SQL é a linguagem padrão para trabalhar com bancos de dados relacionais. Com ela, você pode consultar, filtrar, organizar e relacionar informações armazenadas em tabelas.

## O que você aprende com SQL?

Em projetos reais, os dados são armazenados em bancos. O SQL permite:

- localizar informações específicas;
- juntar dados de diferentes tabelas;
- filtrar registros por regras e condições;
- ordenar resultados;
- agrupar dados para análise.

## Conceitos básicos

- `SELECT`: seleciona colunas;
- `FROM`: define a tabela utilizada;
- `WHERE`: filtra registros;
- `LIKE`: busca por padrões;
- `ORDER BY`: ordena os resultados;
- `JOIN`: combina dados de duas ou mais tabelas.

## Relação com outras áreas da programação

- [HTML](HTML) organiza a interface;
- [JavaScript](JavaScript) torna a página interativa;
- [PHP](PHP) pode consumir dados do banco;
- [Git](Git) controla o histórico do projeto.

> A linguagem SQL é fundamental para quem quer trabalhar com sistemas, relatórios, cadastros e aplicações web que dependem de dados.

## Relacionados

- [Home](Home)
- [HTML](HTML)
- [JavaScript](JavaScript)
- [PHP](PHP)
- [Git](Git)

---

# 50 Respostas SQL (Apenas SELECT, WHERE, LIKE, JOIN, ORDER BY)

## [Banco de Referencia](img/sql/db_escola-202511100135.sql)

## Parte 1: Questões Simples (SELECT, WHERE, LIKE, ORDER BY)

1. Liste o nome completo e o id_aluno de todos os estudantes cadastrados, ordenando pelo nome do aluno.
2. Quais são as siglas e os nome_curso de todos os cursos que possuem exatamente 1200 horas de carga_horaria?
3. Exiba o nome e a especialidade de todos os docentes que são especializados em 'Programação'.
4. Liste o id_sala, numero_sala e capacidade de todas as salas que são do tipo 'TEORICA'.
5. Quais são as sigla_turma que ocorrem no turno 'TARDE'?
6. Encontre o id_aluno e o nome do aluno cujo ID é 149.
7. Liste o nome_sala e o numero_sala de todas as salas que têm uma capacidade máxima de 30.
8. Quais cursos (apenas a sigla) têm 1000 horas de carga horária?
9. Liste o nome dos alunos cujo nome começa com a letra 'W'.
10. Exiba o nome e a especialidade do docente com id_docente igual a 7.
11. Liste todas as siglas de turmas que têm o turno 'NOITE' e cujo id_curso_fk é 2 (TII).
12. Liste o nome de todos os alunos que nasceram exatamente em doze de março de dois mil e cinco.
13. Quais turmas (siglas) foram alocadas no Lab de Hardware?
14. Liste o id_curso e o nome_curso de todos os cursos, exceto aqueles com carga_horaria menor ou igual 800 horas.
15. Liste os nomes de todos os docentes que não são especializados em 'Enfermagem'.

## Parte 2: Questões Moderadas (JOINs Simples)
16. Liste o nome e o id_aluno de todos os alunos que estão matriculados na turma com id_turma_fk igual a 17 (ENF01). (Use tb_alunos e tb_aluno_turma).
17. Qual é o nome do curso correspondente ao id_curso = 10?
18. Liste o nome dos docentes que estão qualificados para o curso cujo id_curso_fk é 19.
19. Encontre a sigla_turma e o turno de todas as turmas que estão alocadas na sala com id_sala_fk igual a 11 (Laboratório de Enfermagem).
20. Liste a sigla do curso e o nome_curso para todas as turmas cujo id_turma esteja entre 56 e 60. (Use tb_turmas e tb_cursos).
21. Liste a nome_sala de todas as salas que são utilizadas por turmas do turno 'MANHA'.
22. Liste o id_docente e o nome dos professores que estão qualificados para o curso de 'Redes de Computadores' (id_curso = 5).
23. Liste o nome dos alunos que estão matriculados na turma de sigla 'SGT04'.
24. Encontre o nome_curso de todas as turmas que estão alocadas na sala 'Laboratório de Hardware'.
25. Liste o id_aluno_turma e o id_aluno_fk para todas as matrículas no ADM08.

## Parte 3: Questões Complexas (Multi-JOINs e Filtros Específicos)
26. Liste o nome do aluno e a sigla_turma para todos os alunos que estão matriculados na turma TI25.
27. Encontre o nome do docente e o nome_curso para as associações onde o docente tem id_docente = 3.
28. Liste a sigla_turma e o nome_sala para as turmas do curso 'Administração' que estão alocadas em salas com capacidade igual a 40..
29. Liste o nome de todos os alunos que estão matriculados na turma TI26 OU na turma TI30.
30. Liste os nomes de todas as salas que são do tipo 'LABORATORIO' E que possuem uma capacidade menor que 35.
31. Liste o nome_curso de todos os cursos para os quais a docente 'Diana Prince' está qualificado.
32. Qual é a sigla_turma e o nome_curso de todas as turmas que utilizam a sala 'Laboratório de Enfermagem'?
33. Liste o nome dos alunos que estão matriculados na turma 'TI29'.
34. Liste o nome do docente e a sigla do curso para as qualificações do docente com id_docente_fk = 5.
35. Liste a sigla_turma e o nome_curso para as turmas que pertencem aos cursos TI (id_curso = 1) OU TII.
36. Liste o nome_curso de todos os cursos, excluindo 'Técnico em Informática' (id_curso = 1).
37. Encontre o nome_sala e a sigla_turma para as turmas do turno 'NOITE' que estão alocadas em salas de tipo 'TEORICA'.
38. Liste o nome do aluno e o id_turma_fk para as matrículas com id_aluno_fk igual a 40 (The Narrator).
39. Liste a sigla_turma e o nome_curso para as turmas cujo curso tenha a carga_horaria de 800 horas.
40. Encontre o nome e a especialidade do docente que tem o id_docente 11.
41. Liste a sigla_turma e o nome_curso para as turmas cujo turno é 'MANHA'. (Use tb_turmas e tb_cursos).
42. Liste o nome_sala e o numero_sala para salas com capacidade diferente de 40.
43. Liste o nome dos alunos que estão matriculados nas turmas que utilizam a sala de id_sala = 7. (Use tb_alunos, tb_aluno_turma, tb_turmas).
44. Liste o nome_curso e a carga_horaria para cursos com carga_horaria maior que 1000 horas.
45. Encontre a sigla_turma e o turno para as turmas cujo id_curso_fk é 8 (Enfermagem) e que estão alocadas na id_sala_fk 11.
46. Liste o nome dos docentes que são especializados em 'Administração'.
47. Liste o id_aluno, nome e data_nascimento para os alunos com id_aluno maior que 230.

## Desafios: (Agregação e Filtragem de Grupos)
1. Conte quantos alunos nasceram em cada ano diferente, listando o ano e o total de alunos, e ordene o resultado pelo ano mais antigo para o mais recente.
2. Liste o nome do curso e a quantidade total de turmas abertas para cada curso, mas inclua apenas os cursos que possuem mais de cinco turmas.
3. Para cada turno (MANHA, TARDE, NOITE), calcule a média da carga horária dos cursos que são oferecidos nesse turno.
4. Liste o nome do docente e quantos cursos diferentes ele está qualificado a ministrar, mas mostre apenas os docentes qualificados para três ou mais cursos.
5. Encontre a sigla da turma e o número total de alunos matriculados em cada turma, ordenando pela turma com mais alunos primeiro.
6. Quais salas (nome da sala) têm uma média de capacidade usada (considerando apenas a capacidade da sala) que é inferior a 38?
7. Liste o nome do curso e a carga horária máxima entre todos os cursos que possuem turmas abertas.
8. Quais são os cursos (sigla) que possuem exatamente 150 alunos matriculados no total?
9. Encontre o nome do aluno e quantas turmas diferentes ele está matriculado, listando apenas os alunos que estão matriculados em quatro turmas ou mais.
10. Liste a especialidade do docente e a quantidade de docentes que possuem essa especialidade, exibindo apenas as especialidades que têm apenas um docente associado.
11. Encontre a sala (nome e tipo) que é usada por turmas do turno 'MANHA' e possui a maior capacidade.
12. Liste a data de nascimento e o número de alunos que nasceram nessa data, focando apenas nas datas em que nasceram pelo menos 3 alunos.
13. Calcule o total de carga horária oferecida para cada sigla de curso.
14. Liste o ID da sala e o número total de turmas alocadas nela, mas ignore as salas que abrigam menos de 5 turmas.
15. Qual é o ID da turma que possui o menor número de alunos matriculados?
16. Liste o nome do curso e a quantidade de turmas do turno 'TARDE' associadas a ele.
17. Encontre o nome do docente e o nome do curso que ele é qualificado, mas apenas se o curso tiver uma carga_horaria de exatamente 800 horas.
18. Liste o nome do curso e o número de turmas que iniciaram em '2024-02-01'.
19. Quais são as turmas (sigla) que têm o nome do aluno matriculado começando com a letra 'A' (LIKE 'A%') e possuem mais de 3 alunos cujo nome se encaixa nesse critério?
20. Liste o nome do aluno e quantos cursos diferentes ele está estudando atualmente (baseado nas turmas em que está matriculado).
21. Para cada tipo de sala (TEORICA ou LABORATORIO), mostre a capacidade total combinada (SUM(capacidade)).
22. Liste o nome do curso e quantos alunos no total estão matriculados em turmas pertencentes a esse curso, focando apenas nos cursos que têm mais de 80 alunos matriculados.
23. Encontre o ID da turma e a data de início para todas as turmas que possuem exatamente 15 matrículas.
24. Liste o nome da sala e a quantidade de turmas alocadas nela, mas apenas para salas do tipo 'LABORATORIO'.
25. Quais são os docentes (nome) que estão qualificados para cursos cuja carga horária total somada seja superior a 2500 horas?
26. Liste a sigla da turma e a carga horária do curso correspondente, para todas as turmas do turno 'TARDE'.
27. Encontre o nome do aluno e a média da carga horária dos cursos em que ele está matriculado.
28. Liste o nome do curso e o número de alunos que nasceram no mês de dezembro e estão matriculados em alguma turma desse curso.
29. Qual é o nome do curso que tem turmas alocadas na sala 'Sala Convencional' (nome_sala = 'Sala Convencional') e a carga horária média dessas turmas é igual a 1000 horas?

