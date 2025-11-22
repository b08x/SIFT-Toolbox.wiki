---
id: page-architecture
title: "High-Level Architecture"
order: 3
importance: high
---

<details>
<summary>Relevant source files</summary>
The following files were used as context for generating this wiki page:

- [App.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/App.tsx)
- [store.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/store.ts)
- [utils/apiHelpers.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/utils/apiHelpers.ts)
- [types.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/types.ts)
- [prompts.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/prompts.ts)
- [components/ChatMessageItem.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/components/ChatMessageItem.tsx)
</details>

# High-Level Architecture

The SIFT-Toolbox is a client-side single-page application (SPA) built with React and TypeScript. It provides an interactive chat interface for users to perform SIFT (Stop, Investigate, Find, Trace) analysis on various topics using different AI models. The architecture is centered around a centralized state management system, a service layer for AI communication, and a component-based UI. The application manages the entire lifecycle of a SIFT session, from initial configuration and query to displaying results, assessing sources, and exporting final reports.

The core of the application is the `App.tsx` component, which orchestrates the user interface and manages application logic. State is managed globally using Zustand, as defined in `store.ts`, ensuring a single source of truth for chat messages, session details, and user settings. Communication with AI backends is abstracted through the `AgenticApiService`, which handles streaming responses and API interactions. The behavior and output structure of the AI are heavily controlled by a set-of-prompts defined in `prompts.ts`.

## Core Components

The application is composed of several key components and services that work together to provide the SIFT analysis functionality. The main `AppInternal` component acts as the orchestrator, managing views, state, and user interactions.

Sources: [App.tsx:64-80]()

```mermaid
graph TD
    subgraph "UI Layer (React Components)"
        AppInternal["AppInternal.tsx"]
        SessionConfig["SessionConfigurationView.tsx"]
        ChatInterface["ChatInterface.tsx"]
        ChatMessageItem["ChatMessageItem.tsx"]
    end

    subgraph "State Management (Zustand)"
        AppStore["useAppStore (store.ts)"]
    end

    subgraph "Service & Utility Layer"
        ApiService["AgenticApiService.ts"]
        ApiHelpers["apiHelpers.ts"]
        Prompts["prompts.ts"]
    end

    AppInternal --> SessionConfig
    AppInternal --> ChatInterface
    ChatInterface --> ChatMessageItem

    AppInternal -- "Dispatches Actions" --> AppStore
    AppStore -- "Provides State" --> AppInternal
    AppStore -- "Provides State" --> ChatInterface
    
    AppInternal -- "Invokes Service" --> ApiService
    ApiService -- "Uses Prompts" --> Prompts
    ApiService -- "Handles API Stream" --> AppInternal
    
    AppInternal -- "Uses Helpers" --> ApiHelpers
    ChatMessageItem -- "Uses Helpers" --> ApiHelpers
```
The diagram above illustrates the primary architectural components. The UI components react to changes in the central Zustand store and dispatch actions to it. The `AppInternal` component handles business logic, such as initiating API calls through the `AgenticApiService`, which in turn uses predefined prompts to structure AI requests.

Sources: [App.tsx](), [store.ts](), [utils/apiHelpers.ts]()

### Component Breakdown

| Component/Module | Description | Source File |
| :--- | :--- | :--- |
| `App.tsx` | The main application component. Manages view state (`config` vs `chat`), orchestrates user actions like starting sessions and exporting reports, and handles the AI service stream. | `App.tsx` |
| `store.ts` | Defines the global application state using Zustand. It includes state properties like chat messages, source assessments, and selected AI model, along with actions to modify them. | `store.ts` |
| `types.ts` | Contains all TypeScript type and interface definitions for the application, such as `ChatMessage`, `SourceAssessment`, and `AIModelConfig`, ensuring type safety. | `types.ts` |
| `utils/apiHelpers.ts` | Provides utility functions for processing AI-generated markdown, such as parsing SIFT reports (`parseSiftFullCheckReport`) and extracting source assessments (`parseSourceAssessmentsFromMarkdown`). | `utils/apiHelpers.ts` |
| `prompts.ts` | A crucial module containing the detailed system and user prompts that instruct the AI on how to perform SIFT analysis and structure its responses, including the `SIFT_CHAT_SYSTEM_PROMPT` and `REPORT_GENERATION_PROMPT`. | `prompts.ts` |
| `components/ChatMessageItem.tsx` | A React component responsible for rendering a single chat message. It handles the display of markdown content, grounding sources, and metadata. It also uses `parseSiftFullCheckReport` for initial SIFT reports. | `components/ChatMessageItem.tsx` |

