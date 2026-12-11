# Ponos

**AI Orchestration Studio**

Orchestrate AI models in parallel graphs — without servers or user accounts.

Ponos is a visual workspace for building connected AI workflows in a spatial canvas. Combine model providers, validation, code transformation, data inputs, and external outputs in a single pipeline.

Connect OpenAI, Gemini, Claude, Grok, Ollama, or an open route using your own provider credentials (BYOK). Ponos also provides multimodel synthesis, deterministic validation, and browser-local encrypted credential storage.

> Start with a blank canvas, or generate a workflow from a natural-language description with Iasmi.

## Core engines

| Engine | Role | What it does |
| --- | --- | --- |
| **Iasmi** | Auto Architect | Turns natural-language descriptions into connected workflow graphs. |
| **Eleini** | Conscious Arena | Consults three or more models in parallel and synthesizes their responses. |
| **Loanna** | Guarded Browsing / Self Healing | Provides Johnson–Henriques validation with self-correction. |
| **Edouardos** | Time Travel Debug | Supports immutable snapshots, forks, and execution diffs. |

## Visual workflow canvas

Ponos uses a node-based canvas. Each node represents an operation or data source, and connections define how information moves through a workflow.

Available node families include:

- **AI Node** — run a selected AI model.
- **Eleini** — orchestrate parallel model consultation and synthesis.
- **Loanna** — apply validation and self-correction.
- **Code Transform** — transform workflow data into code.
- **GitHub Repository** — use a repository as an input source.
- **HTTP Request** — make HTTP requests as part of a workflow.
- **Input Source** — provide workflow input.
- **Machine Input** — provide structured inputs for model-training workflows and parameter experiments.
- **Output Dump** — send results to an external destination, such as a configured endpoint or webhook.

### Machine Input modes

- **Batch / Array**
- **Feedback Loop**
- **Multi Slot**
- **Parameter Slab**

### Output handling

Workflow results can be inspected and exported in supported output formats. Output Dump is designed for external delivery: it attempts to send results to a configured destination that can receive them, such as an endpoint or webhook.

## Model providers and BYOK

Ponos lets users connect their own provider credentials instead of requiring a Ponos account.

Supported connection options include:

- OpenAI
- Gemini
- Claude
- Grok
- Ollama
- Open routes

Users can select available models and test provider connections. BYOK credentials are encrypted locally in the browser.

Provider availability and model options depend on the configured provider and connection.

## Studio tools

- **Auto Loadout** — automatically arrange nodes on the canvas.
- **Clear Outputs** — clear generated outputs.
- **Compile** — compile a workflow to TypeScript or Python.
- **Export Pipeline** — export a workflow.
- **Import Pipeline** — import a workflow.
- **Reset Canvas** — reset the current canvas.
- **Add Node** — add nodes and operations to a workflow.

## Templates

- **Multimodel Code Audit** — a workflow template for reviewing code with multiple models.

## Getting started

1. Open Ponos.
2. Connect one or more model providers using your own API credentials, or configure a supported local/open route.
3. Test the connection and select the models you want to use.
4. Start with a blank canvas or ask Iasmi to generate a graph from a description.
5. Add nodes, connect them, configure the workflow, and execute it.
6. Inspect, compile, export, or route the results as needed.

## Project information

- **Project:** Ponos
- **Repository:** Ponos AI
- **Category:** AI orchestration / visual workflow studio
- **Credential model:** Bring Your Own Key (BYOK)

---

Ponos is an evolving project. Features, integrations, and supported models may change as development continues.
