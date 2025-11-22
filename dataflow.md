---
id: page-dataflow
title: "Data Flow & State Management (Zustand)"
order: 5
importance: high
---

<details>
<summary>Relevant source files</summary>
The following files were used as context for generating this wiki page:

- [store.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/store.ts)
- [types.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/types.ts)
- [App.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/App.tsx)
- [utils/apiHelpers.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/utils/apiHelpers.ts)
- [components/ChatMessageItem.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/components/ChatMessageItem.tsx)
</details>

# Data Flow & State Management (Zustand)

This document outlines the architecture of the application's state management, which is centralized using the Zustand library. The Zustand store is the single source of truth for the application's UI state, session data, user configurations, and chat history. It provides a reactive and simplified interface for components to consume and update state, ensuring a consistent and predictable data flow throughout the user's session.

The core of the state management is defined in `store.ts`, which exports a custom hook for components to access state properties and action methods. All data structures managed by the store are formally defined in `types.ts`. The main `App.tsx` component serves as the primary consumer and controller of the store, orchestrating state changes in response to user interactions and API responses.

## Zustand Store Architecture

The application state is encapsulated within a single Zustand store. This store is divided into two main parts: state properties (`AppStateProperties`) and actions (`AppStateActions`). This separation clarifies the store's responsibilities, distinguishing between the data it holds and the functions that can modify that data.

Sources: [store.ts:12-46]()

### State Properties (`AppStateProperties`)

These properties represent the entire state of the application at any given moment. They include everything from the list of chat messages to the user's selected AI model and API keys.

| Property | Type | Description |
| --- | --- | --- |
| `chatMessages` | `ChatMessage[]` | An array holding the entire history of the current chat session. |
| `currentSiftQueryDetails` | `CurrentSiftQueryDetails \| null` | Details about the current SIFT query, including topic and context. |
| `originalQueryForRestart` | `OriginalQueryInfo \| null` | Stores the initial query information to allow for restarting an analysis. |
| `sourceAssessments` | `SourceAssessment[]` | A list of sources that have been assessed for reliability and usefulness. |
| `selectedProviderKey` | `AIProvider` | The currently selected AI provider (e.g., `GOOGLE_GEMINI`, `OPENAI`). |
| `selectedModelId` | `string` | The ID of the specific AI model selected by the user. |
| `modelConfigParams` | `ConfigurableParams` | A key-value object storing the configuration parameters for the selected model. |
| `enableGeminiPreprocessing` | `boolean` | A flag to enable or disable specific preprocessing for Gemini models. |
| `userApiKeys` | `{ [key in AIProvider]?: string }` | An object holding the user's API keys for the various AI providers. |
| `apiKeyValidation` | `ApiKeyValidationStates` | Stores the validation status ('valid', 'invalid', 'pending') for each provider's API key. |
| `customSystemPrompt` | `string` | A custom system prompt provided by the user to override the default. |
| `sessionTopic` | `string` | The main topic or subject for the current SIFT session. |
| `sessionContext` | `string` | Additional context or instructions provided by the user for the session. |
| `sessionFiles` | `UploadedFile[]` | An array of files uploaded by the user for the current session. |
| `sessionUrls` | `string` | A newline-separated string of URLs provided by the user for context. |

Sources: [store.ts:12-18](), [types.ts:178-189]()

### State Actions (`AppStateActions`)

Actions are functions that can be called from components to update the state. They are the only legitimate way to modify the store, ensuring that all state changes are predictable and traceable.

