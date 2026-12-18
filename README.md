# Ktu Study Compass

Build a polished, functional full-stack web app named **KTU Study Buddy** for B.Tech students preparing for KTU university exams.

## Product and visual direction
Create a premium, minimal SaaS study dashboard: clean left sidebar, spacious content, rounded cards, subtle motion, blue/violet accents, accessible contrast, responsive desktop/tablet/mobile layouts, and persistent light/dark theme. Use React + TypeScript + Tailwind + shadcn/ui with modular components and clear loading, empty, success, and error states. The app should feel like a real student workspace, not a landing-page mockup.

## Core app structure
1. Authentication: Supabase email/password sign-up, sign-in, sign-out, protected routes, and per-user data isolation. Include a useful demo/empty state when Supabase is not yet configured; never pretend authentication or persistence succeeded when it did not.
2. Student setup/dashboard: select university (default KTU), B.Tech branch, semester, 2024 scheme, and subject. Support multiple subjects. Dashboard shows current subject, module progress, recent activity, uploaded materials, and quick actions. Seed only clearly labelled sample/demo data; do not represent sample data as official KTU syllabus or PYQs.
3. Subject workspace: each subject owns its own syllabus modules, subtopics, documents, chats, progress, and generated study materials. Never mix retrieval context between subjects.
4. PDF library: upload multiple PDFs with document type (syllabus, module notes, textbook, previous-year paper, model paper), subject, optional module, and title. Store files privately in Supabase Storage with metadata in the database. Show upload progress, processing status, retry/error state, file details, and delete action. Extract text with page numbers, persist page-aware chunks, and make document content searchable. Handle scanned/image-only PDFs with an explicit OCR-needed status rather than claiming successful extraction.
5. AI Teacher (first-priority working AI mode): select a subject/module/topic and teach step by step in simple English. Cover the selected source content without silently skipping listed subtopics; explain definitions, concepts, examples, diagrams where helpful, and check understanding. Add chat history and saved sessions. Provide source citations with document name and page number for document-grounded claims. If uploaded sources do not contain an answer, say so clearly instead of inventing facts.
6. AI chat: streaming-friendly chat UI with Markdown, LaTeX/math rendering, code blocks, and diagram support where possible. Persist sessions/messages per user and subject. Use server-side/Edge Function calls for the LLM; never expose API keys in client code. Add clear setup guidance if an LLM key is missing.

## Additional study modes
Create six selectable modes in the workspace: AI Teacher, KTU Exam Preparation, Question Paper Generator, PYQ Analyzer, Quick Revision, and Quiz & Practice. Prioritize completing dashboard, auth, subject management, real PDF upload/extraction, and AI Teacher first. Build usable mode-specific flows for the remaining modes where possible: exam answers in configurable 3/6/9-mark formats; model-paper generation based only on provided syllabus/paper patterns; PYQ topic frequency with counts traceable to uploaded papers; concise revision notes; interactive MCQs with answer evaluation and score history. Never fabricate PYQs, frequency statistics, official syllabus content, or KTU exam patterns. Clearly distinguish generated practice questions from verified past questions.

## Syllabus tracker
Display modules and nested subtopics with statuses Not Started, Learning, Completed, Needs Revision. Allow status updates, calculate completion from saved topic states, and show module/overall progress. Allow students to add/edit syllabus entries when no verified syllabus document is available.

## Data and implementation
Use Supabase Auth, Postgres, Storage, and Edge Functions. Create appropriate schema and row-level security policies for profiles, student preferences, subjects, modules, topics, documents, extracted page-aware chunks, study progress, chat sessions/messages, generated materials, quizzes, and quiz attempts. Use private storage buckets and signed access. Build robust PDF text extraction with page boundaries preserved, chunking, and retrieval (pgvector if available; otherwise a clearly implemented text-search fallback). Implement subject-scoped RAG: every AI request must filter by authenticated user and selected subject, retrieve relevant chunks, and return source/page references. Keep model/API secrets server-side. Add useful setup instructions for Supabase and LLM credentials, and make unconfigured integrations visibly unavailable rather than faking results.

## UX details
Sidebar: Dashboard, My Subjects, PDF Library, Syllabus Tracker, AI Study Modes, Chat History, Settings. Include subject switcher, upload CTA, search, theme toggle, responsive mobile navigation, toasts, skeletons, and empty states. Use realistic sample interface content only when labelled as demo. Ensure forms validate, buttons work, routes work, and CRUD actions persist when backend is configured.

## Delivery order
Phase 1: app shell and responsive dashboard; authentication and profile preferences; subject CRUD/switching; PDF upload/storage/text extraction with page metadata; subject-isolated document library; syllabus tracker; fully connected AI Teacher/RAG/chat with source references.
Phase 2: complete the other five study modes and quiz analytics.

Start implementing the working application now. Do not stop at static UI. After implementation, summarize what is genuinely functional, what requires credentials/configuration, and any limitations.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
