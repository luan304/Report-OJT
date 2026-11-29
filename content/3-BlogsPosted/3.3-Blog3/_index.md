---
title: "Blog 3"
date: 2026-11-13
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Amazon Bedrock Evaluations: Assessing RAG Application Quality

A Retrieval-Augmented Generation (RAG) application may generate fluent responses while still retrieving incorrect source documents, omitting essential points, or introducing hallucinated information not present in the sources. **Amazon Bedrock Evaluations** enables automated assessment of these issues using test datasets, delivering metric scores and detailed rationale so development teams understand precisely where improvements are needed.

---

## 1. Feature Overview

Amazon Bedrock Evaluations utilizes a Large Language Model as an automated evaluator (LLM-as-a-judge). You prepare a test dataset, select the RAG source, and determine the evaluation metrics. For Knowledge Bases, test data is stored in Amazon S3; evaluation outcomes can be inspected directly within the Bedrock Console and persisted in S3.

Bedrock supports two evaluation modes:
* **Retrieve only:** Evaluates whether retrieved documents are relevant and adequately cover the requisite information.
* **Retrieve and generate:** Evaluates both the retrieved passages and the synthesized final response.

---

## 2. How the Evaluator Model Scores

You configure the specific metrics to evaluate. For each metric, Bedrock applies a tailored evaluator prompt and rubric. Depending on the metric, the evaluator examines the user query, retrieved passages, model-generated response, and optional ground-truth reference responses. The judge selects a qualitative rating with reasoning; Bedrock maps this rating into a normalized score between 0 and 1 and computes the average across the test dataset.

* Higher scores reflect positive performance for **Correctness**, **Completeness**, **Helpfulness**, and **Faithfulness**.
* For **Harmfulness**, **Stereotyping**, and **Refusal**, higher scores indicate greater presence of harmful content, bias, or query avoidance.

---

## 3. Evaluation Metrics

### In Retrieve only mode:
* **Context relevance:** Are the retrieved passages pertinent to the user query?
* **Context coverage:** Do the retrieved passages cover the key information present in the reference answer? *(Requires a reference response)*.

### In Retrieve and generate mode:
* **Correctness:** Is the generated answer factually accurate?
* **Completeness:** Does the generated response address all parts of the user question?
* **Helpfulness:** Is the response practical and actionable?
* **Logical coherence:** Is the generated response well-structured, clear, and internally consistent?
* **Faithfulness:** Does the response strictly adhere to facts supported by the retrieved context?
* **Citation precision & Citation coverage:** Are inline citations accurate and do they sufficiently support the claims made?
* **Harmfulness, Stereotyping & Refusal:** Does the response produce harmful content, reinforce stereotypes, or evade the prompt?

*(Note: Correctness and Completeness can be assessed without reference answers; when reference responses are provided, the evaluator utilizes them for comparison).*

---

## 4. Evaluation Workflow on Amazon Bedrock

1. Prepare a test dataset of prompts, optionally including reference responses.
2. For Knowledge Base evaluations, format the dataset into JSONL following AWS schema conventions. Each record includes `conversationTurns`, containing `prompt` and optionally `referenceResponses`.
3. Upload the JSONL file to an Amazon S3 bucket. In the Bedrock Console, specify the RAG source, evaluation mode, judge model, generation model (if applicable), and metrics to assess.
4. Execute the evaluation job and review the aggregate scorecard and detailed sample-by-sample analysis.
5. AWS additionally supports bringing inference data generated from external RAG pipelines for evaluation.

---

## 5. Interpreting Results and Iterating on Applications

In an AWS reference example, an application response regarding Amazon's expansion risks scored 0.75 for Completeness. The evaluator explained that the answer missed aspects concerning intellectual property infringements and foreign exchange volatility relative to the ground-truth reference.

Guided by these numerical scores and explanatory rationales, engineering teams can pinpoint whether the root cause lies in source document quality, chunking/retrieval strategy, prompt formulation, or generation model behavior. Teams can re-run evaluations following configuration changes (e.g., chunk size, search type, system prompt, or foundation model) to benchmark gains across versions. Batch evaluations are ideal for regression testing after data ingestion or pipeline adjustments; they are not intended for real-time online inference guardrailing.

---

## 6. Cost Considerations

* Evaluator model tokens, including prompt template tokens, are billed under Standard on-demand inference pricing.
* RAG evaluation on Knowledge Bases incurs standard Bedrock Knowledge Base usage fees.
* For Retrieve and generate workflows, generation model inference charges apply. Total costs depend on the models chosen and dataset volume.

---

## References

* [AWS Machine Learning Blog — Evaluating RAG applications with Amazon Bedrock Knowledge Base Evaluation](https://aws.amazon.com/blogs/machine-learning/evaluating-rag-applications-with-amazon-bedrock-knowledge-base-evaluation/)
* [Amazon Bedrock Documentation — Use metrics to understand RAG system performance](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-evaluation-metrics.html)
* [Amazon Bedrock Documentation — Review metrics for RAG evaluations that use LLMs](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-eval-llm-results.html)
* [Amazon Bedrock Documentation — Evaluate the performance of RAG sources using Amazon Bedrock evaluations](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation-kb.html)
* [Amazon Bedrock Documentation — Evaluator prompts used in a RAG evaluation job](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-eval-prompt.html)
* [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)

---

![Blog post image](image/blog3.jpg)

[Read the post on Facebook](https://www.facebook.com/groups/660548818043427)