| Action | Description |
| --- | --- |
| `setInitialState` | Initializes the store with a given state, typically used when loading a saved session. |
| `addChatMessage` | Appends a new message to the `chatMessages` array. |
| `updateChatMessage` | Finds a message by its ID and updates its properties (e.g., setting `isLoading` to false). |
| `setChatMessages` | Replaces the entire `chatMessages` array. |
| `setCurrentSiftQueryDetails` | Sets the details for the current SIFT query. |
| `setOriginalQueryForRestart` | Stores the initial query info for a potential session restart. |
| `setSourceAssessments` | Replaces the entire `sourceAssessments` array. |
| `updateSourceAssessments` | Updates the list of source assessments. |
| `setSelectedProviderKey` | Changes the active AI provider. |
| `setSelectedModelId` | Changes the active AI model. |
| `setModelConfigParams` | Updates the configuration parameters for the current model. |
| `setEnableGeminiPreprocessing` | Toggles the Gemini preprocessing flag. |
| `setUserApiKeys` | Updates the stored user API keys. |
| `setApiKeyValidation` | Updates the validation status for API keys. |
| `setCustomSystemPrompt` | Sets a user-defined system prompt. |
| `setSessionTopic` | Updates the session topic. |
| `setSessionContext` | Updates the session context. |
| `setSessionFiles` | Updates the list of uploaded files for the session. |
| `setSessionUrls` | Updates the context URLs. |
| `resetSession` | Resets the session state to its initial values. |

Sources: [store.ts:21-44]()

### Store Class Diagram

The following diagram illustrates the structure of the Zustand store, separating its properties from its methods (actions).

```mermaid
classDiagram
  direction TD
  class ZustandStore {
    <<Zustand>>
    +AppStateProperties
    +AppStateActions
  }

  class AppStateProperties {
    chatMessages: ChatMessage[]
    sourceAssessments: SourceAssessment[]
    selectedProviderKey: AIProvider
    selectedModelId: string
    sessionTopic: string
    sessionContext: string
    sessionFiles: UploadedFile[]
    userApiKeys: object
    ...
  }

  class AppStateActions {
    addChatMessage(message)
    updateChatMessage(id, updates)
    setSourceAssessments(assessments)
    setSelectedProviderKey(provider)
    setSessionTopic(topic)
    resetSession()
    ...
  }

  ZustandStore *-- AppStateProperties
  ZustandStore *-- AppStateActions
```
*This diagram shows the conceptual separation of state properties and actions within the single Zustand store.*
Sources: [store.ts:12-46]()

## Core Data Models

The state managed by Zustand relies on a set of well-defined data structures located in `types.ts`. These types ensure data consistency across the application.

Sources: [types.ts]()

### Key Data Structures

*   **`ChatMessage`**: Represents a single message in the chat interface, sent by either the 'user' or 'ai'. It includes the text content, timestamp, and optional metadata like loading/error states, grounding sources, and uploaded files.
*   **`SourceAssessment`**: Contains a structured assessment of a web source, including its name, URL, a usefulness assessment, notes, and a rating.
*   **`UploadedFile`**: Represents a file uploaded by the user, containing its name, MIME type, size, and base64-encoded data.
*   **`AIModelConfig`**: Defines the configuration for an available AI model, including its ID, provider, supported features (e.g., vision, search), and configurable parameters.

### Entity Relationship Diagram

This diagram shows the relationships between the primary data entities managed by the store. A SIFT session is built around `ChatMessage` objects, which can be associated with `UploadedFile`s and produce `SourceAssessment`s.

```mermaid
erDiagram
    "ChatMessage" {
        string id PK
        string sender
        string text
        date timestamp
        boolean isLoading
        boolean isError
    }
    "UploadedFile" {
        string name PK
        string type
        number size
        string base64Data
    }
    "SourceAssessment" {
        number index PK
        string name
        string url
        string assessment
        string notes
        string rating
    }
    "OriginalQueryInfo" {
        string text
        ReportType reportType
    }

    ChatMessage ||--o{ UploadedFile : "can have"
    ChatMessage ||--o{ OriginalQueryInfo : "originates from"
```
*This diagram illustrates the core data models and their relationships within the application's state.*
Sources: [types.ts:24-60, 75-81, 88-97]()

## End-to-End Data Flow

The following diagrams illustrate the typical data flow for two key application features: starting a new SIFT analysis and exporting a final report.

### SIFT Analysis Request Flow

This sequence shows what happens when a user starts a new session or sends a new message. The `App.tsx` component captures the user input, updates the store to reflect the new message and loading state, invokes the API service, and then updates the store again with the final AI response.

