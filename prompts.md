---
id: page-prompts
title: "Prompt Engineering"
order: 7
importance: high
---

<details>
<summary>Relevant source files</summary>
The following files were used as context for generating this wiki page:

- [prompts.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/prompts.ts)
- [utils/apiHelpers.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/utils/apiHelpers.ts)
- [App.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/App.tsx)
- [services/agenticApiService.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/services/agenticApiService.ts)
- [types.ts](https://github.com/b08x/SIFT-Toolbox/blob/main/types.ts)
- [components/ChatMessageItem.tsx](https://github.com/b08x/SIFT-Toolbox/blob/main/components/ChatMessageItem.tsx)
</details>

# Prompt Engineering

The prompt engineering architecture in SIFT-Toolbox is a sophisticated system designed to guide Large Language Models (LLMs) into performing structured, methodical analysis based on the SIFT (Stop, Investigate, Find, Trace) methodology. It leverages a combination of static, detailed instruction prompts and dynamically constructed inputs to ensure consistent, high-quality, and formatted output for various fact-checking and contextualization tasks.

This system is responsible for defining the "personality" and operational procedure of the AI assistant, handling different report types, and synthesizing chat histories into final, polished reports. The core of this system resides in the extensive prompt definitions within `prompts.ts` and their selection and application logic in `utils/apiHelpers.ts` and `services/agenticApiService.ts`.

## Core System Prompts

System prompts establish the foundational behavior, role, and constraints for the AI model throughout a chat session. The application selects or constructs the appropriate system prompt based on the selected model and user configuration.

Sources: [utils/apiHelpers.ts:6-24](), [prompts.ts:55-63]()

### Default SIFT Chat Prompt

The primary system prompt, `SIFT_CHAT_SYSTEM_PROMPT`, instructs the model to act as a SIFT methodology assistant. It sets expectations for structured, well-cited responses and adherence to specific formatting for outputs like Markdown tables. A critical instruction within this prompt is to avoid generating programming code, reinforcing its role as a textual report generator.

```typescript
// file: prompts.ts:55-63
export const SIFT_CHAT_SYSTEM_PROMPT = `You are a SIFT (Stop, Investigate, Find, Trace) methodology assistant. You help users fact-check claims, understand context, and analyze information. Follow instructions for specific report types when requested. Provide structured, well-cited responses. Ensure all tables are in Markdown format. You are in a chat session, so maintain conversational context. Handle follow-up questions, and commands like 'another round' or 'read the room' as per the SIFT toolbox guidelines that will be provided in the user's messages. Strive for accuracy, objectivity, and comprehensive analysis. If an image is provided with a user's query, describe it and transcribe any text in it as part of your analysis, as per SIFT guidelines. All structured outputs, especially tables, must be rendered in pure Markdown format; do not use HTML tags. IMPORTANT: You MUST NOT generate programming code (e.g., Python, C++, JavaScript) in your response, unless the user's query is explicitly about analyzing that code. Your purpose is to generate textual reports, not software.`;
```
Sources: [prompts.ts:55-63]()

### System Prompt Selection Logic

The function `getSystemPromptForSelectedModel` determines which system prompt to use for an API call. It prioritizes a user-provided custom prompt, then a model-specific default prompt, and finally falls back to a generic base prompt. This allows for flexibility and model-specific tuning.

The flow for selecting a system prompt is as follows:

```mermaid
graph TD
    A[Start: getSystemPromptForSelectedModel] --> B{Custom Prompt Provided?};
    B -- Yes --> C[Use Custom Prompt];
    B -- No --> D{Model has a defaultSystemPrompt?};
    D -- Yes --> E[Use Model's Default Prompt];
    D -- No --> F[Use SIFT_CHAT_SYSTEM_PROMPT];
    C --> G[End: Return Prompt];
    E --> G;
    F --> G;
```
This diagram illustrates the decision-making process within the `getSystemPromptForSelectedModel` function.

Sources: [utils/apiHelpers.ts:6-24](), [types.ts:30-30]()

## Report-Specific Prompts

The system uses distinct, highly detailed prompts for generating different types of structured reports. These are not system prompts but rather comprehensive instructions sent as the main user query to the model.

Sources: [prompts.ts](), [types.ts:121-125]()

### Report Type Enumeration

The application defines a set of possible report types that a user can request.

| Report Type      | Enum Value         |
| ---------------- | ------------------ |
| Full Check       | `FULL_CHECK`       |
| Context Report   | `CONTEXT_REPORT`   |
| Community Note   | `COMMUNITY_NOTE`   |

Sources: [types.ts:121-125]()

### SIFT Full Check

The `SIFT_FULL_CHECK_PROMPT` is the most comprehensive prompt. It commands the model to act as a meticulous fact-checker and produce a multi-section Markdown report. A key feature is the two-part process it enforces:

1.  **`<think>` Block:** The model must first output its internal reasoning, query plan, and bias assessment within `<think>` tags. This feature is associated with the `supportsThinking` flag on a model's configuration.
2.  **Markdown Report:** Following the reasoning block, the model generates the final, structured report with predefined sections like "Verified Facts" and "Errors and Corrections".

Sources: [prompts.ts:117-179](), [types.ts:28-28]()

### Report Generation and Synthesis

When a user exports a full session report, a different process is triggered. The `REPORT_GENERATION_PROMPT` is used to synthesize the entire chat history and a table of source assessments into a final, polished document.

The process flow for generating a final report is as follows:

```mermaid
sequenceDiagram
    participant User
    participant App_tsx as App.tsx
    participant AgenticApiService as agenticApiService.ts
    participant LLM as AI Model

    User->>+App_tsx: Clicks "Export Report"
    App_tsx->>App_tsx: handleExportReport()
    App_tsx->>App_tsx: Collate chat transcript & source table
    App_tsx->>App_tsx: Inject transcript/table into REPORT_GENERATION_PROMPT
    App_tsx->>+AgenticApiService: streamSiftAnalysis(reportPrompt)
    Note over AgenticApiService,LLM: systemPromptOverride is set to REPORT_SYSTEM_PROMPT
    AgenticApiService->>+LLM: Send synthesis request
    LLM-->>-AgenticApiService: Stream report chunks
    AgenticApiService-->>-App_tsx: Return full report text
    App_tsx->>App_tsx: Prepend title and download markdown
    App_tsx-->>-User: Report downloaded
```
This sequence shows how the `handleExportReport` function in `App.tsx` uses the `REPORT_GENERATION_PROMPT` and `REPORT_SYSTEM_PROMPT` to instruct the `AgenticApiService` to generate a final report from the session's history.

Sources: [App.tsx:210-231](), [prompts.ts:14-20, 22-83]()

## Dynamic Prompt Construction

For many API calls, especially the initial query in a session, the prompt is constructed dynamically to include contextual information like grounding sources.

Sources: [services/agenticApiService.ts]()

### Injecting Grounding Sources

The `AgenticApiService` can append a list of grounding sources (web search results) to the user's query. It explicitly instructs the model to use these provided sources as the primary basis for its analysis and to not perform its own web search. This is crucial for ensuring the model's response is based on the same information the user sees.

```typescript
// file: services/agenticApiService.ts:321-325
sourcesText = `\n\nYou MUST use the following web sources as the primary basis for your analysis. Do not perform your own web search. If the sources are irrelevant, state that and proceed with your general knowledge, but you must first acknowledge them.\n\n---GROUNDING SOURCES---\n${sourcesList}\n---END GROUNDING SOURCES---\n`;
// ...
mainExecutionPrompt = originalTextPrompt + sourcesText;
```
This snippet demonstrates the direct injection of source URLs and titles into the prompt sent to the LLM.

Sources: [services/agenticApiService.ts:317-328]()

## Parsing and Data Extraction

A key part of the prompt engineering strategy involves instructing the model to produce output in a structured format (usually Markdown tables) that can then be parsed by the application.

### Parsing SIFT Reports

The `parseSiftFullCheckReport` function in `apiHelpers.ts` is designed to deconstruct the Markdown report generated by the `SIFT_FULL_CHECK_PROMPT`. It uses regular expressions to identify section headers (e.g., `## ✅ Verified Facts`) and split the report into a `ParsedReportSection[]` array, which is then used to render a tabbed view in the UI.

Sources: [utils/apiHelpers.ts:114-162](), [components/ChatMessageItem.tsx:49-54]()

### Parsing Source Assessments

Similarly, the `parseSourceAssessmentsFromMarkdown` function specifically targets the "Assessment of Source Reliability" section of a report. It extracts data from the Markdown table row by row to create an array of `SourceAssessment` objects.

```mermaid
graph TD
    subgraph Parsing in apiHelpers.ts
        A[Raw Markdown Report] --> B{parseSourceAssessmentsFromMarkdown};
        B --> C[Find "Assessment of Source Reliability" section];
        C --> D[Split table content into rows];
        D --> E[For each row, split into columns];
        E --> F[Extract name, url, assessment, notes, rating];
        F --> G[Create SourceAssessment object];
    end
    G --> H[Array of SourceAssessment objects];
```
This flowchart illustrates the process of extracting structured data from a specific section of the AI-generated Markdown text.

Sources: [utils/apiHelpers.ts:80-111]()

## Summary

The prompt engineering in SIFT-Toolbox is a multi-layered system that goes beyond simple questions. It uses a combination of role-defining system prompts, detailed task-specific instructions, dynamic context injection, and strict output formatting requirements. This allows the application to reliably guide powerful but unpredictable LLMs to perform specific, structured SIFT analyses and produce machine-readable reports, forming the core of the application's functionality.

---
### Related Pages
- [Report Generation & Parsing](08_page-report-generation.md)
- [AI Provider Integration](06_page-ai-integration.md)
