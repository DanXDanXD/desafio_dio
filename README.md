# 📚 Miniguia de Estudos: Fundamentos de IA Generativa e LLMs com NotebookLM

Este repositório contém o projeto prático do Bootcamp da **DIO (Digital Innovation One)**. O objetivo deste projeto é explorar o uso da Inteligência Artificial (especificamente o Google NotebookLM) como uma ferramenta de aprendizagem ativa, aliando pensamento crítico, curadoria de fontes e organização do conhecimento.

---

## 🎯 1. Contexto e Objetivos

**Tema Escolhido:** Fundamentos da Inteligência Artificial Generativa e Large Language Models (LLMs).

**Por que este tema?**
Escolhi este tema porque a IA Generativa deixou de ser apenas ficção científica para se tornar a principal ferramenta de produtividade no mercado de tecnologia. Entender como ferramentas como o ChatGPT, Gemini e o próprio NotebookLM funcionam "por baixo dos panos" é essencial para qualquer profissional de TI hoje.

**Objetivos de Estudo:**
* Compreender a diferença entre IA Tradicional (Preditiva) e IA Generativa.
* Entender de forma simplificada a arquitetura "Transformer" e o conceito de *Tokens*.
* Criar um glossário de consulta rápida para o dia a dia e para entrevistas técnicas.

---

## 🔗 2. Curadoria de Fontes

Para garantir que o NotebookLM gerasse respostas com base em informações precisas e não apenas em seu treinamento genérico, fiz o upload das seguintes fontes (artigos e documentações abertas) no meu caderno:

1.  **Google Cloud - O que é IA generativa?** - Visão geral sobre o conceito, funcionamento e aplicações.
    * *Link:* https://cloud.google.com/use-cases/generative-ai
2.  **AWS - O que são Grandes Modelos de Linguagem (LLMs)?** - Documentação técnica básica sobre como os modelos de linguagem processam texto.
    * *Link:* https://aws.amazon.com/pt/what-is/large-language-model/
3.  **Guia de Engenharia de Prompt (OpenAI)** - Dicas de como formular perguntas melhores para extrair o máximo das IAs.
    * *Link:* https://platform.openai.com/docs/guides/prompt-engineering

---

## 🛠️ 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Aprender a "falar" com a IA exige prática. Abaixo, documento as minhas tentativas e erros ao usar o NotebookLM, mostrando como refinei meus prompts para obter o melhor material de estudo.

| Tentativa | Prompt Utilizado | Resultado / Dificuldade Encontrada ("Cicatriz") | Ajuste / Solução (Refinamento) |
| :--- | :--- | :--- | :--- |
| **01** | *"O que é IA?"* | A resposta foi genérica demais, trazendo a história da IA desde 1950, o que não era o foco do meu estudo. | **Adicionei restrição de contexto:** *"Com base APENAS nas fontes fornecidas, diferencie IA Preditiva de IA Generativa em no máximo 2 parágrafos."* |
| **02** | *"Me explique como funciona a arquitetura Transformer."* | O NotebookLM retornou um texto extremamente denso e matemático, difícil de entender para quem está começando. | **Mudei o tom e pedi uma analogia:** *"Aja como um professor didático. Explique a arquitetura Transformer usando uma analogia do dia a dia (como uma cozinha ou uma biblioteca)."* |
| **03** | *"Me dê os termos mais importantes dos textos."* | A IA gerou uma lista de 20 palavras sem muita ordem lógica ou separação de complexidade. | **Formatei a saída:** *"Liste os 5 conceitos técnicos mais importantes sobre LLMs citados nas fontes. Formate a resposta como um glossário: Termo em negrito seguido de uma definição de 2 linhas."* |

---

## 📖 4. Miniguia de Estudo (Entrega Final)

Com base nas fontes e após refinar minhas interações com a IA, consolidei o seguinte material de revisão:

### 📝 Resumos Estruturados

* **A Diferença Crucial: Preditiva vs. Generativa**
  * **IA Preditiva:** Analisa dados do passado para prever o futuro ou classificar informações (Ex: Filtro de spam, recomendação de filmes na Netflix). Ela *entende* padrões, mas não cria nada novo.
  * **IA Generativa:** Usa redes neurais avançadas para criar conteúdo *inédito* (texto, imagem, áudio, código) com base nos padrões que aprendeu (Ex: ChatGPT criando um poema ou escrevendo uma função em Python).

* **Como os LLMs Funcionam (Arquitetura Transformer)**
  * A arquitetura Transformer revolucionou a IA em 2017 porque introduziu o mecanismo de **"Atenção"**. Em vez de ler uma frase palavra por palavra de forma linear, o Transformer consegue olhar para todas as palavras de uma frase ao mesmo tempo e entender quais palavras são mais importantes para dar sentido ao contexto. É como ler um livro entendendo imediatamente a relação do vilão do capítulo 10 com a pista deixada no capítulo 1.

### 📚 Glossário de Conceitos Essenciais

* **LLM (Large Language Model):** Um modelo de IA treinado em vastas quantidades de texto, capaz de entender e gerar linguagem humana de forma coerente.
* **Token:** A menor unidade de dados que uma IA processa. Uma palavra pode ser um token inteiro (como "gato"), ou dividida em vários tokens (como "in-cons-ti-tu-cio-nal").
* **Alucinação (Hallucination):** Quando a IA afirma algo incorreto ou inventa informações com total confiança, porque ela previu a próxima palavra de forma matematicamente provável, mas factualmente errada.
* **Engenharia de Prompt:** A habilidade de formular instruções claras, com contexto e formato específicos, para guiar a IA a produzir a resposta exata que você precisa.
* **Fine-Tuning (Ajuste Fino):** O processo de pegar um LLM pré-treinado e dar a ele um treinamento extra com dados específicos de uma empresa para torná-lo especialista naquele assunto.

### 🔄 Prompts Reutilizáveis para Revisão Diária

Deixei estes prompts salvos. Sempre que eu quiser revisar este conteúdo, basta abrir meu caderno no NotebookLM e colar:

1. > *"Aja como um recrutador de TI sênior. Faça uma pergunta técnica difícil sobre LLMs baseada nestes documentos. Espere eu responder, avalie minha resposta e sugira melhorias."*
2. > *"Gere 3 exemplos práticos de como um desenvolvedor Júnior poderia usar a Engenharia de Prompt no dia a dia para acelerar a escrita de código."*
3. > *"Crie um quiz de Verdadeiro ou Falso com 5 perguntas sobre a diferença entre IA Tradicional e Generativa, fornecendo o gabarito comentado no final."*

---
*Projeto desenvolvido como parte dos desafios de projeto da DIO.*
