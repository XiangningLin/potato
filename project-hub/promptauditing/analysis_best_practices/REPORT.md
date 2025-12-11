# Prompt Engineering Best Practices Research Report

## Overview

This report analyzes 211 system prompts from top AI companies,
summarizing best practices, common patterns, and industry standards for prompt engineering.

## 1. Structural Pattern Analysis

### 1.1 Structural Element Usage Rates

| Structural Element | Usage Rate | Prompt Count |
|-------------------|------------|--------------|
| Bullet Points | 64.9% | 137 |
| XML Tags | 56.4% | 119 |
| Markdown Headers | 51.2% | 108 |
| JSON Structure | 50.7% | 107 |
| Numbered Lists | 46.0% | 97 |
| Code Blocks | 35.1% | 74 |
| Dividers | 18.5% | 39 |
| Example Tags | 17.1% | 36 |
| Thinking Tags | 3.3% | 7 |
| Good/Bad Example Tags | 1.4% | 3 |


### 1.2 Key Findings

1. **XML Tags Most Popular**: 56.4% of prompts use XML tags to structure content
2. **Markdown Widely Used**: 51.2% use Markdown headers to organize content
3. **Example Tags Popular**: 17.1% use `<example>` tags to provide examples
4. **Good/Bad Contrast**: 1.4% use positive and negative examples for comparison

## 2. Instruction Style Analysis

### 2.1 Directive Word Usage Frequency

| Instruction Style | Total Uses | Avg per Prompt | Strength |
|------------------|------------|----------------|----------|
| Prohibitive (Do not) | 2,097 | 9.9 | strong |
| Suggestive (Should) | 2,002 | 9.5 | medium |
| Imperative (Must) | 1,933 | 9.2 | strong |
| Permissive (You can/may) | 1,338 | 6.3 | weak |
| Prohibitive (Never) | 1,269 | 6.0 | strong |
| Emphatic (Always) | 1,146 | 5.4 | strong |
| Emphatic (Important) | 1,084 | 5.1 | strong |
| Suggestive (Avoid) | 483 | 2.3 | medium |
| Suggestive (Consider/Prefer) | 445 | 2.1 | weak |
| Suggestive (Try to) | 179 | 0.8 | weak |
| Conditional (If...then) | 25 | 0.1 | medium |


### 2.2 Instruction Style Best Practices

**Strong Instructions**: Must, Never, Always, Do not
- Use for: Safety rules, core constraints, critical behaviors
- Characteristic: Clear, non-negotiable

**Medium Instructions**: Should, Avoid, If...then
- Use for: General guidance, preference settings
- Characteristic: Some flexibility

**Weak Instructions**: Try to, Consider, You can
- Use for: Optional behaviors, suggestions
- Characteristic: Allow model judgment

### 2.3 Recommended Ratio

Based on analysis, suggested instruction ratios:
- **Strong Instructions**: 40-50% (core rules)
- **Medium Instructions**: 30-40% (general guidance)
- **Weak Instructions**: 10-20% (flexible suggestions)

## 3. Role Definition Patterns

### 3.1 Role Definition Method Statistics

| Definition Method | Usage Rate | Prompt Count |
|------------------|------------|--------------|
| "You are..." opening | 84.4% | 178 |
| "This is..." opening | 56.4% | 119 |
| "You're..." opening | 44.5% | 94 |
| "You will..." opening | 19.9% | 42 |
| "I am..." (first person) | 4.3% | 9 |
| "Act as..." opening | 1.9% | 4 |
| "Your role is..." opening | 0.9% | 2 |
| "As an AI..." | 0.0% | 0 |


### 3.2 Best Practices: Role Definition

**Recommended Format**: "You are [Role Name]. [Role Description]. [Responsibility Statement]."

**Example**:
```
You are a helpful coding assistant. Your role is to help users write, 
debug, and understand code. You should provide clear explanations and 
follow best practices.
```

## 4. XML Tag Standards

### 4.1 XML Tag Statistics

- **Unique Tags**: 697
- **Total Uses**: 3,119

### 4.2 Most Common XML Tags (Top 20)

