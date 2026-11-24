# Git

## Introdução

O Git é uma ferramenta essencial para quem trabalha com programação. Ele permite registrar mudanças no código, voltar para versões anteriores, colaborar com outras pessoas e manter o histórico de um projeto organizado.

## Para que serve o Git?

Imagine que você está desenvolvendo um projeto e faz várias alterações ao longo do tempo. Com o Git, você consegue:

- salvar versões do projeto;
- acompanhar o que foi alterado;
- voltar para uma versão anterior se algo quebrar;
- trabalhar em equipe sem perder arquivos;
- publicar o projeto no GitHub.

A ideia central é simples: o Git guarda o histórico das alterações e facilita o trabalho em grupo.

## Instalando o Git
1. Acesse o site oficial do Git: [git-scm.com](https://git-scm.com/)
2. Baixe a versão correta para o seu sistema operacional.
3. Instale o programa seguindo as instruções padrão.
4. Depois da instalação, configure seu nome e e-mail no terminal:

```git
git config --global user.email "seu@email.com"
git config --global user.name "Seu Nome"
```

Essas informações ficam associadas aos seus commits, então o Git sabe quem fez cada alteração.

## Clonando um repositório pelo VS Code
O Visual Studio Code permite clonar projetos diretamente da plataforma GitHub.

1. Abra o VS Code.
2. Clique no ícone do Git na barra lateral.
3. Selecione a opção `Clone Repository`.

<img src="./img/vscode/vsCode.png" alt="Opção de clonagem através do vscode" width="400"/>

4. Escolha a opção `Clone from GitHub`.

<img src="./img/vscode/clone-vscode.png" alt="Clone from GitHub" width="400"/>

5. Se a conta não estiver conectada, o VS Code pedirá autorização para acessar o GitHub.

<img src="./img/vscode/solicitacao-vscode.png" alt="Solicitação de autorização do VS Code" width="400"/>

6. Faça o login e confirme o acesso.

<img src="./img/vscode/authorize-github.png" alt="Autorização de conexão com Github" width="400"/>

7. Selecione o repositório desejado.

<img src="./img/vscode/escolher-repositorio-vscode.png" alt="Lista de repositórios disponíveis para clonagem" width="400"/>

8. Escolha a pasta onde o projeto será salvo.

<img src="./img/vscode/escolher-pasta-vscode.png" alt="Escolha da pasta do projeto" width="400"/>

9. Abra o repositório no editor.

<img src="./img/vscode/abrir-pasta-vscode.png" alt="Abrir projeto no VS Code" width="400"/>

## Clonando um repositório pelo terminal
Se você preferir usar o terminal, siga estes passos:

1. Copie o link do repositório no GitHub.

```git
https://github.com/{seu-usuario}/{seu-repositorio}
```

2. No terminal, execute:

```git
git clone https://github.com/{seu-usuario}/{seu-repositorio}
```

3. Depois da clonagem, abra a pasta do projeto no VS Code.

## Fluxo básico de trabalho com Git
O fluxo mais comum é este:

1. Verificar as alterações;
2. Adicionar os arquivos alterados;
3. Criar um commit;
4. Enviar para o GitHub.

### 1. Verificar o estado do repositório

```git
git status
```

Esse comando mostra quais arquivos foram alterados, adicionados ou removidos.

### 2. Adicionar as alterações

```git
git add .
```

Esse comando prepara todos os arquivos alterados para entrar em um commit. Se você quiser enviar apenas um arquivo, pode usar o nome dele em vez de `.`.

### 3. Criar um commit

```git
git commit -m "Descrição das alterações"
```

O commit registra uma versão do projeto com uma mensagem clara. A mensagem deve ser objetiva e descrever o que foi feito.

Exemplos:

```git
git commit -m "Adiciona página inicial do projeto"
git commit -m "Corrige erros de layout na página de login"
```

### 4. Enviar para o GitHub

```git
git push origin main
```

Esse comando envia os commits locais para o repositório remoto no GitHub.

> Em alguns repositórios, a branch principal pode se chamar `master` em vez de `main`. Sempre verifique qual nome está sendo usado.

## Dicas importantes

- Faça commits pequenos e bem descritos;
- Evite mensagens genéricas como `update` ou `alterações`;
- Antes de enviar, verifique se o código está funcionando;
- Use nomes claros em commits e branches;
- Sempre mantenha o repositório organizado.

## Relacionados
- [Home](Home)
- [GitHub Desktop](GitHub-Desktop)
- [Configurações do VS Code](Configurações-vscode)

## Leitura complementar
O Git é muito mais do que isso. Com o tempo, você vai aprender sobre branches, merge, pull requests e trabalho em equipe. Mas, para começar, esse fluxo básico já é suficiente para o dia a dia de desenvolvimento.

> O importante não é memorizar todos os comandos de uma vez, e sim entender o processo: alterar, registrar, revisar e enviar.