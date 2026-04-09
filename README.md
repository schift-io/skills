# Schift Skills for Claude Code

Claude Code skills that help you build, migrate, and manage AI agents with Schift.

## Available Skills

| Skill | Description |
|-------|-------------|
| [`build-agent`](./build-agent/) | Build a custom AI agent interactively with Claude Code or Codex. Asks what to build, scaffolds code, tests, and deploys. |
| [`migrate-to-schift`](./migrate-to-schift/) | Scan your codebase for components migrateable to Schift. Shows AS IS \| TO BE code comparison, cost savings (TCO), and ops complexity reduction. |
| [`onboard-to-schift`](./onboard-to-schift/) | Interactive onboarding — installs SDK, creates first collection, ingests a document, runs first search. Zero to working in 5 minutes. |

## Install

```bash
# Install a specific skill
claude install-skill schift-io/skills/migrate-to-schift

# Or clone and copy manually
git clone https://github.com/schift-io/skills.git
cp -r skills/migrate-to-schift ~/.claude/skills/
```

## Usage

After installing, use the skill in Claude Code:

```
/migrate-to-schift
```

The skill will:
1. Scan your `package.json`, `requirements.txt`, `pyproject.toml`, etc.
2. Detect vector DBs (Pinecone, Qdrant, Weaviate, Chroma...), RAG frameworks (LangChain, LlamaIndex), embedding APIs, and agent frameworks
3. Show AS IS | TO BE code comparison with your actual code
4. Calculate Total Cost of Ownership vs Schift Pro ($49/mo)
5. Run a live migration test on one component

## What gets detected

- **Vector databases**: Pinecone, Qdrant, Weaviate, Chroma, Milvus, pgvector, FAISS
- **OCR / Document processing**: Tesseract, AWS Textract, Google Document AI, LlamaParse, Unstructured, PyPDF, pdfplumber, pdf-parse, mammoth
- **RAG frameworks**: LangChain, LlamaIndex, custom pipelines
- **Embedding services**: OpenAI Embeddings, Cohere Embed, Voyage AI, Google Vertex AI Embeddings, Gemini Embeddings, sentence-transformers
- **Agent frameworks**: Mastra, CrewAI, AutoGen, Vercel AI SDK
- **Memory systems**: Mem0, Zep, custom context management
- **Self-hosted infra**: Docker Compose vector DBs, Terraform resources

## Contributing

PRs welcome. Each skill lives in its own directory with a `skill.md` file.

```
skill-name/
  skill.md    # Skill definition (frontmatter + instructions)
```

## Links

- [Schift](https://schift.io) - Supabase for AI Agents
- [Schift Docs](https://schift.io/docs)
- [@schift-io/sdk](https://www.npmjs.com/package/@schift-io/sdk) - TypeScript SDK