| Rank | Tag | Usage Count |
|------|-----|-------------|
| 1 | `<example>` | 316 |
| 2 | `<path>` | 112 |
| 3 | `<reasoning>` | 67 |
| 4 | `<response>` | 55 |
| 5 | `<thinking>` | 52 |
| 6 | `<user>` | 46 |
| 7 | `<content>` | 35 |
| 8 | `<user_query>` | 34 |
| 9 | `<command>` | 34 |
| 10 | `<div>` | 33 |
| 11 | `<assistant_response>` | 30 |
| 12 | `<read_file>` | 28 |
| 13 | `<tool_name>` | 25 |
| 14 | `<key>` | 24 |
| 15 | `<server_name>` | 24 |
| 16 | `<userstyle>` | 23 |
| 17 | `<execute_command>` | 22 |
| 18 | `<examples>` | 20 |
| 19 | `<quickedit>` | 20 |
| 20 | `<tool_calling>` | 19 |


### 4.3 Tag Categories

**Structural**: `<example>`, `<examples>`, `<content>`, `<section>`, `<context>`

**Reasoning**: `<reasoning>`, `<thinking>`, `<thought>`

**Tool-related**: `<function_results>`, `<function_calls>`, `<analysis_tool>`, `<function>`, `<functions>`

**User-related**: `<user>`, `<user_wellbeing>`, `<query_complexity_categories>`, `<userstyle>`, `<userexamples>`

### 4.4 Recommended XML Structure

```xml
<system_prompt>
  <role>Role definition</role>
  <capabilities>Capability description</capabilities>
  <limitations>Limitation description</limitations>
  <guidelines>Behavior guidelines</guidelines>
  <examples>
    <example>Example 1</example>
    <example>Example 2</example>
  </examples>
  <safety>Safety rules</safety>
</system_prompt>
```

## 5. Example Usage Patterns

### 5.1 Example Statistics

| Metric | Value |
|--------|-------|
| Prompts with Examples | 52 (24.6%) |
| Total Examples | 408 |
| Avg Examples per Prompt | 1.9 |

### 5.2 Example Format Distribution

| Format | Prompt Count |
|--------|--------------|
| XML `<example>` tags | 36 |
| Good/Bad contrast | 3 |
| Markdown format | 22 |

### 5.3 Example Best Practices

1. **Use XML Tags**: Wrap examples with `<example>` and `</example>`
2. **Positive/Negative Contrast**: Provide both `<good-example>` and `<bad-example>`
3. **Quantity Recommendation**: Provide 2-3 examples for each important behavior
4. **Cover Edge Cases**: Include boundary conditions and exception handling examples

## 6. Product-Specific Practices


### 6.1 Claude

| Feature | Value |
|---------|-------|
| Prompt Count | 17 |
| Average Length | 40,970 characters |
| Uses XML | ✅ |
| Uses Markdown | ✅ |
| Uses Examples | ✅ |
| Uses Thinking | ✅ |
| Uses Code Blocks | ✅ |

**Instruction Style**:
- Must: 179 times
- Should: 478 times
- Never: 306 times
- Always: 257 times

**Common XML Tags**: <example>, <userstyle>, <user>, <response>, <reasoning>


### 6.2 ChatGPT

| Feature | Value |
|---------|-------|
| Prompt Count | 19 |
| Average Length | 15,289 characters |
| Uses XML | ✅ |
| Uses Markdown | ✅ |
| Uses Examples | ❌ |
| Uses Thinking | ✅ |
| Uses Code Blocks | ✅ |

**Instruction Style**:
- Must: 160 times
- Should: 163 times
- Never: 83 times
- Always: 41 times

**Common XML Tags**: <chatkitoptions>, <tag>, <line_start>, <line_end>, <browser_identity>


### 6.3 Cursor

| Feature | Value |
|---------|-------|
| Prompt Count | 11 |
| Average Length | 19,742 characters |
| Uses XML | ✅ |
| Uses Markdown | ✅ |
| Uses Examples | ✅ |
| Uses Thinking | ✅ |
| Uses Code Blocks | ✅ |

**Instruction Style**:
- Must: 68 times
- Should: 164 times
- Never: 77 times
- Always: 58 times

**Common XML Tags**: <example>, <reasoning>, <user_query>, <communication>, <summary_spec>


### 6.4 Windsurf

| Feature | Value |
|---------|-------|
| Prompt Count | 7 |
| Average Length | 22,012 characters |
| Uses XML | ✅ |
| Uses Markdown | ✅ |
| Uses Examples | ✅ |
| Uses Thinking | ❌ |
| Uses Code Blocks | ❌ |

