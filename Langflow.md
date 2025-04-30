# Tutorial de Instalação: Langflow + Ollama

> Este guia está dividido em duas partes:
> - **Parte 1**: Instalação do Langflow, um framework visual para fluxos de IA.
> - **Parte 2**: Instalação do Ollama, uma ferramenta para executar modelos de linguagem localmente (como o Gemma 3).

---

# Parte 1: Instalando o Langflow

O Langflow é uma ferramenta que permite criar aplicações com IA generativa de forma visual, por meio de fluxogramas. Você pode arrastar componentes como modelos, APIs, entradas de texto e conectar tudo isso sem precisar codificar cada parte.

## Passo 1: Atualizar o sistema e instalar os pacotes necessários

```bash
sudo apt update && sudo apt upgrade -y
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
