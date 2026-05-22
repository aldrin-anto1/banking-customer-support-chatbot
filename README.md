# Banking Customer Support Chatbot with RAG, Ticket Classification, and Priority Prediction

## Project Overview

This project is an AI-powered banking customer support chatbot that automates customer query handling using a combination of traditional machine learning and large language models.

The system performs four major tasks:

1. Classifies the incoming customer query into a business category such as fraud, loan query, card issue, or account access.
2. Predicts the operational priority level (Low, Medium, High, Critical).
3. Retrieves relevant banking FAQs using Retrieval-Augmented Generation (RAG).
4. Generates a professional response using Google's FLAN-T5 model.

This project simulates a production-grade customer support workflow used in banking and financial services.


## Architecture

Customer Query
→ Ticket Classification Model
→ Priority Prediction Model
→ FAISS Vector Search
→ FLAN-T5 LLM
→ Final Customer Response

---

## Features

- Retrieval-Augmented Generation (RAG)
- Ticket Classification
- Priority Prediction
- Banking FAQ Knowledge Base
- Conversation Memory
- Open-source LLM (FLAN-T5)
- Google Colab Compatible


### Ticket Classification
Predicts categories such as:
- Fraud
- Card Issue
- Loan Query
- Account Access
- KYC
- Account Information

### Priority Prediction
Predicts:
- Low
- Medium
- High
- Critical

### Algorithms Used
- TF-IDF Vectorization
- Logistic Regression

---

## RAG Pipeline

1. Banking FAQ questions are converted into embeddings using `all-MiniLM-L6-v2`.
2. Embeddings are stored in FAISS.
3. Relevant documents are retrieved.
4. Retrieved context is added to the prompt.
5. FLAN-T5 generates the final response.

---

## Sample Query

**Input**
```text
I noticed an unauthorized transaction on my account.