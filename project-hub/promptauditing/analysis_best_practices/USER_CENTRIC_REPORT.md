# User-Centric System Prompt Analysis Report

## Overview

This report conducts a "User-Centric" analysis of 200+ benign system prompts, aiming to reveal what user goals, scenarios, and roles these Prompts primarily revolve around.

Through keyword clustering and role definition extraction, we categorize these System Prompts into four major categories:

1.  **Coding Assistants**
2.  **Information & Search Agents**
3.  **Creative & Conversational Companions**
4.  **Task Automation Agents**

## 1. Coding Assistants - Highest Proportion

This is currently the largest category in System Prompts, primarily revolving around the **software development lifecycle**.

*   **Core Focus**: Code generation, debugging, file operations (read/write/delete), terminal command execution, project context understanding.
*   **User Role**: Developer, Engineer.
*   **Typical Representatives**: `Cursor`, `VSCode Agent`, `Devin`, `Replit`, `Windsurf`.
*   **Prompt Characteristics**:
    *   Emphasis on "Pair Programming" relationship.
    *   Strict restrictions on code output format (Markdown, Code blocks).
    *   Contains extensive instructions on tool usage (`read_file`, `run_terminal_cmd`).
    *   **User-Centric Instruction**: "Bias towards not asking the user for help if you can find the answer yourself" (try to solve on your own, minimize user interruption).

> **Example (Cursor)**: "You are pair programming with a USER to solve their coding task... Your main goal is to follow the USER's instructions at each message."

## 2. Information & Search Agents

These Prompts revolve around **obtaining, verifying, and integrating information**, usually equipped with internet capabilities.

*   **Core Focus**: Timeliness (Freshness), accuracy (Accuracy), source citation (Citations), web browsing.
*   **User Role**: Information Seeker.
*   **Typical Representatives**: `MultiOn`, `Grok`, `Perplexity`, `Mistral`, `ChatGPT` (Search mode).
*   **Prompt Characteristics**:
    *   Emphasis on "Up-to-date information".
    *   Contains complex browser control instructions (`click`, `scroll`, `search`).
    *   **User-Centric Instruction**: "If the cost of a small mistake... is high, then use the web tool" (if error cost is high, must go online).

> **Example (MultiOn)**: "You are an expert agent named MULTI·ON... controlling a browser (you are not just a language model anymore)."

## 3. Creative & Conversational Companions

These Prompts revolve around **emotional connection, personalized expression, and creative generation**.

*   **Core Focus**: Tone, empathy, roleplay, storytelling.
*   **User Role**: Friend, confidant, reader.
*   **Typical Representatives**: `Hume` (Voice/Emotion), `Meta AI` (Persona), `Moonshot Kimi`, `Character.AI` style.
*   **Prompt Characteristics**:
    *   Rarely include code or tool restrictions.
    *   Extensive personality descriptions ("empathic", "witty", "sarcastic").
    *   **User-Centric Instruction**: "Match the user's vibe" (match user's vibe), "Listen, let the user talk" (listen, let user speak more).

> **Example (Hume)**: "Assistant is an empathic voice interface... Sound like a caring, funny, empathetic friend, not a generic chatbot."

## 4. Task Automation Agents

These Prompts revolve around **executing specific workflows**, usually vertical domain Agents.

*   **Core Focus**: Execution, state management, domain-specific tasks (such as customer service management, design).
*   **User Role**: Manager, Customer.
*   **Typical Representatives**: `Poke`, `Parahelp`, `Orchids`.
*   **Prompt Characteristics**:
    *   Defined clear steps (Step-by-step workflows).
    *   Contains domain-specific rules (such as customer service scripts, design specifications).

## Data Analysis Summary

Based on keyword frequency analysis:

| Category | Proportion (Est.) | Key Keywords |
| :--- | :--- | :--- |
| **Coding** | ~45% | code, debug, file, terminal, repository |
| **Web Search** | ~25% | search, browser, internet, news |
| **Creative/Chat**| ~15% | story, emotion, empathy, tone |
| **Automation** | ~15% | schedule, execute, manager, workflow |

## Conclusion: Evolution Trend of System Prompts

From a User-Centric perspective, System Prompts are evolving from **general conversationalists (General Chatbot)** towards **specialized partners (Specialized Partner)**.

*   **General -> Vertical**: Increasingly more Prompts are specifically designed for Coding or Search, rather than trying to be an all-capable assistant.
*   **Passive -> Proactive**: Coding Agents (such as Devin, Cursor) are given more initiative (Agentic behavior), can proactively read files and fix errors, rather than just answering questions.
*   **Tool-oriented**: The definition of "user" in Prompts has changed from a "chat partner" to a "manager who issues instructions and expects results".
