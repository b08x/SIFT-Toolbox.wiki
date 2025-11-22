# SIFT-Toolbox Wiki

## Documentation Order

1. [Home: Project Goals & SIFT Methodology](Home.md)
2. [Getting Started & Setup](Setup.md)
3. [High-Level Architecture](Architecture.md)
4. [Core UI Components Overview](UI-Components.md)
5. [Data Flow & State Management (Zustand)](Dataflow.md)
6. [AI Provider Integration](AI-Integration.md)
7. [Prompt Engineering](Prompts.md)
8. [Report Generation & Parsing](Report-Generation.md)
9. [Session & Cache Management](Session-Cache.md)
10. [Extensibility Guide](Customization.md)

<details>
<summary>Relevant source files</summary>
The following files were used as context for generating this wiki page:

- [components/LandingPage.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/components/LandingPage.tsx)
- [prompts.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/prompts.ts)
- [utils/apiHelpers.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/utils/apiHelpers.ts)
- [components/ChatMessageItem.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/components/ChatMessageItem.tsx)
- [App.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/App.tsx)

</details>

---

# Home: Project Goals & SIFT Methodology

## Introduction

The SIFT Toolbox is a software project designed to leverage Language Models for the purpose of compiling and analyzing information for modern fact-checking. It provides a structured framework based on the SIFT methodology to assist users in critically evaluating claims, understanding context, and analyzing information. The system is built to handle various types of analysis requests, process them through an AI backend, and present the findings in a structured, well-cited, and easily digestible report format within a chat interface.

Sources: [components/LandingPage.tsx:40-42](), [utils/apiHelpers.ts:24-25]()

## The SIFT Methodology

The core of the toolbox is the SIFT methodology, which provides a four-step process for information analysis. This framework guides the user and the AI assistant through a structured investigation.

Sources: [components/LandingPage.tsx:21-36]()

| Step | Title | Description |
| :--- | :--- | :--- |
| **S** | **Stop** | Encourages the user to pause and reflect before accepting a claim at face value. |
| **I** | **Investigate** | Involves scrutinizing the source of the information to understand its credibility and potential biases. |
| **F** | **Find** | Focuses on finding better or alternative coverage of the topic from multiple reliable sources. |
| **T** | **Trace** | Involves tracing claims, quotes, and media back to their original context to check for misrepresentation. |

## System Architecture & Data Flow

The application orchestrates a SIFT analysis session by capturing user input, interacting with an AI service, processing the AI-generated markdown, and rendering it in the user interface.

### SIFT Session Initiation Flow

The following diagram illustrates the sequence of events when a user starts a new SIFT session.

```mermaid
sequenceDiagram
    participant User
    participant App as Application UI
    participant AgenticApiService as AI Service
    participant AI as Language Model

    User->>+App: Enters Topic & Context, Starts Session
    App->>App: Creates initial user message
    App->>+AgenticApiService: streamSiftAnalysis(query)
    AgenticApiService->>+AI: Sends formatted prompt
    AI-->>-AgenticApiService: Streams Markdown response
    AgenticApiService-->>-App: Relays stream events (chunks, final)
    App->>App: Parses and renders SIFT report
    App-->>-User: Displays structured report
```

This flow is initiated in the `handleStartSession` function, which packages the user's topic and context into an initial query. The `AgenticApiService` is responsible for communicating with the selected AI model, streaming the response back to the main application component, which then updates the chat history.

Sources: [App.tsx:219-246](), [App.tsx:165-172]()

## SIFT Report Types

The toolbox can generate several types of structured reports, each tailored to a specific analytical need. The type of report is determined by the system prompt sent to the language model.

| Report Type | Constant Name | Purpose |
| :--- | :--- | :--- |
| **Full Check** | `SIFT_FULL_CHECK_PROMPT` | A meticulous, multi-part report for fact-checking claims about events, images, or artifacts. It includes sections for verified facts, errors, source assessment, and a revised summary. |
| **Context Report** | `SIFT_CONTEXT_REPORT_PROMPT` | A comprehensive summary analyzing a subject or photo, providing core context, misconceptions, provenance, and discourse analysis. |
| **Community Note** | `SIFT_COMMUNITY_NOTE_PROMPT` | A very short, concise response (under 700 characters) designed to provide essential context for an artifact, similar to Twitter/X Community Notes. |
| **Deep Background** | `SIFT_DEEP_BACKGROUND_PROMPT` | A comprehensive assessment that analyzes claims, verifies facts, identifies errors, and assesses source reliability for historical or current events. |
| **Bias Focus** | `SIFT_BIAS_FOCUS_PROMPT` | A specialized analysis that focuses on identifying potential biases, framing effects, loaded language, and rhetorical strategies. |
| **Misinformation Focus** | `SIFT_MISINFORMATION_FOCUS_PROMPT` | A specialized analysis focused on uncovering common misinformation and disinformation tactics like logical fallacies and emotional appeals. |

