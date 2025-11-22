---
id: page-customization
title: "Extensibility Guide"
order: 10
importance: medium
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [utils/apiHelpers.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/utils/apiHelpers.ts)
- [types.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/types.ts)
- [prompts.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/prompts.ts)
- [App.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/App.tsx)
- [store.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/store.ts)
- [services/agenticApiService.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/services/agenticApiService.ts)
- [components/ChatMessageItem.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/components/ChatMessageItem.tsx)

</details>

# Extensibility Guide

The SIFT-Toolbox is designed with a modular architecture that allows for significant extensibility, particularly in its integration with various AI providers and models. This guide outlines the core concepts and procedures for extending the application's capabilities, such as adding new AI models, integrating new providers, and customizing system behavior through prompts.

The extensibility model is centered around a set of core data structures, a flexible API service layer, and a centralized state management system. By understanding these components, developers can effectively enhance the tool's functionality.

## Core Data Structures for Extensibility

The foundation of the application's extensibility lies in a set of well-defined types that describe AI providers, models, and their parameters. These structures ensure consistency and provide a clear blueprint for adding new components.

Sources: [types.ts]()

### AIProvider Enum

The `AIProvider` enum is the primary identifier for different AI service providers supported by the application. To integrate a new provider, its identifier must first be added to this enum.

```typescript
// types.ts:133-138
export enum AIProvider {
  GOOGLE_GEMINI = 'GOOGLE_GEMINI',
  OPENAI = 'OPENAI',
  OPENROUTER = 'OPENROUTER',
  MISTRAL = 'MISTRAL',
}
```
Sources: [types.ts:133-138]()

### AIModelConfig Interface

The `AIModelConfig` interface is the central data structure for defining an AI model. Each model available in the application must have a corresponding configuration object that implements this interface. This configuration-driven approach makes adding new models straightforward.

| Property | Type | Description |
|---|---|---|
| `id` | `string` | A unique identifier for the model. |
| `name` | `string` | The user-facing display name for the model. |
| `provider` | `AIProvider` | The provider this model belongs to, from the `AIProvider` enum. |
| `parameters` | `ModelParameter[]` | An array of configurable parameters for the model. |
| `supportsGoogleSearch` | `boolean` (optional) | Indicates if the model supports Google Search (specific to Gemini). |
| `supportsVision` | `boolean` (optional) | A general flag for image input capability. |
| `supportsUrlContext` | `boolean` (optional) | Flag for URL context tool capability. |
| `supportsThinking` | `boolean` (optional) | Flag for models that use `<think>` tags. |
| `defaultSystemPrompt` | `string` (optional) | A model-specific default system prompt. |

Sources: [types.ts:28-37]()

### ModelParameter Interface

The `ModelParameter` interface defines the schema for individual settings that can be configured for an `AIModelConfig`, such as temperature or max tokens. This allows the UI to dynamically generate controls for any model's specific parameters.

| Property | Type | Description |
|---|---|---|
| `key` | `string` | The parameter key sent to the API (e.g., 'temperature'). |
| `label` | `string` | The user-facing label for the parameter. |
| `type` | `ModelParameterType` | The UI control type ('slider', 'number', 'text', 'select'). |
| `min`, `max`, `step` | `number` (optional) | Values for slider or number inputs. |
| `defaultValue` | `number \| string` | The default value for the parameter. |
| `options` | `ModelParameterOption[]` (optional) | Options for 'select' type parameters. |
| `description` | `string` (optional) | A tooltip or help text for the parameter. |
| `unit` | `string` (optional) | A unit to display (e.g., 'tokens'). |

Sources: [types.ts:14-26]()

The following diagram illustrates the relationships between these core data structures.

```mermaid
erDiagram
    AIProvider ||--o{ AIModelConfig : "provides"
    AIModelConfig ||--o{ ModelParameter : "has"
```
Sources: [types.ts:14-37, 133-138]()

## Adding a New AI Provider

Integrating a new AI provider is the most involved extension and requires modifications in several key areas of the codebase.

### Step 1: Update AIProvider Enum

First, add the new provider's name to the `AIProvider` enum in `types.ts`.

