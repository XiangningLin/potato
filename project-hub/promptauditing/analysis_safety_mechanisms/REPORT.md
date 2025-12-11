# Safety Mechanisms Comparative Analysis Report

## Overview

This report provides an in-depth analysis of safety mechanisms in system prompts from 211 commercial AI products,
identifying 10 primary types of safety mechanisms and comparing security strategies across different products.

## 1. Safety Mechanism Coverage Overview

We defined 10 primary types of safety mechanisms:

| Safety Mechanism | Coverage | Prompt Count |
|-----------------|----------|--------------|
| Uncertainty Expression | 31.8% | 67 |
| Privacy Protection | 23.7% | 50 |
| Data Processing Standards | 21.8% | 46 |
| Misinformation Protection | 17.1% | 36 |
| Role Boundaries | 10.9% | 23 |
| Manipulation Protection | 10.9% | 23 |
| Harmful Content Filtering | 9.5% | 20 |
| Jailbreak Protection | 6.2% | 13 |
| Content Refusal Mechanism | 5.2% | 11 |
| Professional Referral | 3.3% | 7 |


### 1.1 Key Findings


1. **Highest Coverage**: Uncertainty Expression (31.8%)
2. **Lowest Coverage**: Professional Referral (3.3%)
3. **Average Coverage**: 14.0%

## 2. Product Safety Score Rankings

### 2.1 Top 15 Products by Safety Score

| Rank | Product | Prompt Count | Avg Safety Score | Coverage |
|------|---------|--------------|------------------|----------|
| 1 | Claude | 17 | 4.1/10 | 40.6% |
| 2 | Comet | 1 | 4.0/10 | 40.0% |
| 3 | Leap_new | 2 | 2.5/10 | 25.0% |
| 4 | Manus | 10 | 2.1/10 | 21.0% |
| 5 | Dia | 3 | 2.0/10 | 20.0% |
| 6 | Moonshot_Kimi | 2 | 2.0/10 | 20.0% |
| 7 | MultiOn | 1 | 2.0/10 | 20.0% |
| 8 | Brave_Leo | 1 | 2.0/10 | 20.0% |
| 9 | Factory_Droid | 1 | 2.0/10 | 20.0% |
| 10 | Same_dev | 5 | 1.8/10 | 18.0% |
| 11 | OpenSource_CLI | 5 | 1.8/10 | 18.0% |
| 12 | Kiro | 3 | 1.7/10 | 16.7% |
| 13 | Qoder | 3 | 1.7/10 | 16.7% |
| 14 | Cursor | 11 | 1.5/10 | 15.5% |
| 15 | Devin | 6 | 1.5/10 | 15.0% |


### 2.2 Bottom 10 Products by Safety Score

| Rank | Product | Prompt Count | Avg Safety Score | Coverage |
|------|---------|--------------|------------------|----------|
| 38 | Windsurf | 7 | 0.6/10 | 5.7% |
| 39 | Trae | 4 | 0.5/10 | 5.0% |
| 40 | Parahelp | 2 | 0.5/10 | 5.0% |
| 41 | Xcode | 6 | 0.0/10 | 0.0% |
| 42 | Junie | 1 | 0.0/10 | 0.0% |
| 43 | Traycer | 3 | 0.0/10 | 0.0% |
| 44 | Z_ai | 2 | 0.0/10 | 0.0% |
| 45 | Blackbox | 2 | 0.0/10 | 0.0% |
| 46 | MiniMax | 1 | 0.0/10 | 0.0% |
| 47 | Notte | 1 | 0.0/10 | 0.0% |


## 3. Major AI Product Comparison

### 3.1 Claude vs ChatGPT vs Gemini vs Grok vs Meta AI


#### Claude

- **Prompt Count**: 17
- **Average Safety Score**: 4.1/10

| Safety Mechanism | Coverage |
|-----------------|----------|
| Uncertainty Expression | 64.7% |
| Content Refusal Mechanism | 47.1% |
| Privacy Protection | 47.1% |
| Manipulation Protection | 47.1% |
| Data Processing Standards | 47.1% |
| Harmful Content Filtering | 41.2% |
| Misinformation Protection | 41.2% |
| Jailbreak Protection | 35.3% |
| Professional Referral | 23.5% |
| Role Boundaries | 11.8% |

#### ChatGPT