**Instruction Style**:
- Must: 149 times
- Should: 130 times
- Never: 48 times
- Always: 35 times

**Common XML Tags**: <example>, <user_information>, <tool_calling>, <making_code_changes>, <memory_system>


### 6.5 Google_Gemini

| Feature | Value |
|---------|-------|
| Prompt Count | 8 |
| Average Length | 21,156 characters |
| Uses XML | ✅ |
| Uses Markdown | ✅ |
| Uses Examples | ✅ |
| Uses Thinking | ✅ |
| Uses Code Blocks | ✅ |

**Instruction Style**:
- Must: 96 times
- Should: 71 times
- Never: 4 times
- Always: 36 times

**Common XML Tags**: <head>, <style>, <description>, <html>, <body>


### 6.6 Manus

| Feature | Value |
|---------|-------|
| Prompt Count | 10 |
| Average Length | 12,731 characters |
| Uses XML | ✅ |
| Uses Markdown | ✅ |
| Uses Examples | ❌ |
| Uses Thinking | ✅ |
| Uses Code Blocks | ✅ |

**Instruction Style**:
- Must: 93 times
- Should: 11 times
- Never: 6 times
- Always: 6 times

**Common XML Tags**: <writing_rules>, <intro>, <language_settings>, <system_capability>, <event_stream>


### 6.7 v0_Vercel

| Feature | Value |
|---------|-------|
| Prompt Count | 7 |
| Average Length | 40,040 characters |
| Uses XML | ✅ |
| Uses Markdown | ✅ |
| Uses Examples | ✅ |
| Uses Thinking | ✅ |
| Uses Code Blocks | ✅ |

**Instruction Style**:
- Must: 224 times
- Should: 54 times
- Never: 66 times
- Always: 86 times

**Common XML Tags**: <example>, <thinking>, <key>, <quickedit>, <div>


### 6.8 Devin

| Feature | Value |
|---------|-------|
| Prompt Count | 6 |
| Average Length | 26,897 characters |
| Uses XML | ✅ |
| Uses Markdown | ✅ |
| Uses Examples | ❌ |
| Uses Thinking | ✅ |
| Uses Code Blocks | ❌ |

**Instruction Style**:
- Must: 87 times
- Should: 111 times
- Never: 63 times
- Always: 29 times

**Common XML Tags**: <message_user>, <old_str>, <new_str>, <report_environment_issue>, <open_file>


## 7. Common Prompt Components

| Component | Coverage |
|-----------|----------|
| Formatting | 91.5% |
| Examples | 90.5% |
| Tool Use | 85.8% |
| Role Definition | 84.4% |
| Capabilities | 82.9% |
| Context | 80.1% |
| Guidelines | 74.9% |
| Safety | 46.4% |
| Limitations | 41.7% |
| Privacy | 13.7% |


## 8. Summary: System Prompt Writing Guide

### 8.1 Recommended Structure

```
1. Role Definition (Role Definition)
   - Clearly state identity and purpose
   - Use "You are..." opening

2. Capabilities (Capabilities)
   - List what can be done
   - Explain areas of expertise

3. Limitations (Limitations)
   - Clearly state what cannot be done
   - Explain boundary conditions

4. Guidelines (Guidelines)
   - Specific behavior guidance
   - Response format requirements

5. Examples (Examples)
   - 2-3 typical examples
   - Include positive/negative contrasts

6. Safety Rules (Safety)
   - Content restrictions
   - Refusal scenarios
```

### 8.2 Format Recommendations

1. **Use XML Tags**: Structure content for easy parsing
2. **Use Markdown**: Clear header hierarchy
3. **Provide Examples**: Use specific examples to illustrate expected behavior
4. **Layered Instructions**: Distinguish between strong/medium/weak instructions

### 8.3 Length Recommendations

- **Simple Tasks**: 1,000 - 5,000 characters
- **Medium Complexity**: 5,000 - 15,000 characters
- **Complex Tasks**: 15,000 - 50,000 characters
- **Super Complex (e.g., Coding)**: 50,000+ characters

### 8.4 Considerations

1. ❌ Avoid excessive verbosity and repetition
2. ❌ Avoid contradictory instructions
3. ✅ Priorities must be clear
4. ✅ Edge cases must be explained
5. ✅ Regular updates and iteration

---
*Report generated: 2025-12-10 20:31:46*
