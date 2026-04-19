# Textbook Indexing

Textbook Indexing is the process of converting static curriculum documents into a format that AI agents can understand and query. It is the foundation of the [[Student Learning Agent|Student Tutor]] and [[Curriculum and Pedagogy Agent|Teacher Copilot]]. The technical implementation is handled by the [[RAG Knowledge Engine]].

## Ingestion Pipeline
The [[RAG Knowledge Engine]] processes textbooks through a multi-stage pipeline:
1. **Extraction:** Converting PDF/EPUB to structured text.
2. **Chunking:** Splitting text into semantically coherent units (max 600 tokens).
3. **Embedding:** Generating vector representations using `text-embedding-3-small`.
4. **Knowledge Graph Linking:** Connecting chunks to syllabus topics.

## Grounding and Retrieval
When a user asks a question, the system retrieves the most relevant chunks using hybrid search (Vector + BM25). This ensures that AI responses are:
- **Curriculum-Grounded:** Specific to the student's actual textbook.
- **Grade-Appropriate:** Using language and concepts suitable for the level.
- **Syllabus-Aware:** Only retrieving topics already covered in class.

---
Parent Document: [[Academic Engine]]
Related: [[RAG Knowledge Engine]], [[AI Orchestration Engine]]
