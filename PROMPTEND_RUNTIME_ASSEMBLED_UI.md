## Promptend: runtime-assembled UI from validated IL (with a deterministic runtime)

Here’s the basic idea: stop asking models to generate UI code. Have them generate a **strict, validated UI spec** (an IL), then render it with a stable runtime.

Related prior work that’s directionally aligned:

- https://arxiv.org/html/2511.00843v1 (Portal UX Agent - NL specs -> renderer)
- https://arxiv.org/html/2509.07334v1 (SpecifyUI - structured UI specifications for iterative intent)
- https://arxiv.org/html/2508.19227v2 (Generative Interfaces for Language Models)

---

## The problem

### Why AI UI generation feels flaky right now

Most "AI UI generation" is still basically this:

- Natural language → **code** → build → deploy → UI

That pipeline is brittle because code forces the model to invent a ton of unbounded details (imports, file structure, framework glue, edge cases). Then you still pay the build/deploy/debug tax. Even with fast agents, it’s a multi-step workflow and it’s hard to know if it’ll work until you run it.

When the model outputs code, **validation is painful**:

- Code can be "almost right" and still blow up at runtime (missing imports, wrong APIs, subtle logic bugs, environment assumptions).
- Security/governance is hard because code is extremely expressive; safe subsets are hard to enforce after the fact.
- UI quality is inconsistent because the model is solving product design + layout + state + data fetching + framework mechanics all at once.

### Why "predefined UI" isn't enough anymore

The old approach (pre-build screens/flows) assumes you know requirements ahead of time. But user intent now shows up as **live, high-dimensional requests** ("show me X, filter by Y, compare Z, then export"), and it changes mid-conversation.

Static UI is governable but rigid. Code-generation UI is flexible but hard to trust.

### The shift: assemble UI at runtime

`Promptend` is basically saying: replace

- **Natural language → code → build → deploy**

with:

- **Natural language → validated IL spec → runtime execution → live UI**

### Flow diagram (registries → prompt → IL → runtime)

![Runtime-assembled UI flow](PROMPTEND_FLOW.svg)

This turns a bunch of "unbounded programming" into **bounded composition**: the model assembles from a controlled vocabulary, and you validate almost everything *before* execution.

Related work (roughly in this direction):

- **Portal UX Agent** (`2511.00843`): separates planning from assembly, and uses NL → structured spec + renderer.
- **SpecifyUI** (`2509.07334`): structured, parameterized UI specs for controllable iteration.
- **Generative Interfaces for Language Models** (`2508.19227`): interfaces generated/mediated around LM interaction (useful for "UI becomes dynamic around intent").

---

## The approach

### Assemble around the prompt - but on rails

The core move: make the model generate **a strict schema** (an Intermediate Language / IL), not arbitrary code.

The loop looks like:

- LLM outputs a **structured IL spec** with a known schema.
- The system validates the spec against hard rules + allow-lists.
- A runtime engine **interprets** it immediately to render UI and handle events/state/data.

Why this is nicer than code generation:

- **Bounded output**: the IL can only reference components/endpoints you explicitly allow.
- **Pre-execution validation**: reject malformed / out-of-scope / non-compliant specs before anything runs.
- **Deterministic runtime**: the interpreter is the only executor; generated artifacts don’t get to execute arbitrary logic.
- **Fast iteration**: no build step. New spec in → new UI out.

### "Apps as specs"

In this world, an "app" is basically:

- (IL spec + runtime + registries)

Sharing becomes lightweight: store the spec, load the runtime, render on demand. You’re not shipping a new compiled artifact for every UI shape.

### Governance: allow-lists + validation + retries

This only works if you lean into the constraints:

- strict allow-lists for **endpoints** and **components**
- validation and retries that converge on runnable specs

That's the thing that makes "prompted UI assembly" viable outside of demos.

---

## How it works (tech)

### Building blocks: an assemble-only vocabulary

`Promptend` assembles UIs from two curated registries:

- **`uiComponents`**: controlled component registry (string type → concrete UI component)
- **`dataSources` (API endpoints)**: controlled data registry (method/url/params/body schema + constraints)

The model doesn’t invent primitives. It selects and composes from what exists.

### What the model generates: IL (not code)

The IL is a JSON document with a few core primitives:

