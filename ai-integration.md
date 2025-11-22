---
id: page-ai-integration
title: "AI Provider Integration"
order: 6
importance: high
---

<details>
<summary>Relevant source files</summary>
The following files were used as context for generating this wiki page:

- [services/agenticApiService.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/services/agenticApiService.ts)
- [types.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/types.ts)
- [utils/apiHelpers.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/utils/apiHelpers.ts)
- [prompts.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/prompts.ts)
- [App.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/App.tsx)
- [store.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/store.ts)
- [components/ChatMessageItem.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/components/ChatMessageItem.tsx)
</details>

# AI Provider Integration

The AI Provider Integration system is a core module within the SIFT-Toolbox designed to abstract the complexities of interacting with various third-party Large Language Models (LLMs). Its primary purpose is to provide a unified interface for sending SIFT analysis requests and streaming responses, regardless of the underlying AI provider (e.g., Google Gemini, OpenAI, OpenRouter, Mistral). This allows the application to seamlessly switch between different models and providers without altering the core application logic.

This system manages API client initialization, prompt construction, chat history truncation, and response streaming. It handles different data formats required by each provider, ensuring that requests are properly formatted and that responses are standardized into a consistent stream of events for the user interface to consume.

## Core Components and Data Structures

The integration is built upon a set of well-defined data structures that model the providers, their configurations, and the communication payloads. These types ensure consistency throughout the application.

Sources: [types.ts]()

### AIProvider Enum

The `AIProvider` enum is a fundamental component that defines the supported AI service providers. This allows the application to manage provider-specific logic and API keys.

```typescript
export enum AIProvider {
  GOOGLE_GEMINI = 'GOOGLE_GEMINI',
  OPENAI = 'OPENAI',
  OPENROUTER = 'OPENROUTER',
  MISTRAL = 'MISTRAL',
}
```
Sources: [types.ts:143-149]()

### AIModelConfig Interface

Each supported model is defined by the `AIModelConfig` interface. This structure holds all the necessary metadata for a model, including its ID, provider, configurable parameters, and capabilities like vision or Google Search support.

| Property              | Type                 | Description                                                               |
| --------------------- | -------------------- | ------------------------------------------------------------------------- |
| `id`                  | `string`             | The unique identifier for the model (e.g., 'gemini-1.5-pro-latest').      |
| `name`                | `string`             | The user-friendly display name for the model.                             |
| `provider`            | `AIProvider`         | The provider this model belongs to, from the `AIProvider` enum.           |
| `parameters`          | `ModelParameter[]`   | An array of configurable parameters for the model (e.g., temperature).    |
| `supportsGoogleSearch`| `boolean?`           | Indicates if the model supports the Google Search grounding tool.         |
| `supportsVision`      | `boolean?`           | Indicates if the model can process image inputs.                          |
| `supportsUrlContext`  | `boolean?`           | Indicates if the model supports a URL context tool.                       |
| `supportsThinking`    | `boolean?`           | Indicates if the model uses `<think>` tags in its reasoning process.      |
| `defaultSystemPrompt` | `string?`            | A custom default system prompt for this specific model.                   |

Sources: [types.ts:34-44]()

### Data Structure Relationships

The core data structures are interconnected to form the foundation of the AI integration system. `AIProvider` categorizes each `AIModelConfig`, which in turn defines the model used to generate a `ChatMessage`.

```mermaid
graph TD
    subgraph "State Management (store.ts)"
        AppState(AppState)
        AppState -- "selectedProviderKey" --> AIProvider
        AppState -- "selectedModelId" --> AIModelConfig
        AppState -- "chatMessages" --> ChatMessage
    end

    subgraph "Type Definitions (types.ts)"
        AIProvider(AIProvider Enum)
        AIModelConfig(AIModelConfig Interface)
        ChatMessage(ChatMessage Interface)
    end

    AIModelConfig -- "provider" --> AIProvider
    ChatMessage -- "modelId?" --> AIModelConfig
```
Sources: [types.ts](), [store.ts]()

## AgenticApiService

The `AgenticApiService` class is the central orchestrator for all interactions with the AI models. It encapsulates the logic for selecting the correct provider, initializing the corresponding API client, constructing the request payload, and managing the response stream.

Sources: [services/agenticApiService.ts]()

### Initialization

An instance of `AgenticApiService` is created with the currently selected provider, model ID, user API keys, and the list of available models. The constructor determines which API client (e.g., `GoogleGenAI`, `OpenAI`) to initialize based on the provider.

```typescript
// services/agenticApiService.ts:25-42
constructor(
    provider: AIProvider,
    modelId: string,
    private userApiKeys: { [key in AIProvider]?: string },
    private enableGeminiPreprocessing: boolean,
    availableModels: AIModelConfig[], // Now requires the dynamic list
) {
    this.provider = provider;
    const modelConfig = availableModels.find(m => m.id === modelId && m.provider === provider);
    if (!modelConfig) {
        // Fallback to initial config if not found in dynamic list (e.g., during initialization)
        const fallbackModel = INITIAL_MODELS_CONFIG.find(m => m.id === modelId && m.provider === provider);
        if (!fallbackModel) {
            throw new Error(`Model configuration for ${modelId} with provider ${provider} not found.`);
        }
        this.modelConfig = fallbackModel;
    } else {
        this.modelConfig = modelConfig;
    }
    this.initializeClients();
}
```
Sources: [services/agenticApiService.ts:25-42]()

### SIFT Analysis Streaming

The primary method of the service is `streamSiftAnalysis`. This asynchronous generator function handles the entire lifecycle of an AI request, from prompt construction to streaming back results. It yields `StreamEvent` objects, which can be of type `status`, `chunk`, `sources`, `error`, or `final`.

