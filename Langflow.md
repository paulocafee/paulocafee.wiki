# Langflow + Ollama

## Introdução

Este tutorial mostra como instalar e rodar uma ferramenta visual para criar fluxos com IA, além de um ambiente para executar modelos locais em sua máquina. A ideia é explorar inteligência artificial de forma prática, sem depender totalmente de serviços externos.

## 1. Conceitos básicos

### O que é um bot?
Um bot é um sistema automatizado que executa tarefas específicas a partir de comandos ou interações.

### O que é um bot agente?
Um bot agente é mais avançado: ele não apenas responde, mas também pode tomar decisões, seguir instruções e adaptar o comportamento conforme a conversa ou a situação.

### O que é IA?
A inteligência artificial é a área da computação que cria sistemas capazes de realizar tarefas que normalmente exigiriam raciocínio humano, como reconhecimento de padrões, geração de textos e tomada de decisões.

### O que é LLM?
LLM significa Large Language Model, ou seja, um modelo de linguagem grande. Ele é treinado com grandes quantidades de texto e consegue entender e gerar linguagem natural.

## 2. O que será instalado?

- **Langflow**: ferramenta visual para criar fluxos com IA.
- **Ollama**: ambiente para executar modelos de linguagem localmente.

Essas ferramentas ajudam a testar ideias de IA de forma prática, mais próxima do que é usado em projetos reais.

---

# Parte 1: Instalando o Langflow

O Langflow permite criar aplicações com IA usando fluxos visuais. Em vez de montar tudo manualmente no código, você conecta blocos e configura as entradas, modelos e saídas de forma visual.

## Passo 1: atualizar o sistema

```bash
sudo apt update && sudo apt upgrade -y
```

Esse passo garante que o sistema esteja atualizado antes da instalação.

## Passo 2: instalar dependências

```bash
sudo apt install python3 python3-pip python3-venv git build-essential -y
```

Esses pacotes são importantes para:

- `python3`: linguagem Python;
- `pip`: gestor de pacotes do Python;
- `venv`: ambiente virtual;
- `git`: versionamento;
- `build-essential`: bibliotecas de compilação.

## Passo 3: criar ambiente virtual

```bash
python3 -m venv langflow-env
source langflow-env/bin/activate
```

Esse ambiente separa as dependências do projeto e evita conflitos com outros pacotes instalados na máquina.

## Passo 4: atualizar ferramentas de build

```bash
python -m pip install --upgrade pip setuptools
```

Esse comando atualiza o `pip` e o `setuptools`, reduzindo problemas de compatibilidade.

## Passo 5: instalar o Langflow

```bash
pip install langflow --use-deprecated=legacy-resolver --no-cache-dir --no-build-isolation
```

Esse comando instala o próprio Langflow. As opções adicionais ajudam a evitar erros em ambientes Linux mais antigos.

## Passo 6: iniciar o Langflow

```bash
langflow run
```

Depois, acesse a interface em:

```text
http://localhost:7860
```

---

# Parte 2: Instalando o Ollama

O Ollama permite baixar e executar modelos de linguagem diretamente no computador. Isso é muito útil para testar IA localmente sem depender de serviços externos.

## Passo 1: instalar o Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Esse comando baixa o script oficial de instalação do Ollama.

## Passo 2: executar um modelo local

```bash
ollama run gemma3
```

Esse comando baixa e executa o modelo `gemma3` localmente. O endereço padrão do Ollama costuma ser:

```text
http://127.0.0.1:11434
```

## 3. Importante

A IA local pode ser mais lenta dependendo do hardware do computador, mas oferece mais controle, privacidade e liberdade de uso em comparação com serviços em nuvem.

## 4. Relacionados

- [Git](Git)
- [JavaScript](JavaScript)
- [PHP](PHP)
- [SQL](SQL)

> O objetivo aqui não é apenas instalar as ferramentas, mas entender que a IA pode ser explorada de forma prática, visual e acessível, mesmo em computadores pessoais.

## Relacionados

- [Home](Home)
- [Git](Git)
- [JavaScript](JavaScript)
- [PHP](PHP)
- [SQL](SQL)
