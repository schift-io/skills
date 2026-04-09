---
name: build-agent
description: Build a custom Schift AI agent interactively. Invoked by create-schift "Build with AI" option. Asks what to build, scaffolds code, tests, and deploys. Triggers on "build agent", "build-agent", "에이전트 만들어줘".
---

# Schift Agent Builder

Build a custom AI agent for the user from scratch, interactively. This project was scaffolded with `create-schift` and has `@schift-io/sdk` installed.

## Step 0: Fetch Latest SDK Docs

Use WebFetch on `https://schift.io/llms-full.txt` to get the latest SDK API and features. Use this as ground truth for all code you generate.

## Step 1: Understand What to Build

Ask the user:

> What kind of agent do you want to build?
>
> Examples:
> - Customer support chatbot (answers from your docs)
> - Research assistant (searches and summarizes)
> - Document Q&A (upload files, ask questions)
> - Internal knowledge base (company wiki search)
> - Custom workflow (multi-step with tools)

Then ask about data:

> Do you have documents to search?
> - Local files (PDF, markdown, text)
> - Existing Schift bucket
> - URLs to crawl
> - No data yet (I'll add later)

## Step 2: Build the Agent

Based on user's answers, create/modify `src/agent.ts` and `schift.config.json`.

### Pattern: RAG Agent (has documents)

```typescript
import { Schift, Agent, RAG, OpenAIModel } from "@schift-io/sdk";
import { readFileSync } from "node:fs";
import { resolve } from "node:path";
import { createInterface } from "node:readline";

const config = JSON.parse(readFileSync(resolve(import.meta.dirname, "..", "schift.config.json"), "utf-8"));

const schift = new Schift({ apiKey: process.env.SCHIFT_API_KEY! });

const rag = new RAG(
  { bucket: config.rag.bucket, topK: 5 },
  schift.transport,
);

const agent = new Agent({
  name: config.agent.name,
  instructions: config.agent.instructions,
  model: OpenAIModel.GPT_4O_MINI,
  transport: schift.transport,
  rag,
});

const rl = createInterface({ input: process.stdin, output: process.stdout });
console.log(`\n${config.agent.name} ready. Type your question (Ctrl+C to exit).\n`);

function prompt() {
  rl.question("You: ", async (input) => {
    if (!input.trim()) return prompt();
    try {
      const result = await agent.run(input);
      console.log(`\nAgent: ${result.output}\n`);
    } catch (err: any) {
      console.error(`Error: ${err.message}\n`);
    }
    prompt();
  });
}

prompt();
```

### Pattern: Skills Agent (multi-step workflows)

```typescript
import { Schift, Agent, OpenAIModel, loadSkills } from "@schift-io/sdk";

const skills = await loadSkills(resolve(import.meta.dirname, "..", "skills"));

const agent = new Agent({
  name: config.agent.name,
  instructions: config.agent.instructions,
  model: OpenAIModel.GPT_4O_MINI,
  transport: schift.transport,
  skills: { loader: skills },
  parallelToolExecution: true,
});

agent.on("tool_call", (e) => console.log(`[tool] ${e.toolName}`));
```

### Pattern: Plain Agent (no data, just LLM)

```typescript
import { Schift, Agent, OpenAIModel } from "@schift-io/sdk";

const agent = new Agent({
  name: config.agent.name,
  instructions: config.agent.instructions,
  model: OpenAIModel.GPT_4O_MINI,
  transport: schift.transport,
});
```

### BYOK (Bring Your Own Key)

If the user wants to use their own LLM provider, add to `.env`:
```
SCHIFT_PROVIDER_API_KEY=sk-...
SCHIFT_PROVIDER_ENDPOINT_URL=https://api.openai.com/v1
```

## Step 3: Update Config

Update `schift.config.json` to match what was built:

```json
{
  "name": "project-name",
  "template": "custom",
  "agent": {
    "name": "project-name",
    "model": "openai/gpt-4o-mini",
    "instructions": "Tailored instructions based on user's use case."
  },
  "rag": {
    "bucket": "project-name-docs",
    "dataDir": "./data"
  }
}
```

## Step 4: Test

Run the agent:
```bash
npm run dev
```

If the user has documents, help them ingest first:
```bash
npx schift auth login
npx schift deploy
```

## Step 5: Iterate

After first test, ask:
> How does it look? Want to adjust the instructions, add tools, or change the model?

Common iterations:
- Adjust system instructions for better responses
- Add skills for multi-step workflows
- Change model (GPT-4o for quality, GPT-4o-mini for speed)
- Add event handlers for logging/monitoring

## Step 6: Deploy

When the user is satisfied:
```bash
npx schift deploy
```

Show them the API endpoint:
> Your agent is live at:
> `POST https://api.schift.io/v1/agents/{agentId}/runs`
>
> Dashboard: https://schift.io/dashboard

## Rules

1. **Use llms-full.txt as ground truth.** Don't invent SDK methods.
2. **Run every command.** Don't just show code -- execute and verify.
3. **Start minimal.** Build the simplest working agent first, then iterate.
4. **Read config from file.** Never hardcode project name, bucket, or model.
5. **Handle errors.** Always wrap agent calls in try/catch.
6. **Be fast.** Working agent in under 5 minutes. Don't over-explain.
7. **Respect existing files.** Modify `src/agent.ts` and `schift.config.json`, don't create random files.
