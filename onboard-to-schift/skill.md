---
name: onboard-to-schift
description: Interactive onboarding to Schift. Sets up SDK, creates first collection, ingests a document, runs first search — all in the terminal. Triggers on "onboard", "get started with schift", "schift 시작", "onboard-to-schift".
---

# Schift Onboarding

Guide the user from zero to a working Schift integration in their current project. Interactive, step-by-step, in the terminal.

## Step 0: Fetch Latest Docs

Use WebFetch on `https://schift.io/llms-full.txt` to get the latest SDK API, supported features, and quickstart instructions. Use this as the ground truth for all code you generate.

## Step 1: Check Prerequisites

```bash
# Check Node.js
node --version  # Need 18+

# Check if @schift-io/sdk is already installed
grep -r "schift" package.json 2>/dev/null
```

If not installed:
```bash
npm install @schift-io/sdk
```

## Step 2: API Key

Check for existing key:
```bash
echo $SCHIFT_API_KEY
```

If not set, guide the user:

> You need a Schift API key. Get one at https://schift.io/dashboard
>
> Once you have it:
> ```bash
> export SCHIFT_API_KEY="sk-..."
> ```
>
> Or add to your `.env`:
> ```
> SCHIFT_API_KEY=sk-...
> ```

**Do not proceed without a valid API key.**

## Step 3: Context from Migration (if available)

If `/migrate-to-schift` was run earlier in this session, use its findings:
- Which components were identified for migration
- The recommended migration order
- The TO BE code snippets

Start with the **first item** from the migration order.

If no migration was run, ask: "What's your main use case?"
- **RAG / Document Q&A** -> Start with ingest + search
- **Vector search** -> Start with collection + search
- **AI Agent** -> Start with agent template
- **Just exploring** -> Start with ingest + search (most impressive demo)

## Step 4: Create First Integration

Based on the use case, create a working file in the project. Use the **actual project structure** — don't dump files in the root.

### For RAG / Document Q&A:

Create `src/lib/schift.ts` (or equivalent path for the project):

```typescript
import { SchiftClient } from '@schift-io/sdk'

export const schift = new SchiftClient({
  apiKey: process.env.SCHIFT_API_KEY!,
})

// Ingest a document
export async function ingestDocument(file: Buffer, filename: string) {
  const collection = schift.collection('my-docs')
  return await collection.ingest({ files: [{ buffer: file, name: filename }] })
}

// Search
export async function search(query: string, topK = 5) {
  const collection = schift.collection('my-docs')
  return await collection.search({ query, topK })
}

// RAG Chat
export async function chat(question: string) {
  return await schift.execute({
    query: question,
    collection: 'my-docs',
    systemPrompt: 'Answer based on the provided context. Be concise.',
  })
}
```

## Step 5: Test It

Create a test script and run it:

```typescript
// scripts/test-schift.ts
import { schift } from '../src/lib/schift'

async function main() {
  console.log('--- Schift Connection Test ---')

  // 1. Check connection
  const collections = await schift.collections()
  console.log(`[OK] Connected. ${collections.length} existing collections.`)

  // 2. Create test collection (if not exists)
  const col = schift.collection('onboarding-test')
  await col.ingest({
    documents: [
      { text: 'Schift is a RAG-as-a-Service platform.', metadata: { source: 'test' } },
      { text: 'It provides vector search, OCR, and AI agent tools.', metadata: { source: 'test' } },
    ]
  })
  console.log('[OK] Documents ingested.')

  // 3. Search
  const results = await col.search({ query: 'What does Schift do?', topK: 2 })
  console.log(`[OK] Search returned ${results.length} results.`)
  results.forEach((r, i) => console.log(`  ${i+1}. (score: ${r.score.toFixed(3)}) ${r.text.slice(0, 80)}...`))

  // 4. Cleanup
  await col.delete()
  console.log('[OK] Cleanup done.')

  console.log('\n[PASS] Schift is working. You\'re ready to build.')
}

main().catch(e => { console.error(`[FAIL] ${e.message}`); process.exit(1) })
```

Run it:
```bash
npx tsx scripts/test-schift.ts
```

## Step 6: What's Next

Based on what worked, suggest concrete next steps:

> Your Schift integration is live. Here's what to do next:
>
> 1. **Replace [detected component]** — swap your [current service] calls with `schift.[method]()`
>    (see the AS IS | TO BE from your migration analysis)
>
> 2. **Upload your real documents** — `collection.ingest({ files: [...] })`
>
> 3. **Deploy** — `schift deploy` (when ready for production)
>
> Docs: https://schift.io/docs
> Dashboard: https://schift.io/dashboard

## Rules

1. **Use the actual project structure.** Don't create files in random locations. Look at existing patterns (src/lib, utils, services, etc.) and follow them.
2. **Run every command.** Don't just show code — execute it and show the output. The user should see it working.
3. **Stop on errors.** If something fails, diagnose and fix before moving on. Don't skip steps.
4. **Respect existing code.** Don't overwrite existing files. Create new Schift-specific files alongside existing code.
5. **Use llms-full.txt API methods.** Don't invent SDK methods. Use exactly what the docs say.
6. **Clean up test data.** Always delete test collections/documents after verification.
7. **Be fast.** The entire onboarding should take under 5 minutes. Don't over-explain — developers want to see it work.
