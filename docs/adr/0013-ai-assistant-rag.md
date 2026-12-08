# ADR-0013: AI assistant: retrieval-augmented, built last

**Status:** Accepted (approach) — implementation and model choice deferred to Phase 5
**Date:** 2026-12-07
**Deciders:** Frank Perez (owner)

## Context

The idea is an assistant "trained with my publicly available data" that answers questions about you and can set up interviews.

- **Training or fine-tuning** a model is expensive and slow to update, and the model can still invent facts. For factual Q&A over a small corpus that changes over time, the standard approach is **retrieval-augmented generation (RAG)**: find the relevant passages, then have the model answer only from them.
- If the assistant invented a credential or a job you never held, it would hurt your job search. Grounding answers in your content, and citing sources, are requirements, not extras.
- A public endpoint that calls a paid model is a target for cost abuse.
- User messages, and even the retrieved text, can contain prompt-injection attempts.

## Decision

1. **Corpus:** the public content in `packages/content` (ADR-0005) plus the project READMEs.
   - CI splits it into chunks and creates embeddings whenever the content changes.
   - Embeddings are stored with `pgvector`, or in a static index file while the corpus is only a few hundred chunks.
2. **Endpoint:** `POST /v1/assistant`, streaming responses with server-sent events (SSE).
   - The model is called only from the server.
   - API keys live in secrets.
3. **Grounding:** the assistant answers only from the retrieved context and cites its sources, linking to resume sections, timeline entries and projects. When the answer isn't there, it says it doesn't know and points to the contact form.
   - **Languages:** it answers in the visitor's language (English, Spanish, German or Chinese), and its citations link to that language's pages where they exist.
   - The evaluation set (item 7) includes questions in each language.
4. **Scheduling with a human in the loop.** The assistant has two tools:
   - `get_availability`: reads availability from Cal.com or Google Calendar, without changing anything.
   - `create_booking_link`: returns a prefilled Cal.com link.

   The assistant never books meetings or sends email on its own.
5. **Abuse and cost controls:**
   - Turnstile when a session starts.
   - Rate limits per IP and per session.
   - A maximum number of output tokens per response.
   - A hard monthly spending limit set at the provider.
   - A feature flag that works as a kill switch.
   - A small, inexpensive model tier.
6. **Safety:**
   - Treat user input and retrieved text as data, never as instructions.
   - Give the assistant no tools that can read private data.
   - Assume the system prompt will leak, so put nothing secret in it.
   - Tell visitors that conversations are logged, and keep the logs only briefly.
7. **Quality:** an evaluation set of about 30 questions runs in CI whenever the prompts or the content change. It includes questions about things that are *not* on your resume.
8. **Model and provider choice** is deferred to a separate ADR written at implementation time. It should compare cost, latency and how well each model uses tools.

## Options Considered

| Dimension | RAG (chosen) | Fine-tuned model | Static FAQ page | Third-party chatbot widget |
|---|---|---|---|---|
| Accuracy about your facts | High, with citations | Medium; can still invent | Exact | Varies |
| Updating when the resume changes | Re-index in CI | Retrain | Edit the page | Re-upload |
| Cost | Low, pay per use | High | Free | Subscription |
| Shows off your skills | Yes | Yes, but costly | No | No |

A static FAQ page is a perfectly good first version until the assistant is built.

## Consequences

- **Easier:** reuses the content pipeline, so the assistant always knows as much as the current resume.
- **Harder:** costs need ongoing monitoring, and the evaluation set needs maintaining.
- **Revisit:** when Phase 5 starts. Write the provider and model ADR then.

## Action Items (Phase 5)

1. [ ] Write the provider and model ADR.
2. [ ] Add the chunking and embedding script to CI, and create the `pgvector` table.
3. [ ] Build the streaming endpoint with rate limits, the spending cap and the kill switch.
4. [ ] Add the Cal.com tools, and the evaluation suite in CI.
