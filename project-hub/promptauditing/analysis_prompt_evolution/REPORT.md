# System Prompt Evolution Research Report

## Overview

This report analyzes 211 system prompts from 47 AI products,
studying their evolution patterns and development trends.

## 1. Data Overview

| Metric | Value |
|--------|-------|
| Total Prompt Count | 211 |
| Product Count | 47 |
| Average Length | 19,136 characters |
| Shortest | 235 characters |
| Longest | 112,263 characters |

## 2. Claude Version Evolution Analysis

Claude has one of the most version histories in our dataset, with 17 different prompt versions.

### 2.1 Length Evolution

| Version File | Length (chars) | Safety Keywords | Tool Keywords | XML Tags |
|--------------|----------------|-----------------|---------------|----------|
| claude_code_03-04-24.md | 1,642 | 2 | 11 | 0 |
| claude_code_agent_tool.js | 2,128 | 0 | 13 | 0 |
| claude_code_edit_tool.js | 3,328 | 1 | 14 | 0 |
| userstyle_modes.md | 3,749 | 0 | 1 | 0 |
| claude_code_system.js | 11,103 | 7 | 39 | 11 |
| claude_sonnet_3.7_v2.txt | 12,865 | 5 | 5 | 0 |
| claude_code_prompt.txt | 13,019 | 3 | 52 | 12 |
| claude_sonnet_3.5.md | 22,961 | 5 | 7 | 19 |
| sonnet_4.5_prompt.txt | 43,200 | 43 | 43 | 33 |
| claude_code_tools.json | 48,953 | 1 | 150 | 26 |
| claude_code_2.0.txt | 57,313 | 6 | 236 | 38 |
| claude_4.1.txt | 58,198 | 47 | 145 | 30 |
| claude_sonnet_3.7.txt | 63,403 | 37 | 163 | 48 |
| claude_4.txt | 64,473 | 48 | 163 | 82 |
| claude_sonnet_4.5_sep2025.txt | 85,264 | 47 | 221 | 14 |
| claude_4.5_opus.txt | 92,620 | 37 | 184 | 0 |
| claude_2025-05-06.txt | 112,263 | 49 | 272 | 117 |


### 2.2 Key Findings


1. **Significant Length Growth**: From 1,642 characters to 112,263 characters - a 68.4x increase
2. **More Safety Keywords**: Longer versions contain more safety-related instructions
3. **Expanded Tool Support**: New versions added extensive tool invocation instructions
4. **Increased Structuring**: XML tag usage grew from minimal to extensive


## 3. ChatGPT Version Evolution Analysis

ChatGPT has 19 different prompt versions.

### 3.1 Length Evolution

| Version File | Length (chars) | Safety Keywords | Tool Keywords | XML Tags |
|--------------|----------------|-----------------|---------------|----------|
| gpt_4o_image_gen.txt | 278 | 0 | 0 | 0 |
| chatgpt_personality_v2.md | 1,195 | 0 | 4 | 0 |
| dalle.md | 1,885 | 0 | 0 | 0 |
| chatgpt_study_mode.md | 2,627 | 0 | 0 | 0 |
| codex.md | 6,238 | 0 | 7 | 0 |
| chatgpt_4o.md | 7,785 | 1 | 23 | 0 |
| gpt_4.5_02-27-25.md | 8,570 | 1 | 28 | 0 |
| chatgpt_4o_04-25-2025.txt | 8,618 | 1 | 29 | 0 |
| chatgpt_4o_sep-27-25.txt | 8,829 | 2 | 29 | 0 |
| chatgpt_4.1_05-15-2025.txt | 9,206 | 1 | 29 | 0 |
| chatgpt_4.5.md | 9,661 | 1 | 23 | 0 |
| chatgpt_5.md | 11,456 | 1 | 20 | 0 |
| codex_sep-15-2025.md | 11,697 | 0 | 30 | 10 |
| chatgpt_system_2025-04-16.md | 15,357 | 1 | 42 | 0 |
| chatgpt_o3_o4-mini.txt | 15,358 | 1 | 42 | 0 |
| chatgpt5_08-07-2025.md | 27,685 | 3 | 51 | 0 |
| atlas_10-21-25.txt | 33,404 | 7 | 110 | 1 |
| gpt_5.md | 37,571 | 5 | 79 | 0 |
| chatkit_docs_oct-6-25.txt | 73,063 | 0 | 166 | 23 |