The overall flow for a streaming request is visualized below.

```mermaid
sequenceDiagram
    participant App as "App.tsx Component"
    participant Service as "AgenticApiService"
    participant Helpers as "apiHelpers.ts"
    participant ProviderSDK as "AI Provider SDK"

    App->>+Service: streamSiftAnalysis(params)
    Service->>Helpers: getSystemPromptForSelectedModel(...)
    Helpers-->>Service: systemPrompt
    Service->>Helpers: getTruncatedHistoryForApi(...)
    Helpers-->>Service: truncatedHistory
    Service->>Service: constructFullPrompt(...)
    Service->>+ProviderSDK: streamText({ model, system, messages })
    
    loop Streaming Response
        ProviderSDK-->>Service: Yields text chunk
        Service->>App: Yields { type: 'chunk', text: ... }
    end

    ProviderSDK-->>-Service: Final response with metadata
    Service->>App: Yields { type: 'final', fullText: ... }
    Service-->>-App: Stream completes
```
This diagram illustrates how the `App.tsx` component initiates a request, the `AgenticApiService` uses helper functions to prepare the prompt and history, calls the underlying AI provider's SDK, and streams back events as they are received.

Sources: [services/agenticApiService.ts:72-84](), [App.tsx:210-217](), [utils/apiHelpers.ts:32-68]()

## Prompt and History Management

Properly constructing the prompt and managing the conversation history are critical for getting accurate and relevant responses from the AI. The `utils/apiHelpers.ts` file contains key functions for these tasks.

### System Prompt Selection

The `getSystemPromptForSelectedModel` function determines the appropriate system prompt to use for a given request. It follows a clear priority order:
1.  A user-provided custom prompt.
2.  A model-specific default prompt from `AIModelConfig`.
3.  A generic, provider-specific prompt.
4.  The global `SIFT_CHAT_SYSTEM_PROMPT`.

```mermaid
graph TD
    A[Start: Get System Prompt] --> B{Custom Prompt Provided?};
    B -- Yes --> C[Use Custom Prompt];
    B -- No --> D{Model has Default Prompt?};
    D -- Yes --> E[Use Model's Default Prompt];
    D -- No --> F{Is Provider OpenAI, OpenRouter, or Mistral?};
    F -- Yes --> G[Use Generic SIFT Prompt for Provider];
    F -- No --> H[Use Global SIFT_CHAT_SYSTEM_PROMPT];
    C --> Z[End];
    E --> Z[End];
    G --> Z[End];
    H --> Z[End];
```
This logic ensures flexibility while maintaining a sensible default behavior.

Sources: [utils/apiHelpers.ts:7-29](), [prompts.ts:4-10]()

### Chat History Truncation

To manage context window limitations and API costs, the `getTruncatedHistoryForApi` function truncates the chat history. It always preserves the initial user query and the first AI-generated SIFT report. It then includes the `MAX_RECENT_TURNS` (currently 5) pairs of user/AI messages from the end of the conversation. This strategy ensures that the most critical context (the beginning) and the most recent context are sent with each new request.

Sources: [utils/apiHelpers.ts:32-68]()

## Report Generation and Parsing

A key feature is the ability to generate a comprehensive SIFT report and parse the AI's Markdown output into a structured format for display.

### Final Report Generation

The final report generation is triggered from `App.tsx`. It constructs a special prompt using the `REPORT_GENERATION_PROMPT` template, which is populated with the entire session transcript and a table of source assessments. This prompt is then sent to the `AgenticApiService` to be synthesized by the AI into a final report document.

Sources: [App.tsx:143-152](), [prompts.ts:16-77]()

### Markdown Report Parsing

Initial SIFT reports generated by the AI are formatted in Markdown. The `parseSiftFullCheckReport` function in `utils/apiHelpers.ts` is responsible for parsing this raw text into an array of `ParsedReportSection` objects. It uses a series of regular expressions to identify section headers (e.g., `## ✅ Verified Facts`) and their content.

The parser also contains logic to identify and filter out "junk" sections, such as hallucinated code blocks or malformed tables, using a predefined list of `JUNK_CODE_PATTERNS`. The "Assessment of Source Reliability" section is also filtered out, as it is handled separately in the UI sidebar.

```mermaid
graph TD
    A[Raw Markdown from AI] --> B{parseSiftFullCheckReport};
    B --> C[Normalize Line Endings];
    C --> D[Extract Preamble];
    D --> E[Split Text by Section Headers using Regex];
    E --> F[Iterate Through Parts];
    F --> G{For each part, extract title and content};
    G --> H[Create ParsedReportSection Object];
    H --> I[Filter out Junk Sections];
    I --> J[Filter out Source Reliability Section];
    J --> K[Return Array of ParsedReportSection];
    K --> L[Rendered as TabbedReport in UI];
```
This process transforms the unstructured text output from the LLM into a structured format that can be rendered as interactive tabs in the UI.

Sources: [utils/apiHelpers.ts:98-193](), [components/ChatMessageItem.tsx:50-55]()

## Conclusion

The AI Provider Integration system in SIFT-Toolbox is a well-architected, modular system that effectively decouples the main application from the specifics of any single AI provider. Through the central `AgenticApiService`, a clear set of data structures in `types.ts`, and intelligent helper functions for prompt and report management, the application can flexibly leverage multiple powerful LLMs. This design ensures maintainability and makes it straightforward to add support for new AI providers or models in the future.

---
### Related Pages
- [High-Level Architecture](03_page-architecture.md)
- [Prompt Engineering](07_page-prompts.md)
- [Extensibility Guide](10_page-customization.md)
