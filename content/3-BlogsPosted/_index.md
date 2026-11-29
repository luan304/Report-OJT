---
title: "Blogs Posted"
date: 2026-11-20
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Throughout the internship, I actively researched and synthesized technical expertise in Cloud Computing and Generative AI on AWS, authoring and publishing technical articles shared with the [AWS Study Group VN](https://www.facebook.com/groups/660548818043427) community.

Below is the summary of the published blog posts:

---

### [Blog 1: Amazon Bedrock: How to Build and Integrate Generative AI into Healthcare Consulting Assistants?](3.1-blog1/)
* **Topic:** Applying Generative AI and Foundation Models in digital healthcare.
* **Overview:** Explores the architecture of an intelligent medical assistant powered by Amazon Bedrock, AWS HealthLake, Amazon Athena, AWS Lambda, and S3. Explains how AI interprets patient questions, generates optimized FHIR-compliant queries, correlates health records, and crafts personalized recommendations while adhering strictly to healthcare compliance standards (HIPAA).

---

### [Blog 2: Combining OCR and LLM to Turn Lab Test Images into Clean Data](3.2-blog2/)
* **Topic:** Intelligent Document Processing (IDP) combining OCR and LLMs.
* **Overview:** Addresses the challenge of extracting structured data from varied, noisy, or skewed medical lab test images. Details a robust two-stage pipeline: extracting table layout and raw text with Amazon Textract, followed by context-aware data normalization and typo correction using Amazon Bedrock (Claude 3) to produce clean, FHIR-ready JSON stored in AWS HealthLake.

---

### [Blog 3: Amazon Bedrock Evaluations: Assessing RAG Application Quality](3.3-blog3/)
* **Topic:** Testing, measuring, and benchmarking Retrieval-Augmented Generation (RAG) systems.
* **Overview:** Introduces Amazon Bedrock Evaluations using the LLM-as-a-judge paradigm. Details the two evaluation modes (*Retrieve only* and *Retrieve and generate*), breaks down essential quality metrics (Context relevance, Completeness, Faithfulness, Correctness, etc.), and outlines the end-to-end workflow for dataset preparation, result interpretation, and iterative RAG optimization.