- **`meta`**: identifiers/metadata for versioning/traceability
- **`state`**: UI/app state (plain JSON)
- **`dataSources`**: declared API operations (+ `autoLoad`, `dependsOn`, `targetStatePath`)
- **`components`**: recursive component tree (`type`, `props`, `children`)
- **actions** inside props (event handlers): `setState`, `callDataSource`, `notification`, `multipleActions`, etc.
- **bindings**: `{{ ... }}` template expressions evaluated against an eval context (`state`, `record`, `event`, `allValues`, ...)

### The runtime: a deterministic interpreter that turns IL into UI

At runtime:

- `SchemaRenderer` validates minimum shape, initializes state, and wires `setState(path, value)`.
- A provider supplies context (`state`, `setState`, `executeAction`, `callDataSource`, registries).
- A recursive renderer walks `schema.components`, resolves bindings, and renders via the component registry.

Core subsystems:

- **Binding resolution**: recursively resolve `{{ ... }}` in strings/objects/arrays.
- **Actions**: deterministic state transitions + controlled side effects (notifications, data calls).
- **DataSources**: fetch requests defined in IL, optional transform, write-back to state, auto-load with dependency ordering.

### Concrete example: "Create User" (registry -> IL -> runtime execution)

Below is a minimal end-to-end example showing how the building blocks constrain generation *and* how the runtime turns the IL into a working UI.

#### 1) Building blocks provided to the model (allow-listed registries)
**UI component metadata (example: `Button`)** - the model can only pick  **available** components.

Example of metadata for single ui components:

```json
{
  "Button": {
    "type": "Button",
    "description": "Clickable button for actions",
    "props": {
      "type": { "type": "string", "enum": ["primary", "default", "dashed", "text", "link"] },
      "loading": { "type": "boolean | string (template)", "example": "{{state.isSaving}}" },
      "disabled": { "type": "boolean | string (template)", "example": "{{state.isSubmitting}}" },
      "onClick": { "type": "ActionDefinition", "description": "Click handler" }
    },
    "children": "string or ComponentDefinition"
  }
}
```

**Data source metadata (example endpoint: `createUser`)** - the model can only pick **available** endpoints.

Example of endpoint definition:

```json
{
  "dataSourceId": "promptend-user-create",
  "operationId": "createUser",
  "method": "POST",
  "fullPath": "https://promptend-api-nvau.onrender.com/api/users-kanban-board",
  "requestBody": {
    "required": true,
    "contentType": "application/json",
    "schema": {
      "name": "string (required, minLength: 1)",
      "role": "admin | manager | developer | viewer (default: developer)",
      "image": "string | null"
    }
  }
}
```

The important constraint: **the LLM is "free" to design the UI composition**, but it is **not free** to invent new components, new props, or new API calls.

#### 2) What the model returns (example IL spec matching the schema)
This is the kind of JSON IL the model outputs. It's "UI as data": components, state, dataSources, and actions - **no code**.

