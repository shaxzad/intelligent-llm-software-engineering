# Preliminary Research Questions

## 1. Purpose of the Research Questions

Research questions provide direction for the investigation and help define what the research intends to examine.

The current research topic is:

**An Intelligent LLM-Based Framework for Automated Software Testing, Bug Detection, and Program Repair**

At this stage, the proposed framework and research gap have not yet been finalized. Therefore, the research questions in this document are preliminary.

The purpose of these questions is to guide:

- The literature review.
- Research gap identification.
- Methodology development.
- Experimental design.
- Prototype development.
- Evaluation of the proposed framework.

The research questions may be narrowed, combined, or revised after reviewing existing academic research.

---

## 2. Primary Research Question

The primary research question is:

> **RQ1: How can Large Language Model-based reasoning be integrated with automated software testing, bug detection, program repair, and validation mechanisms to support the development of a reliable intelligent software engineering framework?**

This question focuses on the overall integration of LLM capabilities with software engineering processes.

The research will investigate not only whether LLMs can generate tests or code patches, but also how their outputs can be systematically evaluated and validated.

---

## 3. Research Question: Automated Software Testing

> **RQ2: How effectively can Large Language Models support the generation of software test cases?**

This question investigates the ability of LLM-based approaches to assist with automated software testing.

The investigation may consider:

- Whether generated tests execute successfully.
- Whether generated tests contain meaningful assertions.
- Test coverage.
- Fault detection capability.
- The ability to generate tests for different types of software behavior.

The final evaluation criteria will be determined during the methodology design phase.

---

## 4. Research Question: Bug Detection and Analysis

> **RQ3: To what extent can LLM-based approaches assist in identifying and analyzing software defects?**

This question investigates whether LLMs can provide useful assistance during bug detection and analysis.

The research may examine:

- Identification of potential defects.
- Analysis of failing tests.
- Interpretation of error messages.
- Analysis of relevant source code.
- Explanation of possible causes of software failures.

An important aspect of this question is distinguishing between plausible AI-generated explanations and explanations supported by available software evidence.

---

## 5. Research Question: Program Repair

> **RQ4: How effectively can Large Language Models generate candidate program repairs for identified software defects?**

This question investigates the ability of LLM-based systems to generate modifications intended to repair faulty software.

The research may examine:

- Whether generated patches compile or execute successfully.
- Whether generated patches address the observed failure.
- Whether generated patches pass relevant tests.
- The number of candidate patches required before obtaining an acceptable result.

A generated patch will not automatically be considered correct merely because it compiles or passes a limited set of tests.

---

## 6. Research Question: Automated Validation

> **RQ5: How can automated validation mechanisms be used to evaluate the correctness and reliability of LLM-generated tests and program repairs?**

This question focuses on one of the central concerns of the proposed research direction: validation.

Possible validation mechanisms may include:

- Test execution.
- Regression testing.
- Compilation checks.
- Static analysis.
- Additional generated tests.
- Behavioral checks.
- Comparison with known expected outcomes.

The literature review will help determine which validation mechanisms are appropriate for the selected research scope.

---

## 7. Research Question: Comparative Evaluation

> **RQ6: How does the proposed LLM-based framework perform compared with selected baseline approaches?**

This question focuses on experimental evaluation.

The final baseline approaches will be selected based on:

- Existing research.
- Available tools.
- Selected datasets or benchmarks.
- Research scope.
- Reproducibility requirements.

Potential evaluation dimensions may include:

- Effectiveness.
- Correctness.
- Reliability.
- Test coverage.
- Fault detection capability.
- Program repair success.
- Execution time.
- Computational or inference cost.

The final metrics must be defined before conducting experiments.

---

## 8. Relationship Between the Research Questions

The preliminary research questions are related through the following workflow:

```text
RQ2
Automated Test Generation
        │
        ▼
RQ3
Bug Detection and Analysis
        │
        ▼
RQ4
Candidate Program Repair
        │
        ▼
RQ5
Automated Validation
        │
        ▼
RQ6
Comparative Evaluation
        │
        ▼
RQ1
Integrated Intelligent Framework
```

The workflow is conceptual and may be modified as the research scope becomes more focused.

---

## 9. Research Question Refinement

The current set of research questions is intentionally broad because the research is still in the foundation stage.

After the literature review, the questions will be evaluated using the following criteria:

1. **Relevance** — Does the question address an important software engineering problem?
2. **Researchability** — Can the question be investigated using available methods and data?
3. **Measurability** — Can the results be evaluated using defined metrics?
4. **Feasibility** — Can the investigation reasonably be completed within the scope of a Master's degree?
5. **Originality** — Does the question address an evidence-based research gap?
6. **Reproducibility** — Can other researchers reproduce or verify the experimental process?

Questions that are too broad or unsupported by the literature will be refined or removed.

---

## 10. Current Status

The following research questions are currently considered preliminary:

- RQ1 — Integrated intelligent software engineering framework.
- RQ2 — LLM-assisted automated test generation.
- RQ3 — LLM-assisted bug detection and analysis.
- RQ4 — LLM-based candidate program repair.
- RQ5 — Automated validation of AI-generated artifacts.
- RQ6 — Comparative evaluation.

These questions do not yet represent the final research design.

The literature review will determine which questions provide the strongest and most achievable direction for the Master's research.

---

## 11. Next Step

The next document will define the preliminary research objectives.

File:

`docs/05-research-objectives.md`

The objectives will be mapped directly to the preliminary research questions and will later be refined based on the literature review and final research scope.
