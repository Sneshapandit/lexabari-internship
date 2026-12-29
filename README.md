# Data Engineering Internship at Lexabari

What I worked on as an AI and data engineering intern at Lexabari, a legal technology startup, from September 2025 to March 2026.

> This page describes my work in my own words. The code, prompts and documents belong to the company, so they are not included here.

## The problem

Lexabari's assistant answers legal questions and points to its sources. To do that, it has to find the right passage among more than 13,000 legal PDFs: acts, court judgments and regulations from the Union, Delhi and Maharashtra.

These documents are hard to search as they are:

- Some are scans with no text in them.
- Page headers, watermarks and footnotes get mixed into the main text.
- Acts, judgments and regulations are each laid out differently.
- A judgment can contain many dates, and only one is the date it was decided.

## What I built

```mermaid
flowchart LR
    A[Legal PDFs] --> B[Read text or OCR]
    B --> C[Clean pages and separate footnotes]
    C --> D[Extract details]
    D --> E[Split by legal structure]
    E --> F[Create embeddings]
    F --> G[(PostgreSQL with pgvector)]
    G --> H[Search with sources]
```

**1. Text extraction.** Python pipelines that read each PDF page by page, use OCR for scans, and keep footnotes apart from the main text.

**2. Document details.** A separate extractor for each type of document. A language model reads details such as the court, judges, parties, dates and notification numbers. Rules written in Python fill in what it misses, and the folder structure is the last resort.

**3. Splitting documents.** Acts are split by chapter, section and clause, so a clause never loses the section it belongs to. Judgments are split by paragraph and by part, such as facts, arguments and order.

**4. Search database.** Batched jobs that create embeddings and store them in PostgreSQL with pgvector, along with the details needed to filter results and show sources.

I also worked on parts of the chat interface, including the message box, colour themes and the documents panel.

## What I learned

- **How you split a document matters as much as the model.** Fixed-size pieces cut clauses in half. Following the legal structure keeps the meaning together.
- **Models need a safety net.** Rules catch missing or badly formatted values that a language model lets through.
- **Similar details get mixed up.** The judge who wrote a judgment is not the whole bench, and a date mentioned in a case is not the date of the decision.
- **Embedding models don't mix.** Changing the model means creating every embedding again.

## Tools

Python, pdfplumber, Tesseract OCR, OpenAI and Mistral APIs, Sentence-Transformers, Supabase, PostgreSQL, pgvector, React, Git

## See similar work

[Indian Law Search](https://github.com/Sneshapandit/indian-law-search) is my own open project on the same subject. It was built separately, with public documents, and has a [live app](https://indian-law-search.streamlit.app).