```mermaid
sequenceDiagram
    participant User
    participant App_tsx as "App.tsx UI"
    participant ZustandStore as "Zustand Store"
    participant AgenticApiService as "API Service"
    participant AI_Model as "AI Model"

    User->>+App_tsx: Starts new session / Sends message
    App_tsx->>+ZustandStore: addChatMessage(userMessage)
    App_tsx->>+ZustandStore: addChatMessage(aiLoadingMessage)
    ZustandStore-->>-App_tsx: State updated, UI shows loading
    
    App_tsx->>+AgenticApiService: streamSiftAnalysis(query)
    AgenticApiService->>+AI_Model: Request analysis
    
    loop Streaming Response
        AI_Model-->>AgenticApiService: Stream chunk
        AgenticApiService-->>App_tsx: Yields 'chunk' event
        App_tsx->>ZustandStore: updateChatMessage(aiMessageId, { text: chunk })
    end
    
    AI_Model-->>-AgenticApiService: Final response
    AgenticApiService-->>-App_tsx: Yields 'final' event with fullText & sources
    
    App_tsx->>ZustandStore: updateChatMessage(aiMessageId, { final response })
    App_tsx->>ZustandStore: setSourceAssessments(parsed assessments)
    ZustandStore-->>-App_tsx: Final state updated, UI reflects completion
```
*This diagram details the flow of data from user interaction to API call and final state update for a SIFT analysis.*
Sources: [App.tsx:210-264](), [store.ts:22-24]()

### Report Export Flow

This sequence illustrates the process of generating and downloading a final report. The `App.tsx` component reads the complete chat history and source assessments from the store, formats them into a prompt, sends it to the API for summarization, and then triggers a download of the result.

```mermaid
sequenceDiagram
    participant User
    participant App_tsx as "App.tsx UI"
    participant ZustandStore as "Zustand Store"
    participant AgenticApiService as "API Service"

    User->>+App_tsx: Clicks 'Export Report'
    App_tsx->>App_tsx: setIsLoading(true)
    
    App_tsx->>+ZustandStore: Access chatMessages
    ZustandStore-->>-App_tsx: Return chatMessages
    
    App_tsx->>+ZustandStore: Access sourceAssessments
    ZustandStore-->>-App_tsx: Return sourceAssessments
    
    App_tsx->>App_tsx: Format transcript and assessments table
    App_tsx->>+AgenticApiService: streamSiftAnalysis(reportPrompt)
    
    AgenticApiService-->>-App_tsx: Awaits full report text
    
    App_tsx->>App_tsx: downloadMarkdown(reportText)
    App_tsx->>App_tsx: setIsLoading(false)
    App_tsx-->>-User: File download triggered
```
*This diagram shows how data is retrieved from the store to generate a comprehensive report.*
Sources: [App.tsx:160-209]()

## State Consumption in Components

State from the Zustand store is primarily consumed in the `App.tsx` component, which then passes relevant data down to child components as props. A good example is the `ChatMessageItem.tsx` component.

The `ChatMessageItem` component receives the `message` and `sourceAssessments` objects as props. It does not interact with the store directly. Instead, it uses the props to render the message content. For complex rendering, such as the tabbed view for a `FULL_CHECK` report, it calls helper functions like `parseSiftFullCheckReport` to process the raw message text before rendering. This pattern keeps child components "dumb" and decoupled from the state management logic.

Sources: [components/ChatMessageItem.tsx:75-84](), [utils/apiHelpers.ts:108-110]()

## Summary

The SIFT-Toolbox application employs a centralized state management pattern using Zustand. This architecture provides a single source of truth, making the application's data flow predictable and easier to debug. State is defined by `AppStateProperties`, modified via `AppStateActions`, and built upon a foundation of strict types from `types.ts`. The main `App.tsx` component orchestrates all state interactions, responding to user events and API calls, while child components receive state via props, ensuring a clean, top-down data flow.

---
### Related Pages
- [High-Level Architecture](03_page-architecture.md)
- [Session & Cache Management](09_page-session-cache.md)