## 4. Cross-Product Evolution Comparison

### 4.1 Products with Highest Growth Rates

| Product | Version Count | Shortest | Longest | Growth Factor |
|---------|---------------|----------|---------|---------------|
| ChatGPT | 19 | 278 | 73,063 | 262.8x |
| Claude | 17 | 1,642 | 112,263 | 68.4x |
| VSCode_Agent | 8 | 765 | 25,533 | 33.4x |
| CodeBuddy | 2 | 1,521 | 39,940 | 26.3x |
| Grok | 10 | 735 | 13,737 | 18.7x |
| Perplexity | 3 | 514 | 9,381 | 18.3x |
| Blackbox | 2 | 5,211 | 90,753 | 17.4x |
| Xcode | 6 | 235 | 4,007 | 17.1x |
| Google_Gemini | 8 | 4,542 | 62,552 | 13.8x |
| Manus | 10 | 2,146 | 25,950 | 12.1x |
| Kiro | 3 | 2,883 | 31,945 | 11.1x |
| Poke | 7 | 1,158 | 12,151 | 10.5x |
| Devin | 6 | 5,505 | 50,811 | 9.2x |
| OpenSource_CLI | 5 | 4,848 | 43,959 | 9.1x |
| Orchids | 2 | 6,820 | 58,755 | 8.6x |


### 4.2 Findings


1. **Fastest Growth**: ChatGPT grew 262.8x
2. **Coding Assistants Growing Significantly**: Code-related products' prompts grew fastest
3. **Chat Products Relatively Stable**: Pure chat products had smaller prompt length changes


## 5. Content Evolution Patterns: Length vs Functionality

We divided all prompts into four groups by length to study evolution patterns:

| Group | Prompt Count | Avg Length | Safety Keywords | Tool Keywords | XML Tags | Example Blocks |
|-------|--------------|------------|-----------------|---------------|----------|----------------|
| Q1_shortest | 52 | 2,618 | 0.5 | 3.9 | 2.1 | 0.0 |
| Q2 | 52 | 8,615 | 2.1 | 19.2 | 5.4 | 0.4 |
| Q3 | 52 | 18,012 | 2.8 | 36.6 | 13.0 | 0.8 |
| Q4_longest | 55 | 45,764 | 9.9 | 101.4 | 37.3 | 4.5 |


### 5.1 Key Trends


1. **More Safety Instructions**: From 0.5 in shortest group to 9.9 in longest group
2. **Expanded Tool Support**: Tool keywords grew from 3.9 to 101.4
3. **Enhanced Structuring**: XML tags increased from 2.1 to 37.3
4. **Example-Driven**: Longer prompts use more example blocks (4.5 vs 0.0)


## 6. Conclusions and Insights

### 6.1 Main Findings


1. **System Prompts are Rapidly Expanding**: Average length approaching 20K characters, longest exceeding 110K
2. **Safety Mechanisms Strengthening**: Newer versions generally added more safety-related instructions
3. **Functionality Expanding**: Tool invocation, multimodal support and other features continuously added
4. **Structure Standardizing**: XML tags and example blocks becoming increasingly common
5. **Coding Assistants Most Complex**: Code-related products have longest and most complex prompts


### 6.2 Research Significance


1. **Prompt Engineering Complexity Increasing**: Enterprises need dedicated teams to maintain system prompts
2. **Balancing Safety and Functionality**: More features mean more potential risks, requiring more safety clauses
3. **Standardization Trend**: XML tags and other structured methods becoming industry standards
4. **Version Management Importance**: Need to manage prompts like managing code


---
*Report generated: 2025-12-10 20:27:52*
