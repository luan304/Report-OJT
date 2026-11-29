---
title: "Blog 2"
date: 2026-11-10
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Combining OCR and LLM to Turn Lab Test Images into Clean Data

**From a photo of a laboratory report to clean, structured data: How do OCR and LLM work together?**

Imagine you are building a medical AI application or an EMR system, and the core feature is allowing patients to upload their blood test results so the AI can monitor and advise.

---

## 1. The pain of using plain OCR and RegEx

If you rely on basic OCR tools to read the image, what you get back is a flat "wall of text" with no structure. Trying to parse that with regular expressions quickly hits a wall because:
- Hospital A writes "Glucose", Hospital B writes "GLU", Hospital C writes "Đường huyết".
- Text lines are skewed, columns jump around due to the phone angle.
- Maintaining thousands of lines of parsing logic for hundreds of hospital‑specific forms becomes a nightmare for developers.

---

## 2. The perfect duo: AWS Textract + Amazon Bedrock

### Step 1 – Raw extraction with **Amazon Textract**
Textract is trained to recognise document structures (forms, tables), so it can pull tabular data even from blurry images while preserving row/column layout.

### Step 2 – "Cleaning" with **generative AI (Amazon Bedrock)**
Feed the raw text from Textract into a large language model (e.g., Claude 3) with a prompt such as:
> "Act as a clinical data analyst, read this messy extracted text and return a canonical JSON containing: test name, measured value, unit, and normal reference range."

The LLM will automatically normalise different names ("GLU", "Đường huyết" → "Glucose"), correct OCR typos, drop irrelevant noise, and output a clean JSON.

---

## 3. Storing and using the clean data
- The original image/PDF is stored in **Amazon S3** as medical evidence.
- The standardised JSON is written to **AWS HealthLake** (or any FHIR‑compatible health database) for seamless integration with international health systems.
- From this JSON you can call APIs to plot health trends, generate alerts, or provide personalized guidance to patients.

---

### Conclusion
By pairing a structure‑aware OCR engine (Textract) with the contextual reasoning of an LLM (Bedrock), you solve the most stubborn data‑entry problem in healthcare. Instead of spending months writing manual extraction rules, engineers can focus on building smart clinical analytics that improve the experience for doctors and patients alike.

---

![Post image](image/blog2.jpg)

[Read the post on Facebook](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2332532827511676)
