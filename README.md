# Assistente Jurídico RAG para a Lei 8.112/1990

Projeto final de **Processamento de Linguagem Natural (PLN)** voltado à construção de um **assistente jurídico baseado em RAG (Retrieval-Augmented Generation)** para consultas sobre a **Lei 8.112/1990**, que dispõe sobre o regime jurídico dos servidores públicos civis da União.

## Visão geral

Este repositório apresenta uma solução de pergunta e resposta jurídica restrita ao conteúdo da Lei 8.112/1990. A proposta combina:

- **ingestão e processamento de PDF**
- **segmentação hierárquica por artigos**
- **busca semântica com embeddings**
- **geração de respostas com LLM**
- **avaliação com conjunto de perguntas**
- **interface interativa para testes**

A ideia central é permitir que o usuário faça perguntas em linguagem natural sobre a lei, receba uma resposta fundamentada no texto recuperado e visualize os trechos utilizados como contexto.

## Estrutura do repositório

```text
.
├── Trabalho_PLN.ipynb
├── Apresentação-Oráculo_RAG_8.112.pdf
└── Relatório Técnico_ Assistente Jurídico RAG.pdf
```

### Arquivos

- **Trabalho_PLN.ipynb**  
  Notebook principal com toda a implementação do pipeline RAG, incluindo ingestão, indexação, recuperação, geração, avaliação e interface.

- **Apresentação-Oráculo_RAG_8.112.pdf**  
  Material de apresentação do projeto.

- **Relatório Técnico_ Assistente Jurídico RAG.pdf**  
  Documento técnico com a descrição da proposta, arquitetura e resultados.

## Funcionalidades implementadas

### 1. Ingestão do corpus jurídico
O notebook realiza o upload do PDF da Lei 8.112/1990 e prepara o ambiente de execução. O fluxo foi pensado para execução em **Google Colab**, com limpeza automática da pasta de trabalho antes de uma nova execução.

### 2. Processamento hierárquico da lei
O texto do PDF é extraído e organizado em uma estrutura hierárquica baseada em:

- **Título**
- **Capítulo**
- **Seção**
- **Artigo**

Cada artigo é salvo como um chunk individual, com metadados como:

- `chunk_id`
- `doc_id`
- `titulo`
- `fonte`
- `texto`

Essa organização ajuda a preservar contexto jurídico e melhora a qualidade da recuperação.

### 3. Banco vetorial
Os chunks são indexados em uma coleção no **ChromaDB**, utilizando embeddings do modelo:

- `all-MiniLM-L6-v2`

Isso permite a realização de **busca densa/semântica** sobre a base.

### 4. Geração de respostas com RAG
O sistema consulta os trechos mais relevantes e envia o contexto recuperado para um modelo hospedado via **Groq**, configurado no notebook com o modelo:

- `qwen/qwen3-32b`

A resposta é gerada com restrições explícitas para:

- usar apenas o contexto recuperado
- evitar conhecimento externo
- citar as fontes recuperadas
- recusar perguntas fora do escopo da base

### 5. Modos de busca e trilhas de geração
A interface permite alternar entre diferentes estratégias:

#### Modos de busca
- **Densa (Semântica / ChromaDB)**
- **Esparsa (Palavra-chave)**

#### Trilhas de geração
- **Baseline (Prompt Básico)**
- **Trilha E (Prompt Avançado)**

A Trilha E inclui guardrails, groundedness e um template mais rígido para formatação da resposta.

### 6. Avaliação
O notebook define um **golden set com 15 perguntas**, cobrindo três grupos:

- perguntas factuais diretas
- perguntas que exigem combinação de trechos
- perguntas fora do escopo do corpus

Também são previstas métricas como:

- `Recall@3`
- `Recall@5`
- `Recall@10`

Além disso, a avaliação considera critérios qualitativos como:

- groundedness
- correção
- citações
- alucinação
- recusa
- consistência de formato

### 7. Interface interativa
Foi construída uma interface com **Gradio** para facilitar testes com o assistente, permitindo selecionar:

- a pergunta do usuário
- a trilha de geração
- o modo de busca
- o número de trechos recuperados (`k`)

A interface retorna:

- **resposta gerada**
- **trechos recuperados**

## Tecnologias utilizadas

As principais bibliotecas identificadas no notebook são:

- `PyMuPDF`
- `pandas`
- `groq`
- `gradio`
- `chromadb`
- `sentence-transformers`

## Como executar

### Requisitos
Recomenda-se executar o projeto em **Google Colab**, pois o notebook utiliza recursos específicos desse ambiente, como:

- `google.colab.files`
- `google.colab.userdata`

### Passos gerais

1. Abra o notebook `Trabalho_PLN.ipynb`.
2. Instale as dependências.
3. Configure a chave da API Groq no ambiente do Colab.
4. Faça upload do PDF da Lei 8.112/1990.
5. Execute as células para:
   - processar o corpus
   - indexar os chunks no ChromaDB
   - testar perguntas
   - rodar a avaliação
   - iniciar a interface Gradio

## Exemplo de fluxo do sistema

```text
PDF da Lei 8.112
   ↓
Extração de texto
   ↓
Chunking hierárquico por artigo
   ↓
Geração de embeddings
   ↓
Indexação no ChromaDB
   ↓
Consulta do usuário
   ↓
Recuperação dos trechos mais relevantes
   ↓
LLM via Groq
   ↓
Resposta fundamentada + fontes
```

## Objetivo acadêmico

Este projeto foi desenvolvido como trabalho final da disciplina de **Processamento de Linguagem Natural**, explorando na prática conceitos como:

- recuperação de informação
- embeddings
- geração aumentada por recuperação
- avaliação de sistemas de QA
- engenharia de prompts
- grounded generation

## Limitações

- O assistente é **restrito à base fornecida**, com foco na Lei 8.112/1990.
- A qualidade das respostas depende da qualidade da extração do PDF e da recuperação dos chunks.
- O sistema não substitui interpretação jurídica profissional.
- O notebook está fortemente acoplado ao ambiente Colab.

## Possíveis melhorias

- implementar busca híbrida real (densa + esparsa)
- persistir o banco vetorial
- melhorar avaliação automática das respostas
- adicionar reranking
- tratar melhor referências cruzadas entre artigos
- empacotar a aplicação fora do notebook
- publicar a interface em ambiente permanente

## Autor

Repositório mantido por **rmoliveira17**.

## Licença

Adicione aqui a licença desejada para o projeto, caso aplicável.