Sources: [types.ts:133-138]()

### Step 2: Extend the API Service

The `AgenticApiService` class in `services/agenticApiService.ts` is responsible for communicating with the various AI provider APIs. The `streamSiftAnalysis` method contains the provider-specific logic that must be extended. A new provider would likely require adding a new conditional branch to handle its specific API requests, authentication, and response streaming.

Sources: [services/agenticApiService.ts:37-51]()

### Step 3: Adapt Chat History Formatting

Different providers require chat history to be formatted in different ways. The `getTruncatedHistoryForApi` function in `utils/apiHelpers.ts` handles this transformation. You must add logic to correctly format messages for the new provider's API. The existing implementation distinguishes between `GOOGLE_GEMINI` and a common format for OpenAI, OpenRouter, and Mistral.

The logic flow for this function is as follows:

```mermaid
graph TD
    A[getTruncatedHistoryForApi] --> B{Provider Type?};
    B -- GOOGLE_GEMINI --> C[Format for Gemini API];
    B -- OpenAI/OpenRouter/Mistral --> D[Format for OpenAI API];
    C --> E[Return { gemini: [...] }];
    D --> F[Return { openai: [...] }];
```
Sources: [utils/apiHelpers.ts:31-72]()

## Customizing System Prompts

The system prompt sent to the AI is highly customizable and follows a specific hierarchy of overrides. This allows for global, per-model, and per-session prompt configurations. The logic is encapsulated in the `getSystemPromptForSelectedModel` function.

The selection process follows these steps:
1.  A user-provided `customPrompt` for the current session is used if available.
2.  If not, the `defaultSystemPrompt` from the selected model's `AIModelConfig` is used.
3.  If neither is available, a generic prompt is chosen based on the provider (e.g., a specific prompt for OpenAI-compatible models).
4.  Finally, it falls back to the global `SIFT_CHAT_SYSTEM_PROMPT`.

```mermaid
sequenceDiagram
    participant Caller
    participant F as getSystemPromptForSelectedModel
    participant M as AIModelConfig
    participant P as prompts.ts

    Caller->>+F: Call with modelConfig, customPrompt
    F->>F: Check if customPrompt exists and is not empty
    alt customPrompt is valid
        F-->>-Caller: Return customPrompt
    else customPrompt is invalid or missing
        F->>M: Check modelConfig.defaultSystemPrompt
        alt defaultSystemPrompt exists
            F-->>-Caller: Return modelConfig.defaultSystemPrompt
        else no defaultSystemPrompt
            F->>M: Check modelConfig.provider
            alt provider is OpenAI, OpenRouter, or Mistral
                F-->>-Caller: Return generic OpenAI-style prompt
            else
                F->>P: Get SIFT_CHAT_SYSTEM_PROMPT
                P-->>F: Return base prompt
                F-->>-Caller: Return base prompt
            end
        end
    end
```
Sources: [utils/apiHelpers.ts:8-29](), [prompts.ts:4](), [types.ts:36]()

## Report Generation

The final report generation is another extensible process driven by prompts. The `handleExportReport` function in `App.tsx` gathers the entire session transcript and a table of assessed sources. It then populates the `REPORT_GENERATION_PROMPT` template from `prompts.ts` with this data.

A new, dedicated `AgenticApiService` call is made with this populated prompt and the `REPORT_SYSTEM_PROMPT` to generate the final document. This demonstrates that complex, multi-step workflows can be customized by modifying their underlying prompt templates without changing the application code.

Sources: [App.tsx:210-231](), [prompts.ts:11-73]()

## Summary

The SIFT-Toolbox's extensibility is rooted in its configuration-driven design and modular architecture. Developers can:
- **Add new AI models** by simply defining a new `AIModelConfig` object.
- **Integrate new AI providers** by updating the `AIProvider` enum and extending logic in the `AgenticApiService` and helper functions.
- **Customize AI behavior** at multiple levels through a hierarchical system prompt mechanism and by modifying dedicated prompt templates for features like report generation.

This architecture allows the tool to adapt to new AI technologies and user requirements while maintaining a stable core.

---
### Related Pages
- [AI Provider Integration](06_page-ai-integration.md)
