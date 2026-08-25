# GitHub Desktop

## Introdução

O GitHub Desktop é uma ferramenta que facilita o uso do Git sem precisar digitar todos os comandos no terminal. Ele é muito útil para quem está começando, porque mostra de forma visual o que está acontecendo no repositório.

## Para que serve o GitHub Desktop?

Com ele você consegue:

- clonar repositórios do GitHub;
- acompanhar arquivos alterados;
- criar commits;
- enviar alterações para o remoto;
- abrir o projeto diretamente no VS Code;
- manter o fluxo de trabalho mais simples.

## Instalando o GitHub Desktop
1. Acesse o site oficial: [GitHub Desktop](https://desktop.github.com/download/)
2. Baixe a versão correta para o seu sistema operacional.
3. Instale o programa e siga as instruções padrão.

## Configurando a conta

1. Após a instalação, o GitHub Desktop vai pedir para você fazer login.
2. Selecione a opção `Sign in to GitHub.com`.

![Conta GitHub](img/github_desktop/github.png)

3. Informe seu usuário e senha ou use a autenticação do GitHub.

![login](img/github_desktop/login_github.png)

> [!NOTE]
> O GitHub pode pedir autorização para liberar o acesso do aplicativo ao seu perfil.

4. Caso o popup não abra automaticamente, feche a janela e abra novamente o aplicativo.

![redirencionamento](./img/github_desktop/login_github03.png)

5. Após concluir o login, escolha o e-mail associado à sua conta e clique em `Finish`.

![Login feito com sucesso](img/github_desktop/login_github04.png)

## Clonando um repositório

1. Abra o GitHub Desktop.
2. Clique em `Clone a repository from the Internet` ou escolha o repositório disponível na sua conta.

![alt text](img/github_desktop/clone02.png)

> [!NOTE]
> O aplicativo lista os repositórios associados à sua conta. Escolha aquele que você deseja trabalhar.

3. Na tela de clonagem, escolha a pasta em que o projeto será salvo.

![alt text](img/github_desktop/clone03.png)

4. Depois de concluir, o projeto será baixado para o seu computador.

![alt text](img/github_desktop/clone05.png)

5. A partir daí, você pode abrir o projeto diretamente no VS Code.

## Enviando alterações

Quando você altera algum arquivo do projeto, o GitHub Desktop mostra uma lista dessas mudanças.

![alt text](img/github_desktop/envio01.png)

### Criando um commit
1. Escreva uma mensagem clara para o commit.
2. Clique em `Commit to main`.

![alt text](img/github_desktop/envio02.png)

> [!IMPORTANT]
> Use mensagens descritivas. Evite textos genéricos como `aula`, `alterações`, `update` ou `finalizado` sem contexto.

Exemplos bons:

```text
Adiciona estrutura inicial da página de login
Corrige menu responsivo da home
Atualiza instruções do tutorial de Git
```

### Enviando para o GitHub
Depois de criar o commit, o aplicativo indica se há alterações pendentes para envio.

1. Clique em `Push origin`.
2. O projeto será atualizado no repositório remoto.

![alt text](img/github_desktop/envio03.png)

## Fluxo recomendado
Um fluxo simples e eficiente é:

1. abrir o projeto;
2. alterar arquivos;
3. revisar as mudanças;
4. fazer commit com mensagem clara;
5. enviar para o GitHub.

## Vantagens do GitHub Desktop
- ajuda na visualização de alterações;
- reduz a necessidade de memorizar comandos;
- é prático para iniciantes;
- funciona bem em conjunto com o VS Code.

## Dica final
O GitHub Desktop é ótimo para aprender o conceito de versionamento de forma visual. Com o tempo, você pode começar a usar o terminal também, porque ele oferece mais controle e é essencial em projetos maiores.

- [Home](Home)
- [Git](Git)
- [Configurações do VS Code](Configurações-vscode)
- [Visual Studio Code](https://code.visualstudio.com/)
