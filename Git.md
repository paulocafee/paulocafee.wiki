> necessário somente o necessário o extraordinário é demais

## Instalando o GIT
1. Baixe e instale o [GIT](https://git-scm.com/)
2. Configure através do CMD o usuário e o e-mail
    ```git
    git config --global user.email "seu@email.com"
    ```
    ```git
    git config --global user.name "seu nome"
    ```

## Clonado pelo VsCode

1. Source Control
<img src="./img/vscode/vsCode.png" alt="Opção de clonagem através do vscode" width="400"/>

>abra uma nova janela do VsCode e selecione o ícone do git (marcado em vermelho), escolha a opção de `Clone Repository` (marcado em verde)

2. escolha a opção `Clone From GitHub`
<img src="./img/vscode/clone-vscode.png" alt="Clone from github" width="400"/>

2.1. Se você não estiver conectado com o git o VsCode vai pedir para você se conectar<br>
<img src="./img/vscode/solicitacao-vscode.png" alt="Solicitação VsCode" width="400"/>

2.2. Se conecte a sua conta e continue o processo<br>
<img src="./img/vscode/authorize-github.png" alt="Autorização de conexão com vscode" width="400"/>

3. Selecione o repositório que você quer clonar
<img src="./img/vscode/escolher-repositorio-vscode.png" alt="Lista de repositórios disponíveis para clonagem" width="400"/>

4. Escolha a pasta em seu computador para guardar os arquivos do repositório 
<img src="./img/vscode/escolher-pasta-vscode.png" alt="Pastas do computador" width="400"/>

5. Abra o repositório no seu editor
<img src="./img/vscode/abrir-pasta-vscode.png" alt="Opção Open in Visual Studio Code" width="400"/>

## Clonando pelo CMD
### Como clonar repositório   
1. Copie o link do repositório requerido
    ```git
    https://github.com/{seu-usuario}/{seu-repositorio}
    ```
2. Clone o repositório pelo CMD
    ```git
    git clone link-repositório
    ```
3. Após a clonagem abra o repositório no [VsCode](https://code.visualstudio.com/)

### Como subir alterações no repositório  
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