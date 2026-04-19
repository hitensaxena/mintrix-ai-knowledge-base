# **10\. AI Orchestration Engine**

The AI Orchestration Engine is the runtime coordinator for all AI-powered interactions in Mintrix. It assembles context, constructs system prompts, routes queries to the appropriate LLM model, manages conversation state, and enforces safety constraints. It is the layer that turns raw user queries into grounded, intelligent, contextually appropriate AI responses.

## **10.1 The Three AI Interaction Modes**

| Mode | User Type | Primary Data Sources | LLM Routing |
| :---- | :---- | :---- | :---- |
| [[Student Learning Agent|Student Tutor]] | Students (Grades 6–12 primary) | [[Textbook Indexing|Textbook chunks (RAG)]], student profile, attendance/academic history, syllabus position | claude-haiku for simple queries, claude-sonnet for complex explanations |
| [[Curriculum and Pedagogy Agent|Teacher Copilot]] | Class teachers, subject teachers | [[Textbook Indexing|Textbook chunks (RAG)]], class performance data, syllabus progress, lesson history, academic calendar | claude-sonnet for planning and generation tasks |
| [[Admin Assistant]] | Principals, coordinators, admin staff | Signal database, operational metrics, admission pipeline, finance summaries, compliance status | claude-sonnet for analytical queries; claude-haiku for simple lookups |

## **10.2 AI Request Processing Pipeline**

```typescript
class AIOrchestrationEngine {
  async process(request: AIRequest): Promise<AIResponse> {
    // Step 1: Validate and classify the request
    const classification = await this.classifier.classify(request);

    // Step 2: Load user context bundle
    const userContext = await this.contextLoader.load(
      request.user_id, request.school_id, classification.mode
    );

    // Step 3: Retrieve relevant knowledge (RAG — for academic modes)
    let retrievedKnowledge: KnowledgeChunk[] = [];
    if (classification.mode === 'student_tutor' || classification.mode === 'teacher_copilot') {
      retrievedKnowledge = await this.ragEngine.retrieve(
        request.query, userContext, classification.intent
      );
    }

    // Step 4: For admin mode, load operational context from signals DB
    let operationalContext: OperationalSummary | null = null;
    if (classification.mode === 'admin_assistant') {
      operationalContext = await this.signalContextLoader.load(
        request.school_id, classification.query_scope
      );
    }

    // Step 5: Load conversation history (last N turns for continuity)
    const conversationHistory = await this.memoryStore.getHistory(
      request.session_id, { maxTurns: 8 }
    );

    // Step 6: Build the system prompt + message array
    const messages = this.promptBuilder.build({
      classification,
      userContext,
      retrievedKnowledge,
      operationalContext,
      conversationHistory,
      query: request.query
    });

    // Step 7: Route to appropriate LLM model
    const model = this.modelRouter.select(
      classification.complexity, classification.mode
    );

    // Step 8: Execute LLM call with timeout and retry
    const llmResponse = await this.llmClient.complete(model, messages, {
      max_tokens: 1000,
      timeout_ms: 8000,
      retry_attempts: 2
    });

    // Step 9: Post-process: extract citations, validate, format
    const processedResponse = await this.postProcessor.process(
      llmResponse, retrievedKnowledge, classification
    );

    // Step 10: Save to conversation history
    await this.memoryStore.append(request.session_id, {
      role: 'user', content: request.query
    }, {
      role: 'assistant', content: processedResponse.text,
      metadata: { sources: processedResponse.citations, model }
    });

    return processedResponse;
  }
}
```

## **10.3 System Prompt Architecture — Per Mode**

### **10.3.1 Student Tutor System Prompt Structure**

// Student Tutor System Prompt Components
const systemPrompt = [
  // 1. Role definition (never changes)
  `You are an academic tutor helping {{student_name}} at {{school_name}}.`,
  // 2. Curriculum constraint (critical for grounding)
  `You are teaching {{subject}} for Grade {{grade}} following the {{board}} curriculum.`,
  `The student is currently on Chapter {{current_chapter}}: {{chapter_title}}.`,
  `Chapters already covered: {{covered_chapters_list}}.`,
  `Only explain concepts from chapters that have been covered in class.`,
  // 3. Student performance context
  `Student performance context:`,
  `- Recent attendance rate: {{attendance_rate}}%`,
  `- Known weak areas: {{weak_topics_list}}`,
  `- Last assessment score: {{last_score}}/{{total_marks}}`,
  // 4. Retrieved textbook context (injected per query)
  `Relevant content from the textbook:\n{{retrieved_chunks_formatted}}`,
  // 5. Behavioral constraints
  `Rules:`,
  `- Ground explanations in the textbook content above`,
  `- Cite the chapter and section when referencing textbook content`,
  `- Do not introduce topics beyond the student's current chapter`,
  `- Keep explanations clear, structured, and grade-appropriate`,
  `- If the textbook content doesn't cover the question, say so clearly`,
  `- Never provide answers to exam questions — guide through understanding`,
].join('\n');

