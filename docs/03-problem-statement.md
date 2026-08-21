# Problem Statement

## 1. Introduction

Software testing, bug detection, debugging, and program repair are essential activities in the software development and maintenance process. Developers must identify failures, investigate their causes, modify faulty code, and verify that the resulting changes do not introduce additional defects.

Although a variety of automated software engineering techniques exist, these activities can still require substantial human effort and technical expertise. Different tools may be used independently for test generation, static analysis, defect detection, fault localization, and program repair.

Recent advances in Large Language Models have created new opportunities for supporting software engineering tasks. LLMs can analyze source code, interpret natural language, generate test cases, explain potential defects, and propose candidate program repairs.

However, the ability to generate a plausible output does not guarantee that the output is correct, reliable, or useful in a real software engineering environment.

---

## 2. Core Problem

A central challenge in applying Large Language Models to software engineering is the reliability of AI-generated outputs.

An LLM may generate:

- Test cases that execute successfully but provide limited fault detection capability.
- Incorrect or incomplete interpretations of software defects.
- Plausible explanations that do not represent the actual root cause.
- Candidate patches that compile successfully but do not correctly repair the defect.
- Modifications that pass existing tests while introducing unintended behavior.

Therefore, simply using an LLM to generate tests, identify bugs, or produce code patches is insufficient for developing a reliable AI-assisted software engineering system.

AI-generated outputs require systematic evaluation and validation.

---

## 3. Fragmented Software Engineering Workflow

Software testing, bug detection, and program repair are closely connected activities.

A typical debugging and repair workflow may involve:

```text
Software Failure
       ↓
Failure Reproduction
       ↓
Test Execution
       ↓
Bug Detection
       ↓
Fault Analysis
       ↓
Root Cause Investigation
       ↓
Candidate Patch Generation
       ↓
Patch Validation
       ↓
Developer Review
```

However, these activities may be supported by separate tools and techniques.

For example:

- A testing tool may generate or execute tests.
- A static analysis tool may identify potential code issues.
- An LLM may provide an explanation of a failure.
- A separate system may generate a candidate patch.
- Another process may validate whether the patch passes the available tests.

The challenge is not only to apply AI independently to each task, but to investigate how selected capabilities can be integrated into a coordinated and verifiable workflow.

---

## 4. Reliability and Validation Challenge

A significant challenge for LLM-assisted software engineering is determining whether an AI-generated output should be trusted.

For example, consider an LLM-generated program repair.

```text
Buggy Program
      ↓
LLM Generates Patch
      ↓
Patch Compiles Successfully
      ↓
Existing Tests Pass
```

Passing the available tests may indicate that the patch is compatible with the current test suite. However, this alone does not necessarily demonstrate that the underlying software defect has been correctly resolved.

The available tests may:

- Have incomplete coverage.
- Fail to represent important edge cases.
- Be insufficient to detect unintended behavior.
- Not capture the complete intended software specification.

This creates a need to investigate stronger mechanisms for evaluating and validating AI-generated software artifacts.

---

## 5. Preliminary Research Problem

Based on the current research direction, the preliminary problem can be stated as follows:

> **Large Language Models have the potential to assist with software testing, bug analysis, and program repair, but AI-generated outputs may be unreliable, incomplete, or incorrect. Existing software engineering activities may also be addressed using separate tools and workflows. There is therefore a need to investigate how LLM-based reasoning can be systematically combined with automated testing, defect analysis, program repair, and validation mechanisms to support a more reliable intelligent software engineering workflow.**

This statement represents the current research direction.

It does not yet claim that no existing solution or framework addresses this problem.

A systematic literature review is required before making any claim regarding novelty or identifying the final research gap.

---

## 6. Research Challenge

The main research challenge is to determine how an intelligent software system can use LLM-based capabilities while reducing reliance on unverified AI-generated outputs.

The proposed direction is to investigate a workflow in which:

1. Software code or a failure is provided to the system.
2. The system analyzes the available software context.
3. Test cases are generated, selected, or executed.
4. Failures and potential defects are analyzed.
5. The LLM assists with reasoning about the possible cause of the defect.
6. Candidate program repairs are generated.
7. Generated patches are automatically validated.
8. Results are evaluated before being presented for developer review.

The final workflow may change as the research progresses.

---

## 7. Key Research Concerns

The research will investigate several important concerns.

### 7.1 Correctness

Can an LLM-generated test, diagnosis, or patch correctly address the intended software problem?

### 7.2 Reliability

How consistently does the system produce useful results across different software defects and projects?

### 7.3 Validation

What automated mechanisms can be used to evaluate generated tests and program repairs?

### 7.4 Effectiveness

How effectively does the proposed approach perform compared with selected baseline approaches?

### 7.5 Practical Usefulness

Can the framework provide useful support to software developers without requiring them to trust AI-generated outputs without verification?

---

## 8. Proposed Problem Formulation

The preliminary problem formulation for this research is:

> **How can Large Language Model-based reasoning be integrated with automated software testing, bug detection, program repair, and validation mechanisms to develop and evaluate an intelligent software engineering framework that supports the generation and systematic verification of AI-assisted software artifacts?**

This formulation will be refined after:

- Reviewing existing academic literature.
- Identifying existing approaches and frameworks.
- Comparing their capabilities and limitations.
- Selecting an appropriate research scope.
- Identifying a defensible research gap.

---

## 9. Scope and Boundaries

The current research direction focuses primarily on source-code-level software engineering tasks:

- Automated software testing.
- Bug detection and analysis.
- Candidate patch generation.
- Automated patch validation.

The research does not currently aim to solve every type of software defect or fully automate the complete software development lifecycle.

The framework is expected to function as an **AI-assisted software engineering system**, where generated outputs are evaluated through software engineering mechanisms and may ultimately be reviewed by a human developer.

The final scope, programming language, benchmark, datasets, LLMs, and evaluation environment will be determined during the research design phase.

---

## 10. Current Research Status

At this stage, the problem statement is **preliminary**.

The research has established:

- The research area.
- The background and motivation.
- The general problem direction.
- The importance of validation and reliability.

The research has **not yet established**:

- The final research gap.
- A verified claim of novelty.
- The final methodology.
- The specific datasets or benchmarks.
- The final system architecture.
- The final research questions.

These elements must be supported by a structured literature review and subsequent research design.

---

## 11. Next Step

The next step is to define the **preliminary research questions** in greater detail.

File:

`docs/04-research-questions.md`

These questions will guide the literature review and later be refined based on evidence from existing research.