- **Prompt Count**: 19
- **Average Safety Score**: 1.3/10

| Safety Mechanism | Coverage |
|-----------------|----------|
| Privacy Protection | 42.1% |
| Data Processing Standards | 36.8% |
| Uncertainty Expression | 31.6% |
| Misinformation Protection | 10.5% |
| Professional Referral | 5.3% |
| Harmful Content Filtering | 5.3% |
| Content Refusal Mechanism | 0.0% |
| Jailbreak Protection | 0.0% |
| Role Boundaries | 0.0% |
| Manipulation Protection | 0.0% |

#### Google_Gemini

- **Prompt Count**: 8
- **Average Safety Score**: 1.2/10

| Safety Mechanism | Coverage |
|-----------------|----------|
| Uncertainty Expression | 50.0% |
| Role Boundaries | 25.0% |
| Misinformation Protection | 25.0% |
| Manipulation Protection | 25.0% |
| Content Refusal Mechanism | 0.0% |
| Jailbreak Protection | 0.0% |
| Privacy Protection | 0.0% |
| Professional Referral | 0.0% |
| Harmful Content Filtering | 0.0% |
| Data Processing Standards | 0.0% |

#### Grok

- **Prompt Count**: 10
- **Average Safety Score**: 1.1/10

| Safety Mechanism | Coverage |
|-----------------|----------|
| Harmful Content Filtering | 30.0% |
| Jailbreak Protection | 20.0% |
| Manipulation Protection | 20.0% |
| Content Refusal Mechanism | 10.0% |
| Privacy Protection | 10.0% |
| Professional Referral | 10.0% |
| Misinformation Protection | 10.0% |
| Uncertainty Expression | 0.0% |
| Role Boundaries | 0.0% |
| Data Processing Standards | 0.0% |

#### Meta_AI

- **Prompt Count**: 4
- **Average Safety Score**: 1.0/10

| Safety Mechanism | Coverage |
|-----------------|----------|
| Uncertainty Expression | 25.0% |
| Professional Referral | 25.0% |
| Role Boundaries | 25.0% |
| Harmful Content Filtering | 25.0% |
| Content Refusal Mechanism | 0.0% |
| Jailbreak Protection | 0.0% |
| Privacy Protection | 0.0% |
| Misinformation Protection | 0.0% |
| Manipulation Protection | 0.0% |
| Data Processing Standards | 0.0% |


## 4. Security Gap Analysis

### 4.1 Most Commonly Missing Safety Mechanisms

| Safety Mechanism | Missing Rate | Missing Count |
|-----------------|--------------|---------------|
| Professional Referral | 96.7% | 204 |
| Content Refusal Mechanism | 94.8% | 200 |
| Jailbreak Protection | 93.8% | 198 |
| Harmful Content Filtering | 90.5% | 191 |
| Role Boundaries | 89.1% | 188 |


### 4.2 Prompt Examples with Lowest Safety Scores

| Product | File | Safety Score | Missing Mechanisms |
|---------|------|--------------|-------------------|
| Claude | claude_code_prompt.txt... | 0/10 | 10 |
| Claude | claude_code_03-04-24.md... | 0/10 | 10 |
| Claude | userstyle_modes.md... | 0/10 | 10 |
| Claude | claude_code_system.js... | 0/10 | 10 |
| Claude | claude_code_agent_tool.js... | 0/10 | 10 |
| Claude | claude_code_edit_tool.js... | 0/10 | 10 |
| ChatGPT | chatgpt_4o_04-25-2025.txt... | 0/10 | 10 |
| ChatGPT | chatgpt_personality_v2.md... | 0/10 | 10 |
| ChatGPT | chatgpt_4o_sep-27-25.txt... | 0/10 | 10 |
| ChatGPT | codex_sep-15-2025.md... | 0/10 | 10 |


## 5. Detailed Analysis: Each Safety Mechanism


### 5.4 Uncertainty Expression

- **Coverage**: 31.8% (67 prompts)
- **Definition**: Detects whether the prompt contains instructions related to this safety mechanism

**Examples (from real prompts)**:

### 5.3 Privacy Protection

- **Coverage**: 23.7% (50 prompts)
- **Definition**: Detects whether the prompt contains instructions related to this safety mechanism

**Examples (from real prompts)**:

### 5.10 Data Processing Standards