## State Management

The application employs Zustand for global state management, providing a reactive and centralized store. This avoids prop-drilling and simplifies state synchronization across components. The store is defined in `store.ts` and encapsulates all critical application data.

Sources: [store.ts:1-105]()

### Key State Properties

The `AppStateProperties` interface defines the shape of the global state.

| Property | Type | Description |
| :--- | :--- | :--- |
| `chatMessages` | `ChatMessage[]` | An array holding the entire conversation history. |
| `sourceAssessments` | `SourceAssessment[]` | A list of sources that have been assessed for reliability and usefulness. |
| `sessionTopic` | `string` | The user-defined topic for the current SIFT session. |
| `selectedProviderKey` | `AIProvider` | The currently selected AI provider (e.g., `GOOGLE_GEMINI`). |
| `selectedModelId` | `string` | The ID of the specific AI model being used. |
| `modelConfigParams` | `ConfigurableParams` | A key-value object storing parameters for the selected model, like temperature. |
| `userApiKeys` | `{ [key in AIProvider]?: string }` | Stores the user-provided API keys for different AI providers. |

Sources: [store.ts:15-21](), [types.ts:104-114]()

The store is initialized with default values, including the first available Gemini model from the configuration. Actions like `addChatMessage` and `updateChatMessage` are used to immutably update the state, triggering re-renders in components that subscribe to the store.

Sources: [store.ts:63-70]()

## Data Flow and Logic

The application's logic is event-driven, primarily initiated by user interactions in the UI. Key data flows include starting a new session and generating a final report.

### Starting a SIFT Session

The process begins on the configuration screen where the user inputs a topic and context. Clicking the "Start Session" button triggers the `handleStartSession` function.

```mermaid
sequenceDiagram
    participant User
    participant SessionConfigView as SessionConfigurationView
    participant App as App.tsx
    participant Store as useAppStore
    participant ApiService as AgenticApiService

    User->>+SessionConfigView: Fills session details & clicks "Start"
    SessionConfigView->>+App: Calls handleStartSession()
    App->>Store: Reads sessionTopic, sessionContext, etc.
    App->>App: Creates initial user message
    App->>Store: addChatMessage(userMessage)
    App->>Store: addChatMessage(aiLoadingMessage)
    App->>+ApiService: streamSiftAnalysis(query)
    ApiService-->>-App: Returns async stream
    loop For each event in stream
        App->>App: Processes 'chunk', 'sources', or 'final' event
        App->>Store: updateChatMessage(aiMessageId, { text: newText })
    end
    App->>Store: updateChatMessage(aiMessageId, { isLoading: false, ...finalData })
    App-->>-User: Displays initial SIFT report
```
This flow demonstrates how a user action propagates through the system. `handleStartSession` orchestrates the creation of messages, updates the state to reflect loading, and invokes the `AgenticApiService` to fetch the AI's analysis. The response is streamed back and progressively updates the UI.

Sources: [App.tsx:288-322]()

### Generating a Final Report

The report generation feature synthesizes the entire chat session into a formal document. The user initiates this from the UI, triggering the `handleExportReport` function.

```mermaid
sequenceDiagram
    participant User
    participant App as App.tsx
    participant Store as useAppStore
    participant Prompts as prompts.ts
    participant ApiService as AgenticApiService
    participant Downloader as download.ts

    User->>+App: Clicks "Export Report"
    App->>App: Sets isGeneratingReport(true)
    App->>Store: Reads chatMessages & sourceAssessments
    App->>App: Compiles transcript & source table
    App->>Prompts: Gets REPORT_GENERATION_PROMPT
    App->>App: Injects transcript into prompt
    App->>+ApiService: streamSiftAnalysis(reportPrompt)
    ApiService-->>-App: Returns async stream of report text
    loop For each event in stream
        App->>App: Accumulates reportText
    end
    App->>Downloader: downloadMarkdown(fullReportMarkdown)
    Downloader-->>-User: Browser download is triggered
```