```json
{
  "meta": {
    "id": "users-create",
    "version": "1.0.0",
    "title": "Create User",
    "description": "Simple user creation form"
  },
  "state": {
    "form": { "name": "", "role": "developer", "image": "" },
    "isSaving": false,
    "saveResult": null
  },
  "dataSources": {
    "createUser": {
      "method": "POST",
      "url": "https://promptend-api-nvau.onrender.com/api/users-kanban-board",
      "body": {
        "name": "{{state.form.name}}",
        "role": "{{state.form.role}}",
        "image": "{{state.form.image || null}}"
      },
      "targetStatePath": "saveResult"
    }
  },
  "components": [
    {
      "type": "Card",
      "props": { "title": "Create user" },
      "children": [
        {
          "type": "Form",
          "props": { "layout": "vertical" },
          "children": [
            {
              "type": "Input",
              "props": {
                "placeholder": "Name",
                "value": "{{state.form.name}}",
                "onChange": {
                  "action": "setState",
                  "path": "form.name",
                  "value": "{{event.target.value}}"
                }
              }
            },
            {
              "type": "Select",
              "props": {
                "value": "{{state.form.role}}",
                "options": [
                  { "label": "Admin", "value": "admin" },
                  { "label": "Manager", "value": "manager" },
                  { "label": "Developer", "value": "developer" },
                  { "label": "Viewer", "value": "viewer" }
                ],
                "onChange": {
                  "action": "setState",
                  "path": "form.role",
                  "value": "{{event}}"
                }
              }
            },
            {
              "type": "Input",
              "props": {
                "placeholder": "Image URL (optional)",
                "value": "{{state.form.image}}",
                "onChange": {
                  "action": "setState",
                  "path": "form.image",
                  "value": "{{event.target.value}}"
                }
              }
            },
            {
              "type": "Button",
              "props": {
                "type": "primary",
                "loading": "{{state.isSaving}}",
                "disabled": "{{!state.form.name}}",
                "onClick": {
                  "action": "multipleActions",
                  "actions": [
                    {
                      "action": "setState",
                      "path": "isSaving",
                      "value": true
                    },
                    {
                      "action": "callDataSource",
                      "dataSourceName": "createUser",
                      "onComplete": [
                        {
                          "action": "notification",
                          "notificationConfig": {
                            "type": "success",
                            "message": "User created"
                          }
                        },
                        {
                          "action": "setState",
                          "path": "form",
                          "value": { "name": "", "role": "developer", "image": "" }
                        },
                        {
                          "action": "setState",
                          "path": "isSaving",
                          "value": false
                        }
                      ],
                      "onError": [
                        {
                          "action": "notification",
                          "notificationConfig": {
                            "type": "error",
                            "message": "Create failed"
                          }
                        },
                        {
                          "action": "setState",
                          "path": "isSaving",
                          "value": false
                        }
                      ]
                    }
                  ]
                }
              },
              "children": "Create"
            }
          ]
        },
        { "type": "Divider" },
        {
          "type": "CodeBlock",
          "props": {
            "title": "Last response",
            "value": "{{JSON.stringify(state.saveResult, null, 2)}}"
          }
        }
      ]
    }
  ]
}
```

Notes:
- The UI design is flexible (layout, validation UX, where to show the response), but **runtime behavior stays bounded** because actions and data calls are limited to what the runtime implements.
- The component types used above (`Card`, `Form`, `Input`, `Select`, `Divider`, `CodeBlock`) must exist in your allow-listed `uiComponents` registry in a real system - otherwise validation rejects the spec. (`Button` is shown explicitly because it's the core "action bridge" between UI and runtime.)

#### 3) What the deterministic runtime does with it (step-by-step)
1) **Parse + validate**
   - Validate JSON against the IL schema (required keys, action shapes, types).
   - Validate allow-lists:
     - every `component.type` must exist in `uiComponents`
     - every `dataSources.*` must match an allowed endpoint definition (method/url/body shape constraints)
     - (optional but recommended) every prop key must be allowed for that component type

2) **Initialize state**
   - Runtime creates the initial state store from `schema.state`.
   - It exposes `setState(path, value)` with deterministic semantics (deep set by path).

3) **Render**
   - Runtime walks `schema.components` recursively.
   - For each node it:
     - resolves bindings (e.g. `{{state.form.name}}`) against the evaluation context
     - instantiates the concrete React component from the registry for `type`
     - renders children (strings or nested components)

4) **Attach event handlers as actions**
   - Props like `onChange` / `onClick` are not arbitrary functions; they are **ActionDefinition objects**.
   - When an event fires, runtime calls `executeAction(action, { event, state, ... })`.

5) **Execute actions**
   - `setState`: updates state → triggers a re-render/subscription update.
   - `callDataSource`:
     - resolves templates in `params/body/headers`
     - performs the request (fetch)
     - writes response to `targetStatePath`
     - runs `onComplete` or `onError` actions deterministically (notifications, more state updates)

This is the "engine room" of `Promptend`: **the interpreter is the only executor**, and the model's output is just data that has to pass validation.

### Generation: validate scope → generate → parse → validate → retry

The backend generation loop is:

- **Scope validation**: confirm the request is satisfiable using only the provided endpoints (stop prompt drift).
- **Example selection**: pick best IL examples to anchor output patterns.
- **Prompt construction**: include strict schema + allowed endpoints + allowed components.
- **Generate + parse**: produce candidate JSON IL.
- **Validate + retry**: enforce allow-lists and schema constraints; retry with explicit error feedback.

### Outcome

The overall flow is:

- Provide **allowed endpoints + allowed components**
- LLM generates a **validated IL spec**
- Runtime interprets the spec into a **live UI**, with predictable behavior because execution is limited to the runtime’s supported semantics

That's the "runtime-assembled UI" model: UI isn't predefined and we avoid unconstrained code generation by shifting expressiveness into a structured, validated IL plus a deterministic interpreter.
