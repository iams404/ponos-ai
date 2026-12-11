![Ponos — Orquestre modelos de IA em grafos paralelos, sem servidores, sem contas.](assets/ponos-banner.svg)

# Ponos

**AI orchestration through parallel graphs.**

Orchestrate AI models in connected graphs — without requiring a Ponos account or a dedicated Ponos server.

Ponos is a visual workspace built around a node-based canvas. Nodes represent models, operations, inputs, and outputs; connections define how data moves through a workflow.

Ponos is free to use. It is an independent project and is not part of Alikis Studios.

## Core engines

| Engine | Role | Description |
| --- | --- | --- |
| **Iasmi** | Auto Architect | Turns a natural-language description into a connected workflow graph. |
| **Eleini** | Conscious Arena | Consults three or more models in parallel and synthesizes their responses. |
| **Loanna** | Guarded Browsing / Self Healing | Applies the project's Johnson–Henriques validation and self-correction process. |
| **Edouardos** | Time Travel Debug | Works with immutable snapshots, forks, and execution differences. |

## The canvas

Ponos workflows are assembled visually by adding nodes and connecting them.

Node types described in the current project include:

- **AI Node** — runs a selected model.
- **Eleini** — coordinates parallel model consultation and synthesis.
- **Loanna** — performs validation and self-correction.
- **Code Transform** — transforms data or code.
- **GitHub Repository** — brings repository content into a workflow.
- **HTTP Request** — makes an HTTP request.
- **Input Source** — supplies input data.
- **Machine Input** — provides structured input modes:
  - Batch / Array
  - Feedback Loop
  - Multi Slot
  - Parameter Slab
- **Output Dump** — intended to send workflow results to an external destination, such as a configured endpoint or webhook. **This node is still being added.**

Results can also be inspected in the formats supported by the interface, including preview, array, Markdown, JSON, and TXT.

## Model connections

Ponos follows a BYOK (Bring Your Own Key) approach: users connect their own provider credentials and choose from the models available through those connections.

The provider options described for the project include OpenAI, Gemini, Grok, Ollama, and open routes. Provider and model availability depends on the configured connection.

The project describes provider credentials as encrypted locally in the browser.

## Studio tools

The canvas includes tools for arranging nodes, clearing outputs, compiling workflows to TypeScript or Python, importing and exporting pipelines, resetting the canvas, and adding nodes.

## Template

- **Multimodel Code Audit**

## Project principles

- Free to use.
- No Ponos user account required.
- Minimal, monochromatic visual identity with restrained details.
- Greek references belong to the project's identity; they do not require decorative or overloaded layouts.

## Project status

Ponos is evolving. The descriptions above reflect the capabilities and interface elements documented so far. Features still being implemented are identified as such rather than presented as complete.
