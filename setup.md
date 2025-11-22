---
id: page-setup
title: "Getting Started & Setup"
order: 2
importance: high
---

<details>
<summary>Relevant source files</summary>
The following files were used as context for generating this wiki page:

- [App.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/App.tsx)
- [components/ChatMessageItem.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/components/ChatMessageItem.tsx)
- [prompts.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/prompts.ts)
- [store.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/store.ts)
- [types.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/types.ts)
- [utils/apiHelpers.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/utils/apiHelpers.ts)
</details>

# SIFT Report Generation and Export

## Introduction

The SIFT-Toolbox provides a comprehensive feature for generating, parsing, and exporting detailed analysis reports. This system is designed to consolidate an entire user session—including chat messages, AI analysis, and source assessments—into a single, structured Markdown document. The process involves two primary workflows: the real-time parsing and display of initial SIFT reports within the chat interface, and the on-demand generation of a final, consolidated report for export.

The generation process leverages large language models guided by specific, detailed prompts to synthesize information. The resulting Markdown is then processed for either interactive display or download in various formats. This document outlines the architecture, data flow, key components, and logic that underpin these report-related functionalities.

## Core Components and Data Structures

The report generation system relies on several key data structures to manage session state and report content. These structures define the shape of chat messages, source information, and the parsed sections of a report.

| Data Structure | File | Description |
| :--- | :--- | :--- |
| `ChatMessage` | `types.ts` | Represents a single message in the chat, containing text, sender, timestamps, and potentially attached files, grounding sources, and AI reasoning. |
| `SourceAssessment` | `types.ts` | Holds structured data about a source, including its name, URL, usefulness assessment, notes, and a rating. |
| `ParsedReportSection` | `types.ts` | Represents a distinct section of a parsed SIFT report, containing a title, raw content, and header level. |
| `ReportType` | `types.ts` | An enum (`'Full Check'`, `'Context Report'`, `'Community Note'`) that specifies the type of report being generated or handled. |

Sources: [types.ts:1-201]()

The relationships between these core entities can be visualized as follows: a `ChatMessage` from the AI can contain a SIFT report, which is then parsed into multiple `ParsedReportSection` objects for display. During the session, `SourceAssessment` objects are extracted and stored separately.

```mermaid
erDiagram
    ChatMessage {
        string id
        string sender
        string text
        string reasoning
        ReportType originalQueryReportType
    }

    ParsedReportSection {
        string title
        string content
        int level
    }

    SourceAssessment {
        int index
        string name
        string url
        string assessment
        string notes
        string rating
    }

    ChatMessage ||--o{ ParsedReportSection : "is parsed into"
    ChatMessage ||--o{ SourceAssessment : "can contain"
```
*This diagram illustrates how a `ChatMessage`'s text content is the source for both `ParsedReportSection`s (for UI display) and `SourceAssessment`s (for session state).*
Sources: [types.ts:88-125](), [utils/apiHelpers.ts:104-169]()

## Final Report Export Flow

The final report export is a user-initiated process that synthesizes the entire chat session into a formal document. The flow begins in the main application component and orchestrates data collection, API communication, and file generation.

Sources: [App.tsx:206-250]()

### Sequence of Events

The process is handled by the `handleExportReport` function in the `App.tsx` component.

1.  **Initiation**: The user triggers the export function.
2.  **Data Aggregation**: The function retrieves all `chatMessages` and `sourceAssessments` from the Zustand store.
3.  **Transcript Compilation**: The chat messages are concatenated into a single string, forming a session transcript.
4.  **Source Table Generation**: The `sourceAssessments` array is formatted into a Markdown table.
5.  **Prompt Construction**: The transcript and source table are injected into the `REPORT_GENERATION_PROMPT`.
6.  **API Call**: An `AgenticApiService` instance is created and its `streamSiftAnalysis` method is called. This request includes the constructed prompt and the `REPORT_SYSTEM_PROMPT` to guide the AI's behavior.
7.  **Response Streaming**: The AI model streams the generated report text back to the client.
8.  **File Formatting & Download**: The received report text is prepended with a title and metadata, then passed to a utility function (`downloadMarkdown`) to trigger a file download for the user.

This sequence is visualized in the diagram below.

```mermaid
sequenceDiagram
    participant User
    participant UI as App.tsx
    participant Store as Zustand Store
    participant Service as AgenticApiService
    participant Model as AI Model

    User->>+UI: Clicks 'Export Report'
    UI->>Store: Get chatMessages
    Store-->>UI: Return messages
    UI->>Store: Get sourceAssessments
    Store-->>UI: Return assessments
    UI->>UI: Compile transcript & source table
    UI->>UI: Construct prompt from REPORT_GENERATION_PROMPT
    UI->>+Service: streamSiftAnalysis(prompt, REPORT_SYSTEM_PROMPT)
    Service->>+Model: Generate report based on prompt
    Model-->>-Service: Stream report text
    Service-->>-UI: Stream report text chunks
    UI->>UI: Assemble full report text
    UI->>User: Trigger markdown file download
```
*This diagram shows the end-to-end flow for exporting a final SIFT report, from user interaction to file download.*
Sources: [App.tsx:226-242](), [prompts.ts:31-97]()