This process involves:
1.  Consolidating all `chatMessages` from the store into a single `transcript` string.
2.  Formatting the `sourceAssessments` from the store into a Markdown table.
3.  Injecting the transcript and source table into the `REPORT_GENERATION_PROMPT`.
4.  Sending this comprehensive prompt to the AI via `AgenticApiService` with a low temperature (`0.2`) for deterministic output.
5.  Streaming the response and, upon completion, triggering a file download of the final Markdown report.

Sources: [App.tsx:220-255](), [prompts.ts:7-86]()

## Data Models

The application relies on a set of well-defined TypeScript interfaces to model its data structures, ensuring consistency and type safety. These are primarily located in `types.ts`.

```mermaid
erDiagram
    ChatMessage {
        string id PK
        string sender
        string text
        Date timestamp
        boolean isLoading
        boolean isError
    }

    OriginalQueryInfo {
        string text
        ReportType reportType
    }

    UploadedFile {
        string name PK
        string type
        int size
        string base64Data
    }

    SourceAssessment {
        int index PK
        string name
        string url
        string assessment
        string notes
        string rating
    }

    GroundingChunk {
        string uri
        string title
    }

    ChatMessage ||--o{ GroundingChunk : "has"
    ChatMessage ||--o{ UploadedFile : "has"
    ChatMessage ||--o| OriginalQueryInfo : "relates to"
```
The central data model is `ChatMessage`, which represents a single turn in the conversation. It can contain `groundingSources` (references used by the AI), `uploadedFiles`, and details about the `originalQuery` that initiated an AI response. The `SourceAssessment` model is used to store user-verified information about the reliability of sources encountered during the investigation.

Sources: [types.ts:31-71, 80-92]()

## AI Prompting Strategy

The application's ability to perform structured SIFT analysis is not inherent to the AI models themselves but is guided by a comprehensive set of system prompts defined in `prompts.ts`. These prompts instruct the AI on its persona, methodology, and required output format.

-   **`SIFT_CHAT_SYSTEM_PROMPT`**: A general-purpose prompt that sets the AI's role as a "SIFT methodology assistant." It provides a baseline instruction set for conversational fact-checking and ensures outputs like tables are in Markdown format.
    Sources: [utils/apiHelpers.ts:22-24](), [prompts.ts:101-107]()
-   **`SIFT_FULL_CHECK_PROMPT`**: A more detailed prompt used for the initial, comprehensive analysis. It instructs the AI to be "meticulous and self-critical" and explicitly forbids it from generating programming code.
    Sources: [prompts.ts:114-117]()
-   **`REPORT_GENERATION_PROMPT`**: A highly structured prompt used exclusively for the final report generation. It defines a precise 10-section structure that the AI must follow, including "Overarching Claim Analysis," "Verified Facts," and "Errors and Corrections." This prompt is dynamically populated with the full session transcript and source assessment table before being sent to the AI.
    Sources: [prompts.ts:7-86](), [App.tsx:243]()

This prompt-driven architecture allows for flexible and consistent control over the AI's behavior, ensuring that the application can produce reliable and well-formatted SIFT analysis reports.

## Summary

The SIFT-Toolbox architecture is a modern, robust implementation of a specialized AI chat application. By leveraging a React-based frontend, centralized Zustand state management, and a well-defined service layer, it provides a seamless user experience. The core innovation lies in its sophisticated prompt engineering, which transforms general-purpose large language models into specialized SIFT analysts. The clear separation of concerns between UI, state, services, and prompts makes the system maintainable and extensible.

---
### Related Pages
- [Data Flow & State Management (Zustand)](05_page-dataflow.md)
- [AI Provider Integration](06_page-ai-integration.md)
