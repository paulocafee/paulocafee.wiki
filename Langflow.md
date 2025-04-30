# Tutorial de Instalação: Langflow + Ollama

Antes de começarmos, é importante entender alguns conceitos essenciais que ajudarão a compreender as ferramentas que vamos instalar e utilizar neste tutorial.

### O que é um Bot, um Bot Agente e uma IA?

- **Bot**: Um bot é uma aplicação automatizada que pode realizar tarefas específicas com base em comandos ou interações. Ele pode ser simples, como um bot de chat que responde perguntas comuns, ou mais complexo, como um assistente virtual que interage em tempo real com usuários.
  
- **Bot Agente**: Um bot agente é uma versão mais avançada de um bot tradicional. Ele não apenas executa comandos automatizados, mas pode também tomar decisões, aprender com interações passadas e se adaptar a novas informações. Em outras palavras, ele tem mais autonomia e capacidade de interação do que um bot comum.
  
- **Inteligência Artificial (IA)**: A IA refere-se a sistemas computacionais projetados para realizar tarefas que, tradicionalmente, exigem inteligência humana, como reconhecimento de fala, tomada de decisões e aprendizado de padrões. A IA pode ser baseada em algoritmos simples ou complexos, dependendo da tarefa que precisa ser executada.

### Como Funciona uma IA?

Uma IA funciona através de algoritmos e modelos matemáticos que permitem à máquina "aprender" com dados. Esse aprendizado pode ocorrer de diversas formas:

- **Aprendizado supervisionado**: A máquina aprende com dados rotulados, ou seja, ela é treinada com exemplos que já possuem a resposta correta.
- **Aprendizado não supervisionado**: A máquina aprende sem respostas pré-definidas, identificando padrões e estruturas nos dados.
- **Aprendizado por reforço**: A máquina aprende com base em recompensas e punições, ajustando seu comportamento conforme o sucesso ou falha nas tarefas.

Essa capacidade de aprender e melhorar com o tempo é o que torna as IAs poderosas, permitindo que elas sejam aplicadas em uma vasta gama de áreas, desde chatbots simples até sistemas de reconhecimento de voz e visão computacional.

### O que é um LLM?

Um **LLM** (Large Language Model) é um tipo de modelo de IA projetado para processar e gerar linguagem natural de forma eficiente. Ele é treinado com grandes volumes de texto para entender padrões linguísticos, relações semânticas e gerar respostas contextualmente apropriadas. Exemplos de LLMs incluem modelos como GPT-3, GPT-4 e BERT.

Esses modelos são capazes de realizar diversas tarefas, como:

- Responder a perguntas.
- Gerar textos coerentes.
- Traduzir línguas.
- Realizar resumos automáticos.
  
A chave para o sucesso dos LLMs está na sua capacidade de entender e gerar texto que pareça humano, tornando-os ideais para aplicações em chatbots, assistentes virtuais e outros sistemas de interação natural.

---

# Parte 1: Instalando o Langflow

O Langflow é uma ferramenta que permite criar aplicações com IA generativa de forma visual, por meio de fluxogramas. Você pode arrastar componentes como modelos, APIs, entradas de texto e conectar tudo isso sem precisar codificar cada parte.

## Passo 1: Atualizar o sistema e instalar os pacotes necessários

```bash
sudo apt update && sudo apt upgrade -y
```
```bash
sudo apt install python3 python3-pip python3-venv git build-essential -y
```
**Explicação:**
- Atualiza o sistema.
- Instala:
  - `python3`, `pip`, `venv`: para ambientes Python.
  - `git`: para versionamento/clonagem.
  - `build-essential`: para compilar dependências Python.

---

## Passo 2: Criar e ativar um ambiente virtual

```bash
python3 -m venv langflow-env
source langflow-env/bin/activate
```

**Explicação:**
- Cria um ambiente isolado (`langflow-env`) para evitar conflitos de pacotes.
- Ativa o ambiente para que as instalações seguintes fiquem isoladas nele.

---

## Passo 3: Atualizar ferramentas de build

```bash
python -m pip install --upgrade pip setuptools
```

**Explicação:**
- Garante que `pip` e `setuptools` estão atualizados, reduzindo erros na instalação de pacotes.

---

## Passo 4: Instalar o Langflow

```bash
pip install langflow --use-deprecated=legacy-resolver --no-cache-dir --no-build-isolation
```

**Explicação:**
- Instala o framework `langflow`.
- As opções adicionais ajudam a resolver conflitos de dependência em ambientes Linux.

---

## Passo 5: Rodar o Langflow

```bash
langflow run
```

**Explicação:**
- Inicia a interface web do Langflow.
- Acesse no navegador: `http://localhost:7860`

---

# Parte 2: Instalando o Ollama

O Ollama é uma plataforma que permite executar modelos de linguagem localmente no seu computador. Ele oferece uma maneira simples de baixar e rodar modelos como o Gemma 3, LLaMA, Mistral, entre outros, sem depender da nuvem.

## Passo 1: Instalar o Ollama via script oficial

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**Explicação:**
- Baixa e executa o script de instalação da ferramenta diretamente do site oficial.

---

## Passo 2: Rodar um modelo de linguagem (ex: Gemma 3)

```bash
ollama run gemma3
```

**Explicação:**
- Faz o download (se necessário) e executa o modelo `gemma3`, permitindo interações com IA localmente, sem precisar de conexão com a nuvem.
- o endereço padrão de execução do ollama é `http://127.0.0.1:11434`
