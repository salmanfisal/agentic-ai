# Agentic AI Engineering Academy 2.0

A build-first course for software developers. Start by using an existing language model inside an application. Then add the pieces that make the application useful and reliable: trusted data, tools, state, tests, and deployment. Study the deeper model internals when they help you make an engineering decision.

## Contents

- [Stage 1, Lesson 1: How an LLM works](#stage-1-lesson-1-how-an-llm-works)
- [Stage 1, Lesson 2: Tokenization (up next)](#stage-1-lesson-2-tokenization)
- [Course roadmap](#course-roadmap)
- [Optional labs: From chat demo to production agent](#optional-labs-from-chat-demo-to-production-agent)

## Stage 1, Lesson 1: How an LLM works

By the end, you should be able to explain how a model goes from a prompt to a response, why it can be wrong, and what the surrounding application needs to do.

### 1. Start with a problem: understand a support request

Suppose you are building customer support. A rule can check whether a message contains the word `refund`:

```javascript
function detectIntent(message) {
  return message.toLowerCase().includes("refund")
    ? "refund_request"
    : "unknown";
}

console.log(detectIntent("I'd like a refund."));       // refund_request
console.log(detectIntent("I want my money back."));   // unknown
```

Both customers mean the same thing. The rule only recognizes phrasing you anticipated. A language model can often recognize both as a refund request because it learned patterns of language during training. Its output can still be wrong. In a real application, you would validate the intent against the allowed options and use ordinary code to enforce the refund policy. Understanding a request and authorizing it are different jobs.

### 2. What a model learned, and what it gets at runtime

During **training**, the model's numerical parameters are adjusted so it gets better at predicting text. The patterns it learns are distributed across those values. A label like **4B** means roughly four billion parameters, not four billion facts, documents, or stored answers.

During **inference**, the already-trained model uses those parameters and the current input to generate output. Sending a message does not ordinarily retrain the model. If the application wants the model to consider an earlier message, a policy document, or a tool result, it needs to make that information available in the current context.

### 3. Follow one response from text to tokens

1. The application assembles the messages and any other context it wants the model to use.
2. A **tokenizer** converts text into token IDs. Tokens can represent words, parts of words, punctuation, or whitespace. The exact boundaries depend on the tokenizer.
3. The model computes scores for possible next tokens based on the context. A decoding rule uses those scores to choose one token.
4. The chosen token becomes part of the context for the next prediction. This repeats until a stopping condition, such as an end marker or output limit. The application decodes the output tokens back into text; it can stream pieces of that text as they arrive.

For example, after “I am hungry, so I want to”, one possible continuation is “ eat”. Once that piece is selected, predictions that follow are conditioned on it too. The boundary in this example is illustrative, not a claim about any model's tokenizer. This repeated process is called **autoregressive generation**. Written as `P(t_n | t_1, ..., t_(n-1))`, it means the probability of the next token given the tokens already present.

### 4. A convincing answer is not a verified answer

Imagine a customer asks, “When is my next instalment?” The model may understand the question, but it cannot infer a current account record from language alone. If it supplies a date without a trusted source, the customer could act on a made-up answer. That kind of unsupported output is often called a **hallucination**.

Here is what an application can add:

| Need | Engineering response |
| --- | --- |
| Answer from a policy or knowledge base | Retrieve relevant passages and pass them to the model (RAG). |
| Know a live account fact | Call an authorized API and use the returned record. |
| Perform an action | Validate the tool request, check permissions, and enforce any required confirmation before executing. |
| Keep track of a conversation | Store state in the application and select the relevant history for each model call. |
| Handle several dependent steps | Use a defined workflow, or let an agent choose the next permitted step when the problem calls for it. |
| Catch wrong or unsafe behavior | Test representative cases and enforce rules outside the model. |

### 5. Put the pieces together: a read-only SIP assistant

Use fictional data. The customer asks when their next instalment is and identifies plan `DEMO-42`. The model can propose a call such as `lookup_next_instalment("DEMO-42")`. The application validates the request and runs the lookup. The result goes back into the conversation, where it can support the answer. If the plan is unclear, ask which plan; if no record is returned, say the date could not be verified.

```text
Customer question
  -> model proposes a lookup
  -> application checks and runs the permitted tool
  -> tool returns a record or a failure
  -> model answers from the result or asks for clarification
```

For one predictable lookup, a simple workflow can be enough. When several choices depend on the results so far, an agent loop can use the new information to choose the next permitted step. The model proposes; the application owns execution, permissions, state, and stopping conditions.

### Revision and practice

- [ ] Explain the difference between training and inference.
- [ ] Trace two next-token predictions in your own words.
- [ ] Explain why recognizing “money back” does not authorize a refund.
- [ ] Explain where a verified instalment date would come from.
- [ ] Describe how the app should behave if it cannot find a plan.

**Optional build:** Run the repository's [standard-library Python agent example](../README.md#build). It uses a scripted decision maker, so no model API key or GPU is needed. Adapt the read-only lookup to a fictional SIP record. Change the stored date and check that the answer changes; then remove the record and check that it reports uncertainty instead of guessing.

## Stage 1, Lesson 2: Tokenization

**Up next.** The lesson will cover token IDs and vocabularies, subword splits and byte-pair encoding, special tokens, context limits, and how to count tokens for a model.

A question to bring to the lesson: if the latest message is “When is my next instalment?”, what changes when the request also includes the previous turn, “I mean plan DEMO-42”? Compare the two using the same tokenizer. Preserving a complete sentence is a choice about how you organize text; counting tokens is a choice about how the model represents it.

## Course roadmap

The roadmap below shows the order of study. Only lessons with teaching material above are published in this README.

| Stage | Focus |
| --- | --- |
| 0 | Retain earlier AI foundations as reference |
| 1 | LLM engineering fundamentals |
| 2 | Python for production AI |
| 3 | Retrieval-augmented generation (RAG) |
| 4 | Build agents from scratch |
| 5 | Agent frameworks and orchestration |
| 6 | Model Context Protocol (MCP) and enterprise integrations |
| 7 | Production deployment and LLM operations |
| 8 | Evaluation, security, and optimization |
| 9 | Fine-tuning and model engineering |
| 10 | Capstone projects and interview preparation |

## Optional labs: From chat demo to production agent

These six labs extend the fictional `DEMO-42` SIP assistant from Lesson 1. Start after your first read-only tool call works. Keep one app and add one capability at a time. Use synthetic plans, transcripts, and events only. These are build exercises, not prerequisites for Lesson 2.

### 1. Streaming chat in Angular (Stages 1 and 4)

A tool call may take longer than a text reply. Give the user a useful status while the backend checks the plan, then stream the answer only when you have a result. Start with a fake event stream so you can learn the UI without a model API. Add distinct states for checking, answering, cancelled, and retryable failure.

**Done when:** You can stop a reply, ask about a different plan, and show that late events from the first request never appear in the second reply. No instalment date appears before a lookup succeeds.

### 2. Context and harness engineering (Stages 4 and 5)

The **harness** is the application code around the model: it assembles context, runs allowed tools, and handles failures. Store the current fictional plan ID separately from the chat summary. Pass the model only what it needs for this turn. Add a tool allowlist, argument validation, a timeout, and a maximum number of tool calls. Keep the lookup read-only.

**Done when:** “I meant DEMO-99” replaces the old plan ID, a missing record produces no made-up date, and a timeout ends in an explicit retry or offer of human help. See [Anthropic’s agent harness example](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) for how the same idea scales to longer tasks.

### 3. MCP tool integration (Stage 6)

Move the existing lookup behind a local Model Context Protocol (MCP) server. MCP standardizes how the app discovers and calls the tool. Keep the same lookup behavior and validate the plan ID at the server. For remote integrations, check both the caller’s identity and their right to access the requested record; discovering a tool never grants that access.

**Done when:** The app can swap the direct lookup for the MCP version without changing the chat UI, and a rejected lookup or disconnected server produces a clear failure rather than a guessed date. See the [official MCP specification update](https://blog.modelcontextprotocol.io/posts/2026-07-28/).

### 4. Agent evals and traces (Stages 7 and 8)

An **eval** checks whether the agent did the right thing. A **trace** shows the sequence of steps it took. Keep a small set of repeatable conversations: correct plan, ambiguous plan, correction, missing record, and timeout. Check the tool name, plan ID, and final outcome before judging how polished the wording sounds. Record timing and outcome for each step without collecting sensitive transcript contents.

**Done when:** You can change the prompt or model, rerun the same cases, and use a trace to explain which step broke when a test fails. See the [OpenTelemetry agent example](https://opentelemetry.io/docs/demo/services/agent/).

### 5. Conversation analytics and conversion (Stages 7 and 10)

Build a small Angular dashboard from synthetic events. Show four outcomes separately: verified lookup, human handoff, abandonment, and error. Define a conversion as a distinct eligible conversation where the customer explicitly confirms the lookup resolved their request. Divide that count by all distinct eligible conversations, including abandoned ones; report the counts alongside the rate. Keep latency and tool errors beside the funnel so you can investigate where people drop out.

**Done when:** In a fixture of 20 eligible conversations with 8 confirmed resolutions, the dashboard shows 8/20 (40%). Duplicating a confirmation event does not change the number, and the fixture result is not presented as real-world conversion lift.

### 6. Realtime voice and human handoff (Stage 10 stretch lab)

Reuse the same lookup and validation rules through a voice interface. Add interruption handling and a user-approved handoff with a short summary. Measure how long it takes to start speaking after the user finishes, and test what happens when the user corrects the plan while the agent is already speaking.

**Done when:** Interrupting with “Actually, it’s DEMO-99” stops the old audio, prevents stale tool results from being read aloud, and switches the lookup to the corrected plan. See the [OpenAI voice-agent evaluation guide](https://developers.openai.com/cookbook/examples/audio/voice_agent_evaluation).

For the original course, see the [repository README](../README.md).
