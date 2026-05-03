\# Financial Document RAG Assistant



A Retrieval-Augmented Generation system for answering questions from annual reports using a hybrid retrieval pipeline.



\## Project Overview



This project processes annual report PDFs and converts them into structured chunks with metadata such as company name, fiscal year, section title, statement family, reporting scope, entity scope, segment hints, table role, page numbers, and source information.



The system supports financial question answering across multiple companies and report years.



\## Key Features



\- PDF parsing using pdfplumber

\- Text and table chunk extraction

\- Metadata-enriched chunks

\- Dense retrieval using SentenceTransformer multi-qa-mpnet-base-cos-v1

\- Sparse retrieval using BM25Okapi

\- Company-wise retrieval filtering

\- Reciprocal Rank Fusion for hybrid retrieval

\- Cross-encoder reranking using cross-encoder/ms-marco-MiniLM-L6-v2

\- Grounded answer generation using Gemma 7B through Ollama

\- Query-type detection for metrics, verification, risk, strategy, text facts, and segment questions

\- Evaluation for latency, grounding, and hallucination



\## System Architecture



1\. Annual reports are parsed from PDF format.

2\. Text and tables are cleaned and segmented into chunks.

3\. Each chunk is enriched with metadata.

4\. Dense embeddings are generated and stored locally.

5\. BM25 indexes are built company-wise.

6\. User query is classified by company and query type.

7\. Dense and sparse retrieval run over the relevant company document space.

8\. Retrieved candidates are fused using RRF.

9\. Cross-encoder reranking selects the best evidence.

10\. The LLM generates a grounded answer using retrieved context.



\## Models Used



\- Embedding Model: `multi-qa-mpnet-base-cos-v1`

\- Reranker: `cross-encoder/ms-marco-MiniLM-L6-v2`

\- Generator: `gemma:7b` through Ollama



\## Evaluation



The system was evaluated using a large benchmark of financial questions across query types.



Metrics include:



\- Query type detection accuracy

\- Latency by query type

\- Source-wise latency

\- Grounding score

\- Hallucination rate



\## Repository Structure



```text

financial-doc-rag-assistant/

│

├── notebooks/

│   ├── 112\_cleaning reports.ipynb

│   ├── 111\_retrival\_500.ipynb

│   └── demoCLI.ipynb

│

├── evaluation/

│   ├── large\_benchmark\_360\_questions.csv

│   ├── large\_benchmark\_query\_type\_results.csv

│   ├── large\_360\_grounding\_hallucination\_summary.csv

│   ├── large\_360\_grounding\_by\_query\_type.csv

│   ├── large\_360\_latency\_by\_query\_type.csv

│   └── large\_360\_source\_latency\_summary.csv

│

├── data/

│   └── raw\_docs/

│

├── requirements.txt

├── .gitignore

└── README.md