Sources: [prompts.ts:63-352]()

## SIFT Report Processing and Rendering

Once a language model generates a SIFT report in Markdown, the application must parse it into a structured format for interactive display, particularly for the `FULL_CHECK` report type.

### Report Parsing Logic

The `parseSiftFullCheckReport` function is responsible for deconstructing the raw Markdown text from the AI into distinct, titled sections. This process is crucial for rendering the report in a tabbed interface.

```mermaid
graph TD
    A[Raw Markdown Text] --> B{Normalize Line Endings}
    B --> C{Extract Preamble}
    C --> D{Split Text by Section Headers}
    D --> E{For each Part}
    E --> F{"Match Header (## ✅ Title)"}
    F --> G{Infer Title if Blank}
    G --> H{Filter Junk Code Patterns}
    H --> I{Filter Source Reliability Section}
    I --> J["ParsedReportSection[] Array"]graph TD
    A[Raw Markdown Text] --> B{Normalize Line Endings};
    B --> C{Extract Preamble};
    C --> D{Split Text by Section Headers};
    D --> E{For each Part};
    E --> F{Match Header (## ✅ Title)};
    F --> G{Infer Title if Blank};
    G --> H{Filter Junk Code Patterns};
    H --> I{Filter Source Reliability Section};
    I --> J[ParsedReportSection[] Array];

```

This parsing pipeline ensures that the AI's output is cleaned and structured correctly. It specifically filters out hallucinated code blocks and removes the "Assessment of Source Reliability" section, which is handled separately in the UI's sidebar.

Sources: [utils/apiHelpers.ts:107-195]()

### UI Rendering

The parsed sections are then passed to the `TabbedReport` component, which is rendered within a `ChatMessageItem`. This component is responsible for displaying the different parts of the SIFT report in a user-friendly, tabbed view. If a report is not a `FULL_CHECK` report, or if parsing fails, it is rendered as standard Markdown content.

```typescript
// components/ChatMessageItem.tsx:112-117
const renderContent = (): React.ReactElement | null => {
    if (isInitialSIFTReport && originalQueryReportType === ReportType.FULL_CHECK && !isLoading && !isError) {
      const parsedSections = parseSiftFullCheckReport(text);
      if (parsedSections.length > 0) {
        return <TabbedReport sections={parsedSections} reasoning={message.reasoning} />;
      }
    }
```

Sources: [components/ChatMessageItem.tsx:112-117]()

## Report Generation and Export

The application includes a feature to synthesize an entire chat session into a single, comprehensive report document.

### Final Report Generation

The `REPORT_GENERATION_PROMPT` is a system prompt that instructs the AI to act as a senior analyst. It takes the entire chat transcript and a table of source assessments to generate a final, polished report. This report consolidates all findings from the session into a formal document with a strict 10-section structure.

**Report Structure:**

1. Overarching Claim Analysis
2. ✅ Verified Facts
3. ⚠️ Errors and Corrections
4. 📌 Potential Leads
5. 🛠️ Methodological Notes
6. ❓ Unresolved Questions
7. 🔴 Assessment of Source Usefulness
8. 📜 Revised Summary (Corrected & Contextualized)
9. 🧭 Notes on the Information Environment
10. 💡 Tip Suggestion

This process is triggered by the user and uses the `AgenticApiService` to stream the final report, which can then be downloaded.

Sources: [prompts.ts:10-91](), [App.tsx:125-133]()

### Export Functionality

Users can export individual SIFT reports as Markdown files. The `handleExport` function in `ChatMessageItem` constructs the file content by prepending a metadata header to the original report text.

The metadata header includes:

- Generation date
- Report Type
- Model Used
- A note if the report was loaded from cache
- A list of grounding sources

```typescript
// components/ChatMessageItem.tsx:89-98
const metadataHeader = `\
# SIFT Report Export

**Generated:** ${displayDate}
**Report Type:** ${originalQueryReportType}
**Model Used:** ${modelId || 'N/A'}
${isFromCache ? '**Note:** This report was loaded from local cache.\\n' : ''}\
${groundingSourcesText}
---

`;
```

Sources: [components/ChatMessageItem.tsx:87-103]()

---

### Related Pages

- [Getting Started & Setup](Setup.md)
