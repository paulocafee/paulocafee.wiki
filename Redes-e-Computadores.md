# Redes de Computadores

## Introdução

Este conteúdo reúne uma série de exercícios e conceitos básicos sobre redes, endereçamento IP e comunicação entre dispositivos. A ideia é praticar a teoria com exemplos simples e objetivos.

## 1. Conceitos fundamentais

Uma rede de computadores é um conjunto de dispositivos conectados entre si, como computadores, celulares, roteadores e impressoras. Esses dispositivos trocam dados e compartilham recursos, como internet, arquivos e serviços.

### Exemplos de redes

- **LAN**: rede local, como uma casa, escola ou empresa;
- **WAN**: rede de longa distância, como a internet;
- **Wi-Fi**: rede sem fio;
- **Cabeada**: rede que usa cabos para conectar os dispositivos.

## 2. Endereçamento IP

Um endereço IP identifica um dispositivo em rede. Ele pode ser:

- **estático**: configurado manualmente;
- **dinâmico**: obtido automaticamente por DHCP.

Além disso, existem redes e broadcasts, que ajudam a organizar o espaço de endereços.

## 3. Atividade de redes de computadores

1. Informe qual é a rede e o endereço de broadcast das seguintes sub-redes:
> Responda apenas a primeira rede de cada bloco e informe a quantidade de IPs válidos.

- `192.168.0.0/26`
  - Rede: **192.168.0.0**
  - Broadcast: **192.168.0.63**
  - IPs válidos: **62**

- `192.168.0.0/23`
  - Rede: **192.168.0.0**
  - Broadcast: **192.168.1.255**
  - IPs válidos: **510**

- `192.168.0.0/20`
  - Rede: **192.168.0.0**
  - Broadcast: **192.168.15.255**
  - IPs válidos: **4094**

- `192.168.0.0/19`
  - Rede: **192.168.0.0**
  - Broadcast: **192.168.31.255**
  - IPs válidos: **8190**

2. O que é uma rede de computadores?
> É um conjunto de dispositivos conectados entre si que compartilham recursos, como arquivos, impressoras e acesso à internet.

3. Verdadeiro ou falso: "Para que uma rede exista, ela precisa estar conectada a uma rede Wi-Fi."
> **Falso** — A rede pode ser com ou sem fio.

4. Pensando em um conector com pinos numerados de 1 a 8, quais pinos são responsáveis pela transmissão de dados?
> Pinos **1 e 2** transmitem dados; **3 e 6** recebem.

5. Qual é o menor número possível representado em binário?
> **0**

6. Qual é o maior número possível representado em hexadecimal usando apenas dois dígitos?
> **FF** (equivale a 255 em decimal)

7. Qual é a diferença entre um cabo rollover e um cabo crossover?
> O **cabo rollover** é usado para conectar um computador à porta de console de um roteador ou switch. O **cabo crossover** é usado para conectar dispositivos do mesmo tipo, como dois computadores ou dois switches.

8. Qual é a função de um firewall em uma rede de computadores?
> Proteger a rede controlando o tráfego de entrada e saída, bloqueando acessos não autorizados.

9. Qual é o nome do serviço responsável por distribuir endereços IP automaticamente para os dispositivos em uma rede?
> **DHCP**

10. O que é uma WAN?
> **Wide Area Network** — rede de longa distância que conecta redes locais geograficamente separadas, como a internet.

11. O que é uma LAN?
> **Local Area Network** — rede local que conecta dispositivos próximos, como em uma casa, escola ou escritório.

12. Qual a função do coração?
> Sofrer.

13. O que significa o termo "IP"?
> **Internet Protocol** — protocolo de comunicação que identifica dispositivos em uma rede por meio de endereços únicos.

14. Para que serve o protocolo DNS em uma rede?
> Traduz nomes de domínios, como google.com, em endereços IP, facilitando a navegação.

15. Qual é a diferença entre um endereço IP estático e um dinâmico?
> **Estático**: configurado manualmente e fixo.  
> **Dinâmico**: atribuído automaticamente por um servidor DHCP e pode mudar.

16. Qual é a principal função de um switch em uma rede?
> Interligar dispositivos em uma rede local, encaminhando os dados apenas para o destino correto.

17. O que é um roteador e qual a sua função em uma rede doméstica?
> É o dispositivo que conecta a rede local à internet, roteando os dados entre os dispositivos internos e a rede externa.

## 4. Dica final

Redes de computadores fazem parte da base da tecnologia atual. Entender conceitos como IP, DNS, DHCP, switch e roteador ajuda muito na hora de estudar sistemas, internet, infraestrutura e segurança.

- [Home](Home)
- [Git](Git)
- [JavaScript](JavaScript)
- [PHP](PHP)
- [SQL](SQL)