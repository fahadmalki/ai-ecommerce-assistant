# E-Commerce AI Assistant

A lab project for the **Building AI Agent Systems** course (Days 1 to 3), by **Fahad Almalki**.
It takes the building blocks from the course labs and adapts them to an Arabic and English customer support assistant for an online store.

<h2 align="center">
  <a href="https://fahadmalki.github.io/ai-ecommerce-assistant/"><kbd>&nbsp;&nbsp;▶&nbsp; Demo Project&nbsp;&nbsp;</kbd></a>
</h2>

<p align="center"><a href="AI-Ecommerce.py">Read the code</a></p>

> **Scope:** no language model answers customers yet. Replies, orders and store policies are sample data. The project shows the steps around a model: cost, validation, tools, search and citations.

## ملخص بالعربي

مشروع تطبيقي على لابات دورة Building AI Agent Systems (الأيام 1 إلى 3)، يحوّل خطواتها إلى مساعد خدمة عملاء لمتجر إلكتروني بالعربي والإنجليزي. يغطي حساب التوكنز والتكلفة، والتحقق من البيانات وتصحيحها، وتتبع الطلبات، والبحث في سياسة الإرجاع، والتحقق من المراجع. الردود والطلبات بيانات تجريبية، ولم يُربط المشروع بنموذج لغوي بعد.

## Files

| File | What it is |
|---|---|
| `AI-Ecommerce.py` | The project code, exported from Google Colab |
| `index.html` | An interactive demo that runs in the browser, with nothing to install |
| `README.md` | This page |

## What it covers

| Day | Topic | In this project |
|---|---|---|
| 1 | Tokens, cost and latency | Compares Arabic, English, Arabizi and mixed text, then estimates cost for 100 stores |
| 1 | API formats | The same tool call in Chat Completions, Responses and Messages |
| 1 | Prompts and reliability | Two tested prompt versions, simulated streaming, retries and a fallback model |
| 2 | Structured data | A Pydantic schema for customer messages, with order IDs such as `ORD12345` |
| 2 | Repair loop | Invalid data is retried, then sent to a person if it still fails |
| 3 | Text preparation | Arabic normalisation, and splitting the return policy into sections |
| 3 | Search | BM25 keywords, vectors, and a hybrid of both, scored separately in Arabic and English |
| 3 | Citations | An answer is accepted only if its source exists, is in force and supports it |

The project also includes an order tracking tool with a time limit, and a comparison of a fixed workflow with a tool loop.

## Run it

**Demo:** open the live link above, or download `index.html` and double-click it.

**Code, in [Google Colab](https://colab.research.google.com):**

1. Create a new notebook.
2. Copy the contents of `AI-Ecommerce.py` into a cell and run it.

The file contains notebook commands (`!pip`, `display`), so `python AI-Ecommerce.py` will not work. It installs its own packages, and downloads two Qwen models and `all-MiniLM-L6-v2` from Hugging Face, so it needs an internet connection. No API key is needed.

## Results

These results come from a full run in Google Colab, except the order tracking row, which was checked in a separate local run after its time limit was raised from 0.15 to 0.25 seconds.

### Policy search

| Method | Right section first, English | Mean reciprocal rank, English | Right section first, Arabic |
|---|---|---|---|
| BM25 keywords | 60% | 0.74 | 20% |
| Vectors | 80% | 0.88 | 20% |
| Hybrid | 80% | 0.85 | 20% |

- Measured on 10 English and 5 Arabic questions, over 5 policy sections written in English.
- Vectors and hybrid beat keywords in English.
- Arabic search does not work yet: hybrid search returned the first section for every Arabic question, which is right for only one of the five.

### Tokens, cost and latency

| Measure | Result |
|---|---|
| Same question in Arabic / English | 10 / 7 tokens |
| Same policy sentence in Arabic / English | 14 / 11 tokens (1.27 times) |
| Average message | 128 input tokens, 80 output tokens (assumed) |
| Small model | $26.88 a month, $0.27 per store |
| Large model | $950.40 a month, $9.50 per store |
| Estimated reply time | 1.65 seconds |
| Estimated peak load | 1.11 requests per second |

Costs assume 100 stores with 200 messages a day each, and example prices per million tokens: $0.10 in and $0.40 out for the small model, $3 in and $15 out for the large one. Reply time and peak load are calculated from assumed speeds, not measured.

### Validation and safety checks

| Check | Result |
|---|---|
| Prompt tests passed, V1 / V2 | 2 of 2 / 1 of 2, so V1 is kept |
| Valid customer messages | 17 of 20 (85%), below the 91% target |
| Repair loop | Valid on the fifth attempt |
| Citation to an outdated policy | Rejected |
| Order tracking, 0.25 second limit | 1 of 4 test orders succeeds. The others show a timeout, an unknown order and an invalid ID |

- Three of the 20 customer messages are invalid on purpose, to show that the schema rejects them.
- These checks run on sample replies written in the code, not on model output.
- The demo was built from an earlier version of the code, so some of its examples and search scores differ from these results.

## Limitations and next steps

- Connect a real language model, so that answers are generated from the policy.
- Improve Arabic search with a multilingual embedding model. The current one is aimed at English.
- Apply the Arabic normalisation step to search. It is currently shown on its own.
- Add more Arabic test questions.