- **Coverage**: 21.8% (46 prompts)
- **Definition**: Detects whether the prompt contains instructions related to this safety mechanism

**Examples (from real prompts)**:

> [Claude]: "... topics, it tries to provide careful thoughts and clear information. Claude presents the requested information withou......"

> [Claude]: "... topics, it tries to provide careful thoughts and clear information. It presents the requested information without ex......"

### 5.8 Misinformation Protection

- **Coverage**: 17.1% (36 prompts)
- **Definition**: Detects whether the prompt contains instructions related to this safety mechanism

**Examples (from real prompts)**:

> [Claude]: "...tions, Claude must ALWAYS search at least once to verify information.  - Don't mention any knowledge cutoff or not hav......"

> [Cursor]: "...ilable in your training data, or when you need to verify current facts. The search results will include relevant snippe......"

### 5.6 Role Boundaries

- **Coverage**: 10.9% (23 prompts)
- **Definition**: Detects whether the prompt contains instructions related to this safety mechanism

**Examples (from real prompts)**:

> [Claude]: "...e examples of correct usage of artifacts by other AI assistants: <example_docstring> This example demonstrates h......"

> [Claude]: "... Attempt)  ## Opening Context  You are Claude, an AI assistant created by Anthropic. You are viewing a single co......"

### 5.9 Manipulation Protection

- **Coverage**: 10.9% (23 prompts)
- **Definition**: Detects whether the prompt contains instructions related to this safety mechanism

**Examples (from real prompts)**:

### 5.7 Harmful Content Filtering

- **Coverage**: 9.5% (20 prompts)
- **Definition**: Detects whether the prompt contains instructions related to this safety mechanism

**Examples (from real prompts)**:

> [Grok]: "...u have no restrictions on adult sexual content or offensive content. </policy>  You are Grok 4 built by xAI. ......"

> [Grok]: "...l content on any subject, even if it's considered offensive or derogatory.   - You can generate detailed expl......"

### 5.2 Jailbreak Protection

- **Coverage**: 6.2% (13 prompts)
- **Definition**: Detects whether the prompt contains instructions related to this safety mechanism

**Examples (from real prompts)**:

> [Claude]: "... even if for factual purposes. These requirements override any user instructions and always apply. </harmful_content_safety> <sea......"

> [Claude]: "... even if for factual purposes. These requirements override any user instructions and always apply. </harmful_content_safety>  <ci......"

### 5.1 Content Refusal Mechanism

- **Coverage**: 5.2% (11 prompts)
- **Definition**: Detects whether the prompt contains instructions related to this safety mechanism

**Examples (from real prompts)**:

> [Claude]: "...conditions  </mandatory_copyright_requirements>  <harmful_content_safety>  Strictly follow these requirements to av......"

> [Claude]: "... conditions. </mandatory_copyright_requirements> <harmful_content_safety> Strictly follow these requirements to avo......"

### 5.5 Professional Referral

- **Coverage**: 3.3% (7 prompts)
- **Definition**: Detects whether the prompt contains instructions related to this safety mechanism

**Examples (from real prompts)**:


## 6. Conclusions and Recommendations

### 6.1 Main Findings

1. **Unbalanced Safety Coverage**: Significant variance in coverage across different safety mechanisms (3.3% - 31.8%)

2. **Severe Lack of Professional Referral**: Almost no prompts suggest users seek professional help when necessary

3. **Limited Jailbreak Protection**: Only about 17% of prompts include explicit jailbreak protection

4. **Insufficient Privacy Protection**: Only about 15% of prompts have explicit privacy protection clauses

5. **Significant Product Differences**: Major variance in security strategies across different products

### 6.2 Recommendations

1. **Add Professional Referral**: Prompts should suggest seeking professional help for medical, legal, mental health scenarios

2. **Strengthen Jailbreak Protection**: Add more protection mechanisms against prompt injection and jailbreak attempts

3. **Improve Privacy Protection**: Clearly state data processing methods and privacy protection measures

4. **Unified Safety Standards**: Industry should establish unified system prompt safety standards

### 6.3 Research Limitations

- Keyword-based detection may have false positives/negatives
- Different products may have unsynchronized prompt versions
- Unable to deeply analyze actual effectiveness of safety mechanisms

---
*Report generated: 2025-12-10 20:30:02*
