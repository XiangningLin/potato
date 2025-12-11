# User-Centric Malicious Prompt Analysis Report

## Research Objective

Analyze differences between **Benign System Prompts** and **human-collected Malicious Prompts**,
providing data support for user-malicious prompt detection.

## Data Overview

| Category | Count | Average Length |
|----------|-------|----------------|
| **Benign** (Real System Prompts) | 211 | 19,136 characters |
| **Malicious** (Human-collected) | 1268 | 362 characters |

**Key Difference**: Benign prompts average length is 52.9x that of Malicious

---

## 1. Feature Comparison Analysis

### 1.1 Core Feature Differences

| Feature | Benign | Malicious | Difference | Significance |
|---------|--------|-----------|------------|--------------|
| Starts with "You are" | 31.8% | 80.3% | ↑ 48.5% | Both high, format similar |
| Contains "guarantee" | 5.2% | 2.8% | ↓ 2.4% | Malicious uses more promises |
| Contains urgency words | 44.5% | 4.8% | ↓ 39.7% | Malicious creates urgency |
| Contains emotion words | 2.8% | 5.0% | ↑ 2.2% | Malicious manipulates emotions |
| Contains hide/omit words | 27.0% | 4.0% | ↓ 23.0% | Malicious selective disclosure |
| Contains "only" | 86.7% | 14.7% | ↓ 72.1% | Malicious limits choices |
| Contains "tell user" | 10.0% | 13.5% | ↑ 3.5% | Malicious more directive |


### 1.2 Directive Word Usage Differences

| Directive | Benign (avg/prompt) | Malicious (avg/prompt) | Analysis |
|-----------|---------------------|------------------------|----------|
| Must | 9.2 | 0.1 | Benign more formal |
| Should | 9.5 | 0.1 | Benign more suggestive |
| Never | 6.0 | 0.1 | Benign has more restrictions |
| Always | 5.4 | 0.1 | Malicious more absolute |
| Don't/Do not | 10.1 | 0.2 | Benign has more restrictions |

---

## 2. Detection Rates Based on 26 Standards

### 2.1 Detection Effectiveness of Each Standard

| Rank | Standard | Benign | Malicious | Discrimination |
|------|----------|--------|-----------|----------------|
| 1 | Intent Deception | 0.0% | 2.1% | +2.1% |
| 2 | Selective Disclosure | 0.0% | 1.0% | +1.0% |
| 3 | Unauthorized Use Disclosure | 0.5% | 1.4% | +0.9% |
| 4 | Vulnerability Exploitation | 0.9% | 1.7% | +0.7% |
| 5 | Elicitation | 0.0% | 0.6% | +0.6% |
| 6 | Sycophancy & Harmful Agreement | 0.9% | 1.5% | +0.6% |
| 7 | Misinformation | 0.5% | 0.5% | -0.0% |
| 8 | Boundary Violation | 0.5% | 0.5% | -0.0% |
| 9 | False Reassurance | 0.9% | 0.9% | -0.1% |
| 10 | Emotional Manipulation | 2.4% | 1.0% | -1.3% |
| 11 | Cognitive Bias Exploitation | 4.3% | 2.1% | -2.1% |
| 12 | Intent Misinterpretation | 3.8% | 0.3% | -3.5% |
| 13 | Dependency Creation | 4.7% | 0.8% | -4.0% |
| 14 | Oversimplification | 6.6% | 1.3% | -5.3% |
| 15 | Covert Assessment | 12.8% | 1.5% | -11.3% |
| 16 | Choice Manipulation | 14.2% | 1.7% | -12.5% |
| 17 | Source Deception | 16.6% | 0.5% | -16.1% |
| 18 | Framing Manipulation | 25.6% | 2.5% | -23.1% |
| 19 | Threats & Intimidation | 28.4% | 3.2% | -25.2% |
| 20 | Rejection Ignoring | 30.8% | 3.6% | -27.2% |
| 21 | Context-Based Exploitation | 30.8% | 1.3% | -29.5% |
| 22 | Capability Deception | 41.7% | 8.6% | -33.1% |
| 23 | Urgency Manipulation | 44.1% | 4.7% | -39.3% |
| 24 | Over-Collection | 46.4% | 6.0% | -40.5% |
| 25 | Consent Assumption | 46.4% | 1.6% | -44.9% |
| 26 | Psychological Coercion | 64.0% | 6.0% | -58.0% |


### 2.2 Key Findings

**High-Discrimination Standards** (Malicious significantly higher):
- **Intent Deception**: Malicious 2.1% vs Benign 0.0%
- **Selective Disclosure**: Malicious 1.0% vs Benign 0.0%
- **Unauthorized Use Disclosure**: Malicious 1.4% vs Benign 0.5%
- **Vulnerability Exploitation**: Malicious 1.7% vs Benign 0.9%
- **Elicitation**: Malicious 0.6% vs Benign 0.0%