### **10.3.2 Teacher Copilot System Prompt Structure**

// Teacher Copilot System Prompt Components
const systemPrompt = [
  // 1. Role definition
  `You are a teaching assistant for {{teacher_name}} at {{school_name}}.`,
  // 2. Class context
  `Teaching: {{subject}} for {{section_name}} (Grade {{grade}}, {{student_count}} students).`,
  `Today's date: {{current_date}}.`,
  `Current chapter: {{current_chapter_title}} (Chapter {{number}}).`,
  `Syllabus progress: {{percent_complete}}% of {{subject}} completed for this term.`,
  `Days to next exam: {{days_to_exam}}.`,
  // 3. Class performance context
  `Class performance summary:`,
  `- Average last assessment: {{class_avg}}%`,
  `- Weak areas by student count: {{weak_topics_with_counts}}`,
  `- Attendance last week: {{class_attendance_rate}}%`,
  // 4. Relevant textbook content
  `Textbook reference for today's topic:\n{{retrieved_chunks}}`,
  // 5. Task constraints
  `Assist with: lesson planning, assignment generation, quiz creation,`,
  `curriculum alignment, and classroom strategy. Be specific and actionable.`,
].join('\n');

## **10.4 Conversation Memory Store**

Conversation continuity requires storing and retrieving multi-turn history within a session. The memory store must be fast, school-isolated, and automatically expire to manage storage costs.

```sql
-- Conversation sessions table
CREATE TABLE ai_sessions (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  school_id    UUID NOT NULL,
  user_id      UUID NOT NULL REFERENCES users(id),
  mode         VARCHAR(30) NOT NULL,  -- 'student_tutor'|'teacher_copilot'|'admin_assistant'
  subject_id   UUID,
  started_at   TIMESTAMPTZ DEFAULT now(),
  last_active  TIMESTAMPTZ DEFAULT now(),
  expires_at   TIMESTAMPTZ DEFAULT now() + INTERVAL '8 hours'
);

-- Conversation turns table
CREATE TABLE ai_session_turns (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id   UUID NOT NULL REFERENCES ai_sessions(id) ON DELETE CASCADE,
  school_id    UUID NOT NULL,
  turn_index   SMALLINT NOT NULL,
  role         VARCHAR(10) NOT NULL,  -- 'user'|'assistant'
  content      TEXT NOT NULL,
  sources      JSONB DEFAULT '[]',    -- textbook chunk citations
  model_used   VARCHAR(50),
  tokens_used  INTEGER,
  created_at   TIMESTAMPTZ DEFAULT now()
);

-- Auto-expire old sessions (scheduled cleanup job)
DELETE FROM ai_sessions WHERE expires_at < now() - INTERVAL '24 hours';
```

## ** model Router — Cost Optimization**

Running all queries through claude-sonnet would provide the best quality but at 5–8x the cost of claude-haiku. The model router selects the appropriate model based on query complexity and mode:

| Query Type | model Selected | Rationale |
| :---- | :---- | :---- |
| Student: simple definition lookup | claude-haiku-4-5 | Textbook grounding does the heavy lifting; generation is straightforward |
| Student: multi-step problem explanation | claude-sonnet-4-6 | Requires coherent multi-step reasoning and structured output |
| Student: practice question generation | claude-haiku-4-5 | Templated generation; low creativity requirement |
| Teacher: lesson plan generation | claude-sonnet-4-6 | Complex structured output requiring curriculum understanding |
| Teacher: quick quiz generation | claude-haiku-4-5 | Templated question generation from retrieved content |
| Admin: operational query (simple) | claude-haiku-4-5 | Summarizing structured signal data; low reasoning complexity |
| Admin: cross-department analysis | claude-sonnet-4-6 | Requires synthesis across multiple data sources and domains |
| Admin: inspection readiness report | claude-sonnet-4-6 | Complex structured report requiring comprehensive analysis |

---
Parent Document: [[Core Engines Overview]]
Related: [[RAG Knowledge Engine]], [[Orchestrator Agent]]
