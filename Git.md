# GIT
> necessário somente o necessário o extraordinário é demais

## Instalando o GIT

1. Baixe e instale o [GIT](https://git-scm.com/)
2. Configure através do CMD o usuário e o e-mail
    ```git
    git config --global user.email "seu@email.com"
    git config --global user.name "seu nome"
    ```

## Como clonar repositório   
1. Copie o link do repositório requerido
    ```git
    https://github.com/paulowh/paulowh.wiki.git
    ```
2. Clone o repositório pelo CMD
    ```git
    git clone link-repositório
    ```
3. Altere a branch para a UC que desejar
    ```git
    git checkout {nome-da-branch}
    ```
4. Após a clonagem abra o repositório no [VsCode](https://code.visualstudio.com/)

## Como subir alterações no repositório  
1. Abra o **terminal** na pasta do seu projeto atual, caso esteja utilizando o visual studio code utilize o atalho `Ctrl+J` ele vai abrir um **terminal** já na pasta do projeto

2. **Adicionar as alterações:**
    ```git 
        git add .
    ```
    > Este comando adiciona todas as alterações feitas no seu diretório de trabalho. Caso queira subir apenas um arquivo ou pasta troque o `.` pelo nome do arquivo ou pasta

3. **Fazer o commit das alterações:**
    ```git
        git commit -m "Descrição das alterações"
    ```
    > Este comando cria um commit com uma mensagem descritiva sobre as alterações feitas.

4. **Enviar as alterações para o repositório remoto:**
    ```git
        git push origin main
    ```
    > Este comando envia as alterações do seu repositório local para o repositório remoto..