## Report Prompting Strategy

The quality and structure of the generated reports are heavily dependent on a detailed prompting strategy. The system uses two main prompts for final report generation.

*   **`REPORT_SYSTEM_PROMPT`**: This prompt sets the persona for the AI model. It instructs the AI to act as a "senior analyst and editor" whose task is to synthesize findings into a polished, objective, and authoritative report. It establishes the formal tone and high-level goal.
    Sources: [prompts.ts:29-30]()

*   **`REPORT_GENERATION_PROMPT`**: This is the main task prompt. It provides a rigid structure that the AI must follow, defining the exact sections, headers, and content requirements for the final report. It includes placeholders (`[TRANSCRIPT]`, `[SOURCE_ASSESSMENTS_TABLE]`) that are dynamically filled with session data by the `handleExportReport` function.
    Sources: [prompts.ts:32-97](), [App.tsx:227]()

The `REPORT_GENERATION_PROMPT` mandates the following structure:

| Section Header | Emoji | Description |
| :--- | :--- | :--- |
| `Overarching Claim Analysis` | | Presents moderate and strong versions of the central claim. |
| `Verified Facts` | ✅ | A Markdown table of all verified facts from the session. |
| `Errors and Corrections` | ⚠️ | A Markdown table detailing identified errors and their corrections. |
| `Potential Leads` | 📌 | Lists unresolved questions or avenues for further investigation. |
| `Assessment of Source Usefulness` | 🔴 | **Critically**, this section must reproduce the source assessment table provided in the prompt. |
| `Revised Summary` | 📜 | A multi-paragraph narrative that synthesizes all findings into a corrected overview. |
| `Notes on the Information Environment` | 🧭 | Discusses expert opinion structures, narratives, and methodological divides. |
| `Tip Suggestion` | 💡 | Provides one actionable research tip based on the investigation. |

Sources: [prompts.ts:38-90]()

## Initial Report Parsing and Display

For the initial SIFT analysis that appears directly in the chat, a different mechanism is used to parse and display the report in a user-friendly, tabbed interface. This is primarily handled by the `parseSiftFullCheckReport` utility and the `ChatMessageItem` component.

Sources: [utils/apiHelpers.ts:104-169](), [components/ChatMessageItem.tsx:49-54]()

### Parsing Logic

The `parseSiftFullCheckReport` function is responsible for converting the raw Markdown text from an initial AI response into an array of `ParsedReportSection` objects.

1.  **Normalization**: The input text is normalized by replacing `\r\n` with `\n` to ensure consistent line endings.
2.  **Preamble Extraction**: A regular expression (`preambleRegex`) extracts the initial "Generated..." and "Language Model-Generated..." lines into a "Report Information" section.
3.  **Section Splitting**: The remaining text is split into major sections using a regex (`sectionSplitRegex`) that looks for lines starting with `##` or `###` Markdown headers, often preceded by an emoji.
4.  **Header and Content Extraction**: Each part is processed to extract the header level (`##` or `###`), title, and the content that follows.
5.  **Junk Filtering**: The function filters out sections containing common "junk" patterns, such as boilerplate HTML or code hallucinations, using the `JUNK_CODE_PATTERNS` array. The "Assessment of Source Reliability" section is also explicitly filtered out, as it is handled by a separate UI component.
6.  **Output**: The function returns an array of cleaned, structured `ParsedReportSection` objects.

```mermaid
graph TD
    A[Raw Markdown from AI] --> B{parseSiftFullCheckReport};
    B --> C[Normalize Line Endings];
    C --> D[Extract Preamble];
    D --> E[Split by Section Headers];
    E --> F[For each section...];
    F --> G{Extract Title & Content};
    G --> H{Filter Junk Code};
    H --> I{Filter Source Reliability Section};
    I --> J[ParsedReportSection[]];
    J --> K[ChatMessageItem Component];
    K --> L[Render TabbedReport UI];
```
*This flowchart illustrates the process of parsing a raw AI-generated report into structured data for rendering in the UI.*
Sources: [utils/apiHelpers.ts:104-169](), [components/ChatMessageItem.tsx:51]()

### Source Assessment Extraction

Alongside report parsing, the system also extracts source reliability assessments from the initial report. The `parseSourceAssessments` function specifically targets the Markdown table titled "Assessment of Source Reliability". It iterates through the table rows, uses a regex to find the link and title, and extracts the assessment, notes, and rating for each source. These extracted `SourceAssessment` objects are then added to the global state via the `setSourceAssessments` action in the Zustand store.

Sources: [utils/apiHelpers.ts:74-102](), [App.tsx:94-96](), [store.ts:17]()

---
### Related Pages
- [Home: Project Goals & SIFT Methodology](01_page-home.md)
