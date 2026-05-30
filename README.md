# 📘 Miniguia de Estudos: Inteligência Artificial Generativa e LLMs

Plataforma de Desenvolvimento e Organização: **Google NotebookLM** Desafio de Projeto Prático desenvolvido para a **Digital Innovation One (DIO)**.

---

## 🎯 Contexto e Objetivos

O avanço exponencial dos Grandes Modelos de Linguagem (LLMs) e da IA Generativa transformou o mercado de tecnologia. No entanto, a quantidade massiva de informações disponíveis pode pulverizar o foco do estudante. 

**Objetivo do Projeto:** Construir um Caderno Temático centralizado no Google NotebookLM para atuar como uma base de conhecimento ativa, permitindo resumir, cruzar referências e consolidar conceitos fundamentais de IA de forma estruturada, crítica e livre de alucinações.

---

## 📚 Curadoria de Fontes

Para alimentar o NotebookLM com dados de alta qualidade e autoridade técnica, selecionei as seguintes fontes abertas:

1. **[Artigo] Attention Is All You Need (Vaswani et al., 2017):** O paper científico original que introduziu a arquitetura Transformer, base de todos os modelos GPT e LLMs modernos.
2. **[E-book/Guia] Generative AI for Beginners (Microsoft):** Documentação oficial abordando os conceitos de engenharia de prompts, arquitetura de aplicações e uso ético de IA.
3. **[Relatório Técnico] State of AI Report (2025/2026):** Análise de mercado e avanços técnicos globais na infraestrutura e segurança de modelos generativos.

---

## 🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Documentação do processo de refinamento das perguntas no NotebookLM para extrair os melhores insights das fontes carregadas.

### Teste de Prompt 1: O Genérico vs. O Estruturado
* **Prompt Inicial (Ruim):** *"Me explica o que é um Transformer."*
    * **Resultado:** A IA trouxe uma resposta genérica, misturando conceitos do filme com computação, sem focar na matemática do paper.
* **Prompt Refinado (Sucesso):** *"Com base estritamente no paper 'Attention Is All You Need', explique o mecanismo de Self-Attention e como ele difere das arquiteturas RNN antigas. Estruture em tópicos."*
    * **Resultado:** O NotebookLM isolou os parágrafos exatos do PDF, explicando o processamento paralelo e gerando citações diretas da fonte.

### 🧠 Cicatrizes e Aprendizados (Troubleshooting)
* **O Desafio:** Ao perguntar sobre "tendências futuras", a IA começou a misturar dados do seu próprio conhecimento geral (treinamento base) com os documentos do caderno.
* **A Solução:** Adicionei a restrição de contexto: *"Responda utilizando apenas e exclusivamente as informações contidas no documento 'State of AI Report'. Se a informação não estiver lá, diga que não sabe."* Isso zerou as alucinações e manteve a fidelidade técnica.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📌 Resumo Estruturado do Assunto

1.  **A Revolução dos Transformers:** Modelos anteriores (como RNNs e LSTMs) processavam textos palavra por palavra, o que era lento e perdia o contexto em frases longas. A arquitetura Transformer introduziu o processamento paralelo e a *atenção*, permitindo que a máquina entenda a relação entre todas as palavras de um texto simultaneamente.
2.  **IA Tradicional vs. IA Generativa:** Enquanto a IA tradicional é analítica (classifica e prevê dados existentes), a IA Generativa utiliza distribuições de probabilidade para criar conteúdos novos (textos, códigos, imagens) baseando-se no padrão aprendido no treinamento.

### 🗂️ Glossário de Conceitos-Chave

* **LLM (Large Language Model):** Redes neurais gigantes treinadas em bilhões de textos para entender e gerar linguagem natural.
* **Tokens:** As menores unidades de texto que um modelo lê (podem ser sílabas ou pedaços de palavras).
* **Alucinação:** Fenômeno onde a IA gera uma resposta incorreta ou fictícia com total convicção.
* **Embeddings:** Vetores numéricos que representam o significado semântico de uma palavra ou frase no espaço multidimensional da IA.

### 🔄 Prompts Reutilizáveis para Revisão futura

* **Para criar flashcards:** *"Com base no caderno atual, gere 5 perguntas e respostas no estilo Flashcard para testar meu conhecimento sobre o mecanismo de Attention."*
* **Para analogias didáticas:** *"Explique o conceito de Embeddings contido na documentação da Microsoft usando uma analogia simples do mundo real para uma pessoa leiga."*
* **Para correlação:** *"Cruze as informações do Paper original com o Relatório Técnico e aponte: os desafios previstos em 2017 sobre Transformers se confirmaram no mercado atual?"*

---
