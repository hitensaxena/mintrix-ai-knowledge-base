# **9\. RAG Knowledge Engine**

The RAG (Retrieval-Augmented Generation) Knowledge Engine is the academic intelligence infrastructure that makes the Student AI Tutor and Teacher AI Copilot curriculum-specific rather than generic. It is what ensures a student asking about 'photosynthesis' gets an answer grounded in their actual NCERT Biology textbook for Class 9, not a random internet-sourced explanation that may contradict their teacher's instruction.

The RAG Knowledge Engine is composed of two major sub-systems: the Ingestion Pipeline (which processes textbooks and curriculum documents into a searchable knowledge base) and the Retrieval Engine (which serves relevant knowledge to the AI orchestration layer at query time).

## **9.1 Ingestion Pipeline Architecture**

┌─────────────────────────────────────────────────────────────────────┐

│                  TEXTBOOK INGESTION PIPELINE                        │

│                                                                     │

│  Input: Textbook (PDF / EPUB / Scanned PDF)                        │

│              │                                                      │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  1\. DOCUMENT PREPROCESSOR                                     │  │

│  │  • PDF → structured text (pdfminer / docling)                 │  │

│  │  • EPUB → HTML → structured text                              │  │

│  │  • Scanned PDF → OCR (Tesseract with Hindi+English model)     │  │

│  │  • Math equations → LaTeX (via MathPix or pix2tex)           │  │

│  │  • Tables → structured markdown representation               │  │

│  │  • Image captions → ALT text via vision LLM                  │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  2\. STRUCTURE EXTRACTOR                                       │  │

│  │  Identifies document hierarchy:                               │  │

│  │  Chapter → Section → Sub-section → Paragraph → Exercise      │  │

│  │  Preserves: chapter_number, section_title, page_number       │  │

│  │  Classifies content type: concept|example|exercise|summary   │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  3\. SEMANTIC CHUNKER                                          │  │

│  │  Splits text at semantic boundaries, NOT at token limits     │  │

│  │  Rules:                                                       │  │

│  │  • Never split inside a worked example                       │  │

│  │  • Never split mid-equation or mid-table                     │  │

│  │  • Keep definition + explanation in same chunk               │  │

│  │  • Max chunk size: 600 tokens (with 100-token overlap)       │  │

│  │  • Each chunk tagged with: type, chapter, section, position  │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  4\. SYLLABUS MAPPER                                           │  │

│  │  Maps each chunk → syllabus topic (from school's config)     │  │

│  │  Enables filtering retrieval to 'taught so far' topics only  │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  5\. EMBEDDING GENERATOR                                       │  │

│  │  Model: text-embedding-3-small (OpenAI) — 1536 dimensions    │  │

│  │  Batch processing: 500 chunks per API call                   │  │

│  │  Stored in: PostgreSQL (pgvector) per school namespace       │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  6\. QUALITY VALIDATOR                                         │  │

│  │  Random sample QA: checks 5% of chunks for:                  │  │

│  │  • Content coherence (not truncated mid-sentence)            │  │

│  │  • Metadata completeness                                     │  │

│  │  • Embedding dimensionality correctness                      │  │

│  └──────────────────────────────────────────────────────────────┘  │

└─────────────────────────────────────────────────────────────────────┘

## **9.2 Textbook Chunk Database Schema**

```sql
CREATE TABLE textbook_chunks (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  school_id         UUID NOT NULL,
  textbook_id       UUID NOT NULL REFERENCES textbooks(id),
  subject_id        UUID REFERENCES subjects(id),
  grade             SMALLINT NOT NULL,
  board             VARCHAR(20) NOT NULL,  -- 'CBSE'|'ICSE'|'state_board'

  -- Document position
  chapter_number    SMALLINT NOT NULL,
  chapter_title     TEXT NOT NULL,
  section_title     TEXT,
  page_start        SMALLINT,
  page_end          SMALLINT,
  chunk_index       INTEGER NOT NULL,    -- position within chapter

  -- Content
  content           TEXT NOT NULL,
  content_type      VARCHAR(30) NOT NULL,-- 'concept'|'example'|'exercise'|'summary'|'definition'
  language          VARCHAR(10) DEFAULT 'en',
  word_count        INTEGER,

  -- Embedding
  embedding         VECTOR(1536),

  -- Syllabus linkage
  syllabus_topic_ids UUID[] DEFAULT '{}',
  is_taught_by_default BOOLEAN DEFAULT FALSE,

  -- Metadata
  metadata          JSONB DEFAULT '{}',
  ingested_at       TIMESTAMPTZ DEFAULT now()
);

-- HNSW index for fast approximate nearest-neighbor search
CREATE INDEX idx_chunks_embedding ON textbook_chunks
  USING hnsw (embedding vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);

-- Metadata indexes for filtered retrieval
CREATE INDEX idx_chunks_school_subject_grade ON textbook_chunks
  (school_id, subject_id, grade, chapter_number);

CREATE INDEX idx_chunks_content_type ON textbook_chunks
  (school_id, subject_id, content_type);
```

## **9.3 Retrieval Engine — Query Time Architecture**

┌─────────────────────────────────────────────────────────────────────┐

│                    RETRIEVAL ENGINE — QUERY TIME                    │

│                                                                     │

│  Input: StudentQuery + StudentContext                               │

│              │                                                      │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  1\. QUERY CLASSIFIER                                          │  │

│  │  Classifies intent:                                           │  │

│  │  concept_explanation | practice_question | revision |         │  │

│  │  homework_help | topic_summary | doubt_clarification          │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  2\. RETRIEVAL FILTER BUILDER                                  │  │

│  │  Constructs metadata filters from student context:            │  │

│  │  school_id = student.school_id                                │  │

│  │  subject_id = current_subject                                 │  │

│  │  grade = student.grade                                        │  │

│  │  chapter_number <= syllabus_progress.last_taught_chapter      │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  3\. HYBRID RETRIEVER                                          │  │

│  │  Parallel execution:                                          │  │

│  │  A) Vector Search: embed query → cosine similarity search     │  │

