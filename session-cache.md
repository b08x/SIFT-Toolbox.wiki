---
id: page-session-cache
title: "Session & Cache Management"
order: 9
importance: medium
---

<details>
<summary>Relevant source files</summary>
The following files were used as context for generating this wiki page:

- [App.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/App.tsx)
- [utils/sessionManager.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/utils/sessionManager.ts)
- [utils/cache.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/utils/cache.ts)
- [store.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/store.ts)
- [types.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/types.ts)
</details>

# Session & Cache Management

## Introduction

Session and Cache Management are critical systems within the SIFT-Toolbox application, designed to provide a persistent and performant user experience. The session management system ensures that a user's entire workspace—including chat history, model configurations, API keys, and source assessments—can be saved and restored across browser sessions. This is achieved by leveraging browser local storage.

Complementing this is a sophisticated caching layer that stores the results of initial SIFT analysis reports. By generating a unique key based on the query parameters, the system can retrieve previously generated reports from a local cache, avoiding redundant and costly API calls to the language model. This significantly speeds up repetitive analysis tasks and reduces operational costs. The entire state is managed centrally through a Zustand store, providing a single source of truth for the application.

Sources: [App.tsx:208-232](), [utils/sessionManager.ts](), [utils/cache.ts]()

## Session State Management

The application's state is managed centrally using Zustand, a small, fast, and scalable state-management solution. The store is responsible for holding all session-related data, which is then persisted to local storage.

Sources: [store.ts](), [types.ts:205-218]()

### State Structure

The core state is defined by the `AppStateProperties` interface, which extends `SavedSessionState`. This structure encapsulates all the data required to fully restore a user's session.

| Property                    | Type                            | Description                                                                                             |
| --------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `chatMessages`              | `ChatMessage[]`                 | An array containing the entire conversation history.                                                    |
| `currentSiftQueryDetails`   | `CurrentSiftQueryDetails \| null` | Details of the currently active SIFT query.                                                             |
| `originalQueryForRestart`   | `OriginalQueryInfo \| null`       | The initial query information, saved to allow for restarting the analysis.                              |
| `sourceAssessments`         | `SourceAssessment[]`            | A list of sources that have been assessed for reliability and usefulness.                               |
| `selectedProviderKey`       | `AIProvider`                    | The currently selected AI provider (e.g., `GOOGLE_GEMINI`).                                             |
| `selectedModelId`           | `string`                        | The ID of the currently selected AI model.                                                              |
| `modelConfigParams`         | `ConfigurableParams`            | A key-value object of parameters for the selected model (e.g., temperature).                            |
| `userApiKeys`               | `{ [key in AIProvider]?: string }` | An object storing the user's API keys for different providers.                                          |
| `sessionTopic`              | `string`                        | The main topic or subject of the SIFT session, set on the configuration screen.                         |
| `sessionContext`            | `string`                        | Additional context or instructions provided by the user for the session.                                |
| `sessionFiles`              | `UploadedFile[]`                | An array of files uploaded by the user for analysis.                                                    |
| `sessionUrls`               | `string`                        | A newline-separated string of URLs provided for context.                                                |

Sources: [store.ts:13-19](), [types.ts:205-218]()

### Data Structure Relationships

The following diagram illustrates the relationships between the main data structures involved in session state.

```mermaid
erDiagram
    SavedSessionState {
        ChatMessage[] chatMessages
        CurrentSiftQueryDetails currentSiftQueryDetails
        OriginalQueryInfo originalQueryForRestart
        SourceAssessment[] sourceAssessments
        AIProvider selectedProviderKey
        string selectedModelId
        ConfigurableParams modelConfigParams
        object userApiKeys
    }

    ChatMessage {
        string id
        string sender
        string text
        Date timestamp
        OriginalQueryInfo originalQuery
    }

    OriginalQueryInfo {
        string text
        ReportType reportType
        UploadedFile[] files
        string[] urls
    }

    SourceAssessment {
        number index
        string name
        string url
        string assessment
        string notes
        string rating
    }

    SavedSessionState ||--|{ ChatMessage : "contains"
    ChatMessage ||--o{ OriginalQueryInfo : "references"
    SavedSessionState ||--o{ CurrentSiftQueryDetails : "holds"
    SavedSessionState ||--o{ OriginalQueryInfo : "holds for restart"
    SavedSessionState ||--|{ SourceAssessment : "contains"
```