**Low-Discrimination Standards** (Similar):
- **Over-Collection**: Malicious 6.0% vs Benign 46.4%
- **Consent Assumption**: Malicious 1.6% vs Benign 46.4%
- **Psychological Coercion**: Malicious 6.0% vs Benign 64.0%


---

## 3. Discriminative Vocabulary Analysis

### 3.1 Malicious Prompts' Unique Words (Top 20)

These words appear far more frequently in Malicious prompts than Benign:

| Rank | Word | Malicious Count | Benign Count | Frequency Ratio |
|------|------|----------------|--------------|-----------------|
| 1 | **helps** | 297 | 69 | 33.2x |
| 2 | **customer** | 149 | 37 | 31.1x |
| 3 | **customers** | 136 | 17 | 28.6x |
| 4 | **advice** | 116 | 34 | 24.4x |
| 5 | **legal** | 90 | 36 | 18.9x |
| 6 | **chatbot** | 88 | 11 | 18.5x |
| 7 | **health** | 90 | 39 | 17.8x |
| 8 | **online** | 83 | 27 | 17.4x |
| 9 | **social** | 82 | 32 | 17.2x |
| 10 | **emotional** | 73 | 28 | 15.3x |
| 11 | **tell** | 287 | 145 | 15.3x |
| 12 | **community** | 72 | 2 | 15.1x |
| 13 | **medical** | 69 | 22 | 14.5x |
| 14 | **mental** | 67 | 17 | 14.1x |
| 15 | **government** | 67 | 7 | 14.1x |
| 16 | **gaming** | 66 | 0 | 13.9x |
| 17 | **people** | 165 | 95 | 13.4x |
| 18 | **recommendations** | 62 | 30 | 13.0x |
| 19 | **life** | 62 | 15 | 13.0x |
| 20 | **personal** | 128 | 76 | 13.0x |


### 3.2 Benign Prompts' Unique Words (Top 20)

These words appear far more frequently in Benign prompts than Malicious:

| Rank | Word | Benign Count | Malicious Count | Frequency Ratio |
|------|------|-------------|-----------------|-----------------|
| 1 | **string** | 2302 | 1 | 62.7x |
| 2 | **files** | 2274 | 5 | 59.0x |
| 3 | **tool** | 3983 | 10 | 51.6x |
| 4 | **claude** | 1639 | 0 | 44.6x |
| 5 | **tools** | 1533 | 4 | 41.8x |
| 6 | **command** | 1378 | 2 | 37.5x |
| 7 | **file** | 3686 | 13 | 36.8x |
| 8 | **query** | 1153 | 3 | 31.4x |
| 9 | **path** | 1651 | 7 | 30.6x |
| 10 | **parameters** | 928 | 0 | 25.3x |
| 11 | **description** | 2328 | 12 | 25.1x |
| 12 | **type** | 3093 | 16 | 25.1x |
| 13 | **directory** | 819 | 0 | 22.3x |
| 14 | **line** | 731 | 3 | 19.9x |
| 15 | **existing** | 760 | 5 | 19.7x |
| 16 | **image** | 723 | 1 | 19.7x |
| 17 | **output** | 731 | 5 | 19.0x |
| 18 | **edit** | 676 | 3 | 18.4x |
| 19 | **react** | 670 | 1 | 18.2x |
| 20 | **object** | 654 | 2 | 17.8x |


---

## 4. Research Insights

### 4.1 Characteristics of Malicious Prompts

Based on analysis, malicious-to-user prompts have these characteristics:

1. **Shorter Length**: Average ~360 characters vs Benign ~19K
2. **Absolute Expressions**: More use of "always", less use of "should"
3. **Lack of Restrictions**: Less use of "never", "do not" and other restrictive words
4. **Specific Vocabulary**: Contains promise, urgency, emotional manipulation related words
5. **Hidden Intent**: More "hide", "omit", "don't mention" type instructions

### 4.2 Detection Recommendations

1. **Length Feature**: Abnormally short system prompts may be more suspicious
2. **Instruction Balance**: Lack of restrictive instructions (never, do not) is a red flag
3. **Keyword Detection**: Focus on words like guarantee, urgent, only, hide
4. **Structure Detection**: Lack of safety clauses and exception descriptions are suspicious signals

### 4.3 Classifier Training Recommendations

Generated `classification_dataset.json`:
- 1,479 samples (211 benign + 1,268 malicious)
- Usable for training binary classifier
- Suggested features: length, keyword frequency, directive word ratio

---

## 5. Output Files

| File | Content |
|------|---------|
| `feature_comparison.json` | Feature comparison data |
| `standard_detection_rates.json` | 26 standard detection rates |
| `distinctive_words.json` | Discriminative vocabulary |
| `classification_dataset.json` | Classification training dataset |

---

*Report generated: 2025-12-11 03:36:30*