│  │     with metadata filters → top-20 candidates                │  │

│  │  B) BM25 Keyword Search: exact term matching → top-20        │  │

│  │  Merge: RRF (Reciprocal Rank Fusion) → top-30 combined       │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  4\. CROSS-ENCODER RERANKER                                    │  │

│  │  Reranks top-30 against full query for precision             │  │

│  │  Returns top-8 chunks for LLM context window                 │  │

│  └───────────┬──────────────────────────────────────────────────┘  │

│  ┌───────────▼──────────────────────────────────────────────────┐  │

│  │  5\. CONTEXT ASSEMBLER                                         │  │

│  │  Formats retrieved chunks + student profile for LLM          │  │

│  └──────────────────────────────────────────────────────────────┘  │

└─────────────────────────────────────────────────────────────────────┘

## **9.4 Retrieval Quality & Hallucination Guards**

| Guard Layer | Implementation | What It Prevents |
| :---- | :---- | :---- |
| Syllabus gating | Filter retrieval to chapters <= current syllabus position | Tutor explaining concepts not yet taught in class |
| Source citation enforcement | Every LLM response must cite textbook chapter + section or be flagged as general knowledge | Confident answers not grounded in textbook |
| Low-confidence detection | If max retrieval score < 0.65, add uncertainty prefix: 'I do not have clear information from your textbook on this. Generally...' | Confident hallucination on out-of-scope topics |
| Domain restriction | System prompt explicitly restricts model to curriculum content + general academic knowledge | Off-topic responses, inappropriate content |
| Teacher override flag | If student query contradicts a known teacher instruction pattern, flag response for teacher review | Tutor contradicting classroom teaching |
| Response length guard | Responses capped at 400 words for concept explanations; 200 words for definition queries | Overwhelming students with unstructured walls of text |

## **9.5 RAG Engine School Onboarding Configuration**

The RAG Knowledge Engine requires the following to be configured and seeded during school onboarding before any AI academic features can be activated:

| Onboarding Step | What Happens | Time Required |
| :---- | :---- | :---- |
| Board & Grade Selection | Admin confirms board type and active grades. Mintrix loads pre-indexed public domain textbooks for that board/grade combination where available (NCERT is fully indexed). | 2 minutes |
| Custom Textbook Upload | Admin uploads school-specific or board-provided textbooks that differ from pre-indexed versions. Ingestion pipeline is queued. | 5 min upload; 30–90 min background processing per textbook |
| Syllabus Mapping | Admin maps school's chapter sequence to the textbook structure (may differ from standard order). Alternatively, accepts the standard board sequence. | 5–15 minutes per subject |
| Academic Calendar Linkage | System links syllabus chapters to academic calendar — which chapters should be completed by which week. Used for 'behind schedule' detection. | Automatic after calendar + syllabus are configured |
| AI Feature Activation | Once at least one subject has textbook chunks indexed, the Tutor and Copilot can be activated for that subject. | Immediate after indexing complete |

---
Parent Document: [[Core Engines Overview]]
Related: [[AI Orchestration Engine]], [[School Onboarding Engine]]