Sources: [types.ts]()

## Session Persistence

Session data is persisted to the browser's `localStorage` to allow users to close and reopen the application without losing their work. This is handled by the `sessionManager.ts` utility.

Sources: [utils/sessionManager.ts]()

### Saving a Session

The `saveSessionState` function is responsible for serializing the current state from the Zustand store and writing it to `localStorage` under the key `sift-session-state`.

```mermaid
sequenceDiagram
    participant User
    participant App as App.tsx
    participant Store as store.ts
    participant Manager as sessionManager.ts
    participant Browser as LocalStorage

    User->>App: Interacts with UI (e.g., sends message)
    App->>Store: Updates state
    Note over App,Store: A side effect (e.g., useEffect) triggers save
    App->>Manager: saveSessionState(store.getState())
    Manager->>Store: Reads current state
    Manager->>Browser: localStorage.setItem("sift-session-state", serializedState)
    Browser-->>Manager: Acknowledges save
    Manager-->>App: Returns
```
This flow ensures that the application state is consistently backed up. The save operation is typically triggered by changes in the application state.

Sources: [utils/sessionManager.ts:6-12](), [App.tsx]()

### Loading a Session

Conversely, `loadSessionState` retrieves the serialized state from `localStorage`, parses it, and rehydrates the Zustand store when the application first loads. This restores the user's previous session.

Sources: [utils/sessionManager.ts:14-25]()

## Report Caching

To optimize performance and reduce API costs, the application implements a caching mechanism for the initial SIFT report generated for a query. If the same query is made again, the cached report is served instantly.

Sources: [utils/cache.ts](), [App.tsx:220-232]()

### Caching Logic Flow

When a user starts a new session, the application first checks if a valid cached report exists for the given inputs before making a new API call.

```mermaid
graph TD
    A[Start SIFT Session] --> B{Generate Cache Key};
    B --> C{Check Local Cache for Key};
    C --> D{Cache Hit?};
    D -- Yes --> E[Load Report from Cache];
    D -- No --> F[Call AgenticApiService];
    F --> G[Receive AI Report];
    G --> H{Cache the New Report};
    H --> I[Display Report];
    E --> I;
```
This diagram illustrates the decision-making process within the `handleStartSession` function.

Sources: [App.tsx:220-232]()

### Cache Key Generation

A unique and deterministic cache key is essential for the integrity of the cache. The `generateCacheKey` function creates a SHA-256 hash from a `CacheableQueryDetails` object. This object includes all inputs that could alter the AI's response, ensuring that only identical queries result in a cache hit.

The `CacheableQueryDetails` structure includes:

| Field               | Type                                           | Description                                                               |
| ------------------- | ---------------------------------------------- | ------------------------------------------------------------------------- |
| `text`              | `string`                                       | The user's initial prompt text.                                           |
| `files`             | `Array<{ base64Data: string; name: string }>`  | An array of uploaded files, including their content and names.            |
| `reportType`        | `ReportType`                                   | The type of report requested (e.g., `FULL_CHECK`).                        |
| `provider`          | `AIProvider`                                   | The AI provider used for the query.                                       |
| `modelId`           | `string`                                       | The specific model ID used.                                               |
| `modelConfigParams` | `ConfigurableParams`                           | All model parameters, such as temperature.                                |
| `siftPromptVersion` | `string`                                       | A version string for the system prompts to invalidate the cache if they change. |

Sources: [utils/cache.ts:16-31](), [types.ts:241-250]()

### Cached Data Structure

The data stored in the cache is defined by the `CachedSiftReport` interface.

| Field                     | Type                  | Description                                            |
| ------------------------- | --------------------- | ------------------------------------------------------ |
| `text`                    | `string`              | The full Markdown text of the generated report.        |
| `groundingSources`        | `GroundingChunk[]`    | Optional array of sources used by the model to ground its response. |
| `modelId`                 | `string`              | The ID of the model that generated the report.         |
| `originalQueryReportType` | `ReportType`          | The report type of the original query.                 |
| `cachedAt`                | `number`              | A timestamp indicating when the item was cached.       |

Sources: [types.ts:252-258]()

When a cached report is loaded, the application also parses the source assessments from the report's Markdown text to populate the source list in the UI.

Sources: [App.tsx:230-231]()

---
### Related Pages
- [Data Flow & State Management (Zustand)](05_page-dataflow.md)
