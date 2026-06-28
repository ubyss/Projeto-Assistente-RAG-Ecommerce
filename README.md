<p align="center">
  <img src="logo_infnet.png" alt="Faculdade Infnet" width="320">
</p>

# Assistente Cognitivo para Suporte Técnico em E-commerce com RAG

**Disciplina:** Sistemas Cognitivos com Large Language Models — Faculdade Infnet

Assistente em Python que responde dúvidas técnicas sobre plataforma de e-commerce usando RAG (Retrieval Augmented Generation), embeddings semânticos e Ollama para inferência local.

## Problema

Times de suporte e desenvolvimento recebem dúvidas repetidas sobre checkout, frete, produtos, sellers, integrações e erros de API. O assistente consulta uma base técnica fictícia e responde com base nos documentos recuperados, reduzindo respostas genéricas ou alucinadas.

## Requisitos

- Python 3.10+
- [Ollama](https://ollama.com/) instalado e em execução
- Modelo LLM baixado no Ollama (padrão: `llama3.2`)

```bash
ollama pull llama3.2
ollama pull nomic-embed-text   # fallback se PyTorch/HuggingFace falhar no Windows
ollama serve
```

## Instalação

```bash
pip install -r requirements.txt
```

## Base de conhecimento

Documentos em `data/`:

- `checkout.md`
- `frete.md`
- `produtos.md`
- `sellers.md`
- `marketplace.md`
- `integracoes.md`
- `erros-comuns.md`
- `politicas-de-suporte.md`

## Execução

Abra e execute o notebook principal:

```bash
jupyter notebook Projeto_Assistente_RAG_Ecommerce.ipynb
```

Execute as células em ordem. Na primeira execução, o modelo de embeddings `sentence-transformers/all-MiniLM-L6-v2` será baixado automaticamente.

## Arquitetura

```
Pergunta do usuário
       │
       ▼
Classificação (Ollama + prompts)
       │
       ▼
Embeddings (MiniLM) → FAISS (busca densa) + BM25 (busca híbrida)
       │
       ▼
Prompt aumentado com contexto recuperado
       │
       ▼
Geração (Ollama local) → JSON validado (Pydantic)
```

## Configuração do Ollama

Variáveis ajustáveis na célula de configuração do notebook:

| Variável | Padrão | Descrição |
|----------|--------|-----------|
| `OLLAMA_BASE_URL` | `http://localhost:11434` | URL da API local |
| `OLLAMA_MODEL` | `llama3.2` | Modelo de geração |
| `TOP_K` | `4` | Documentos recuperados |
| `CHUNK_SIZE` | `500` | Tamanho dos chunks |
| `CHUNK_OVERLAP` | `80` | Sobreposição entre chunks |

## Funcionalidades

1. **Perguntas e respostas com RAG** — recupera chunks relevantes e gera resposta fundamentada
2. **Classificação da solicitação** — categorias: Checkout, Frete, Produto, Seller, Integração, Pagamento, Erro técnico
3. **Saída estruturada em JSON** — validada com Pydantic
4. **Comparação com e sem RAG** — demonstra redução de alucinação
5. **Comparação de prompts** — zero-shot, few-shot, chain-of-thought e meta-prompting

## Competências cobertas (rubrica)

| Ponto | Implementação |
|-------|---------------|
| 1. NLP com LLMs | Sentence Transformers, pipeline HF zero-shot, Ollama |
| 2. Prompt Engineering | 4+ técnicas, JSON com Pydantic, iteração comparativa |
| 3. Embeddings e busca | FAISS, BM25 híbrido, análise de acertos/falhas |
| 4. Inferência local | Ollama — privacidade, custo, latência |
| 5. Pipeline RAG | chunking, indexação, recuperação, geração, segurança |

## Perguntas de teste sugeridas

- Por que o botão de finalizar compra não aparece?
- O frete não retorna para um CEP específico, o que validar?
- Como saber se um produto está sem seller?
- O cliente informou erro no pagamento, quais dados devo pedir?
- O produto aparece na busca, mas não aparece na vitrine. O que pode ser?

## Limitações conhecidas

- Qualidade depende do modelo Ollama local (hardware e versão)
- Chunks fixos podem cortar contexto entre seções
- JSON pode falhar em modelos menores — há fallback de parsing
- Base fictícia — não substitui documentação oficial de plataformas reais

## Segurança

- Nenhuma chave de API exposta (execução 100% local)
- Sanitização básica contra prompt injection documentada no notebook
- Contexto recuperado delimitado explicitamente no prompt
