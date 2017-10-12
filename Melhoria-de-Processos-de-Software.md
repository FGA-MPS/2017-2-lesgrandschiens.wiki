# Orc'estra - Melhoria de Processos de Software

## Entrega 1 - Da Iniciação até Ação

### Sumário

* 1 [Introdução](#1-introdu%C3%A7%C3%A3o)
	* 1.1 [Seleção de Processos](#11-sele%C3%A7%C3%A3o-de-processos)
	* 1.2 [Seleção do Modelo de Melhoria](#12-sele%C3%A7%C3%A3o-do-modelo-de-melhoria)
	* 1.3 [Seleção do Modelo de Maturidade](#13-sele%C3%A7%C3%A3o-do-modelo-de-maturidade)
* 2 [Planejamento](#2-planejamento)
	* 2.1 [Equipe de Melhoria de Processos](#21-equipe-de-melhoria-de-processos)
	* 2.2 [_Stakeholders_ da Orc'estra](#22-stakeholders-da-orcestra)
	* 2.3 [_Roadmap_](#23-roadmap)
* 3 [Processo: Gerência de Configuração](#3-processo-ger%C3%AAncia-de-configura%C3%A7%C3%A3o)
	* 3.1 [Fase de Iniciação](#31-fase-de-inicia%C3%A7%C3%A3o)
		* 3.1.1 [Definição do Contexto](#311-defini%C3%A7%C3%A3o-do-contexto)
	* 3.2 [Fase de Diagnóstico](#32-fase-de-diagn%C3%B3stico)
		* 3.2.1 [Definição do Estado Atual](#321-defini%C3%A7%C3%A3o-do-estado-atual)
		* 3.2.2 [Definição do Estado Desejado](#322-defini%C3%A7%C3%A3o-do-estado-desejado)
	* 3.3 [Fase de Estabelecimento](#33-fase-de-estabelecimento)
		* 3.3.1 [Definição de Prioridades](#331-defini%C3%A7%C3%A3o-de-prioridades)
		* 3.3.2 [Desenvolvimento da Abordagem](#332-desenvolvimento-da-abordagem)
		* 3.3.3 [Planejamento de Ações](#333-planejamento-de-a%C3%A7%C3%B5es)
	* 3.4 [Fase de Ação](#34-fase-de-a%C3%A7%C3%A3o)
		* 3.4.1 [Criação da Solução](#341-cria%C3%A7%C3%A3o-da-solu%C3%A7%C3%A3o)
* 4 [Processo: Gerência de Projeto](#4-processo-ger%C3%AAncia-de-projeto)
	* 4.1 [Fase de Iniciação](#41-fase-de-inicia%C3%A7%C3%A3o)
		* 4.1.1 [Definição do Contexto](#411-defini%C3%A7%C3%A3o-do-contexto)
	* 4.2 [Fase de Diagnóstico](#42-fase-de-diagn%C3%B3stico)
		* 4.2.1 [Definição do Estado Atual](#421-defini%C3%A7%C3%A3o-do-estado-atual)
		* 4.2.2 [Definição do Estado Desejado](#422-defini%C3%A7%C3%A3o-do-estado-desejado)
	* 4.3 [Fase de Estabelecimento](#43-fase-de-estabelecimento)
		* 4.3.1 [Definição de Prioridades](#431-defini%C3%A7%C3%A3o-de-prioridades)
		* 4.3.2 [Desenvolvimento da Abordagem](#432-desenvolvimento-da-abordagem)
		* 4.3.3 [Planejamento de Ações](#433-planejamento-de-a%C3%A7%C3%B5es)
	* 4.4 [Fase de Ação](#44-fase-de-a%C3%A7%C3%A3o)
		* 4.4.1 [Criação da Solução](#441-cria%C3%A7%C3%A3o-da-solu%C3%A7%C3%A3o)
* 5 Processo: Gerência de Requisitos
	* 5.1 [Fase de Iniciação](#51-fase-de-inicia%C3%A7%C3%A3o)
		* 5.1.1 [Definição do Contexto](#511-defini%C3%A7%C3%A3o-do-contexto)
	* 5.2 [Fase de Diagnóstico](#52-fase-de-diagn%C3%B3stico)
		* 5.2.1 [Definição do Estado Atual](#521-defini%C3%A7%C3%A3o-do-estado-atual)
		* 5.2.2 [Definição do Estado Desejado](#522-defini%C3%A7%C3%A3o-do-estado-desejado)
	* 5.3 [Fase de Estabelecimento](#53-fase-de-estabelecimento)
		* 5.3.1 [Definição de Prioridades](#531-defini%C3%A7%C3%A3o-de-prioridades)
		* 5.3.2 [Desenvolvimento da Abordagem](#532-desenvolvimento-da-abordagem)
		* 5.3.3 [Planejamento de Ações](#533-planejamento-de-a%C3%A7%C3%B5es)
	* 5.4 [Fase de Ação](#54-fase-de-a%C3%A7%C3%A3o)
		* 5.4.1 [Criação da Solução](#541-cria%C3%A7%C3%A3o-da-solu%C3%A7%C3%A3o)

## 1 Introdução

Este documento representa os resultados da primeira entrega da equipe _**Les Grands Chiens**_ para a disciplina de **Melhoria de Processo de _Software_** (MPS - 203891) do curso de Engenharia de _Software_ (ESW) da Universidade de Brasília (UnB), no contexto desenvolvimento pela docente Cristiane Soares Ramos durante o segundo semestre de 2017.

Os resultados esperados são sumarizados como o planejamento de um programa de melhoria para a empresa júnior [Orc'estra](https://www.orcestra.com.br/) tendo como base um modelo de melhoria. Os resultados obtidos perpassam todo o planejamento de melhoria, até os primeiros passos de execução dos processos de **Gerência de Configuração**, **Gerência de Projeto** e **Gerência de Requisitos**.

Orc'estra é uma empresa júnior sediada na Faculdade UnB Gama, criada em abril de 2016 como uma reinvenção da antiga empresa júnior InSoft ([Orc'estra Gamificação, 2017](https://www.orcestra.com.br/a-orc-estra)). Os principais [serviços]() da Orc'estra incluem ([Orc'estra Gamificação, 2017 [2]](https://www.orcestra.com.br/servicos)):
* **Consultoria**: Apoia a elaboração de uma gamificação previamente planejada pelo cliente;
* **Treinamento**: Fornece treinamento de planejamento de gamificação em termos teóricos e práticos;
* **Planejamento de Gamificação**: Desenvolve o planejamento de gamificação para o contexto do cliente;
* **Desenvolvimento da Gamificação**: Implementa a gamificação previamente planejada no contexto do cliente.

### 1.1 Seleção de Processos

> Definir potenciais processos
> Definir filtros
> Definir seleção

### 1.2 Seleção do Modelo de Melhoria

> Definir potenciais modelos
> Definir filtros
> Definir seleção

### 1.3 Seleção do Modelo de Maturidade

> Definir potenciais modelos
> Definir filtros
> Definir seleção

## 2 Planejamento

> Definir referências para o planejamento
> Definir planejamento

### 2.1 Equipe de Melhoria de Processos

|Nome|Processo|Github|
|----|--------|------|
|Anna Martins|Gerência de Projeto|[@annalari](https://github.com/annalari)|
|Jonathan Moraes|Gerência de Requisitos|[@arkye](https://github.com/arkye)|
|Laércio Júnior|Gerência de Projeto|[@laercios](https://github.com/laercios)|
|Luan Guimarães|Gerência de Configuração|[@luanguimaraesla](https://github.com/luanguimaraesla)|
|Ramon Sales|Gerência de Configuração|[@ramonsales](https://github.com/ramonsales)|
|Vinícius Carvalho|Gerência de Projeto|[@vinisilvacar](https://github.com/vinisilvacar)|
|Vinicius Pinheiro|Gerência de Projeto|[@VinyPinheiro](https://github.com/VinyPinheiro)|

### 2.2 _Stakeholders_ da Orc'estra

|Nome|Cargo|Processo|
|----|-----|--------|
|Cauê|Diretor|Gerência de Projeto|
|Paulo Calado|Presidente|Gerência de Projeto, Gerência de Requisitos|
|Marcelo Augusto|Gerente de Projeto|Gerência de Configuração, Gerência de Projeto|

### 2.3 _Roadmap_

|Mês|Dia|_Milestone_|
|---|---|-----------|
|Setembro|21|Fim da Fase de Iniciação|
|Setembro|28|Fim da Fase de Diagnóstico|
|Outubro|05|Fim da Fase de Estabelecimento|
|Outubro|13|Entrega do Trabalho 1|
|Novembro|09|Fim da Fase de Ação|
|Novembro|16|Fim da Fase de Aprendizado|
|Novembro|23|Entrega do Trabalho 2|

## 3 Processo: Gerência de Configuração

> Descrever Processo
> Referenciar CMMI

### 3.1 Fase de Iniciação

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 3.1.1 Definição do Contexto

> Descrever contexto da Orc'estra

### 3.2 Fase de Diagnóstico

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 3.2.1 Definição do Estado Atual

> Processo AS-IS
> Descrição do Processo

#### 3.2.2 Definição do Estado Desejado

> Questionários e referências da Orc'estra sobre os desejos

### 3.3 Fase de Estabelecimento

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 3.3.1 Definição de Prioridades

> Necessidades
> Problemas
> FILIPINI
> Problema Central

#### 3.3.2 Desenvolvimento da Abordagem

> GQM / GQA
> Outros

#### 3.3.3 Planejamento de Ações

> Definição da Solução
> Planejamento da Solução

### 3.4 Fase de Ação

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 3.4.1 Criação da Solução

> Processo TO-BE
> Descrição do Processo

## 4 Processo: Gerência de Projeto

> Descrever Processo
> Referenciar CMMI

### 4.1 Fase de Iniciação

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 4.1.1 Definição do Contexto

> Descrever contexto da Orc'estra

### 4.2 Fase de Diagnóstico

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 4.2.1 Definição do Estado Atual

> Processo AS-IS
> Descrição do Processo

#### 4.2.2 Definição do Estado Desejado

> Questionários e referências da Orc'estra sobre os desejos

### 4.3 Fase de Estabelecimento

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 4.3.1 Definição de Prioridades

> Necessidades
> Problemas
> FILIPINI
> Problema Central

#### 4.3.2 Desenvolvimento da Abordagem

> GQM / GQA
> Outros

#### 4.3.3 Planejamento de Ações

> Definição da Solução
> Planejamento da Solução

### 4.4 Fase de Ação

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 4.4.1 Criação da Solução

> Processo TO-BE
> Descrição do Processo

## 5 Processo: Gerência de Requisitos

> Descrever Processo
> Referenciar CMMI

### 5.1 Fase de Iniciação

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 5.1.1 Definição do Contexto

> Descrever contexto da Orc'estra

### 5.2 Fase de Diagnóstico

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 5.2.1 Definição do Estado Atual

> Processo AS-IS
> Descrição do Processo

#### 5.2.2 Definição do Estado Desejado

> Questionários e referências da Orc'estra sobre os desejos

### 5.3 Fase de Estabelecimento

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 5.3.1 Definição de Prioridades

> Necessidades
> Problemas
> FILIPINI
> Problema Central

#### 5.3.2 Desenvolvimento da Abordagem

> GQM / GQA
> Outros

#### 5.3.3 Planejamento de Ações

> Definição da Solução
> Planejamento da Solução

### 5.4 Fase de Ação

> Descrever fase IDEAL
> Descrever período de realização e responsáveis

#### 5.4.1 Criação da Solução

> Processo TO-BE
> Descrição do Processo
