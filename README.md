# Understanding AI agents, from first principles

If you write a function that converts minutes into hours, you decide its steps before anyone runs it. If you give a language model access to that function, a new question appears: **who decides when the function is needed?** Understanding that decision is the starting point for understanding agents.

An **agent** is a program that uses a model to choose a next action, observes what happened, and uses that observation to decide how to continue. The model supplies a decision. The surrounding program gives that decision meaning by running tools, carrying information forward, and deciding when to stop.

This handbook develops that definition one piece at a time. You need basic familiarity with variables and functions. The runnable examples use Python 3.11 or later. You can follow the reasoning with pencil and paper.

## Reading order

| Chapter | The question you should be able to answer |
| --- | --- |
| [1 · Programs and models](#programs) | Where does a model’s behavior come from? |
| [2 · Learning from examples](#learning) | What actually changes when a model learns? |
| [3 · Language and context](#language) | How does a model produce an answer, and what can it know? |
| [4 · Vectors and similarity](#vectors) | How can a program find material related to a question? |
| [5 · Retrieval and evidence](#retrieval) | How does a retrieved passage become part of an answer? |
| [6 · Tools and decisions](#tools) | How can a model ask a program to do something? |
| [7 · The agent loop](#loop) | How does one tool call become a sequence of decisions? |
| [8 · Implementation from scratch](#implementation) | Can you write the loop and connect it to a real model? |
| [9 · Evaluation and operation](#evaluation) | How do you tell which part failed and improve it? |

<a id="programs"></a>

## 1 · Programs and models

Suppose you see three pairs of numbers: 1 → 60, 2 → 120, 3 → 180. You suspect the input is a number of hours and the output is a number of minutes. You can express your hypothesis as a rule:

```python
def minutes(hours):
    return 60 * hours

assert minutes(1.5) == 90
```

The rule is explicit. You can predict the result for half an hour without running the code. Now consider a different task: decide whether “I can’t get into my account” and “My login keeps failing” express similar meanings. Listing every possible paraphrase by hand would be difficult. Machine learning offers another way to obtain a rule: choose a family of possible functions and use examples to adjust which member of that family you use.

A **feature** is an input used by a model. A **target** is the output you want it to predict in a supervised learning example. A **parameter** is an adjustable number inside the model. For the function `prediction = w * hours`, the feature is hours, the target could be 120 minutes, and the parameter is `w`. In a real unit converter, we already know the conversion. Its simplicity lets us observe what learning would do.

**Check your intuition.** If you change the input from 2 to 3, you are asking the same model a new question. If you change `w` from 50 to 55, you have changed the model. That distinction leads directly to training.

<a id="learning"></a>

## 2 · Learning from examples

How could the program discover a better value of `w`? Give it a way to measure a mistake. A **loss function** turns a prediction and its target into a number. For this example, use squared error. Predicting too high or too low incurs a positive loss, and larger errors matter more.

Take one example: two hours should give 120 minutes. Start with `w = 50`.

| Quantity | Calculation | Result |
| --- | --- | ---: |
| Prediction | 50 × 2 | 100 |
| Signed error | 100 − 120 | −20 |
| Squared error | (−20)² | 400 |

Try `w = 51`. The prediction becomes 102 and the loss falls to 324. The direction of improvement is visible. A **derivative** expresses the local rate of change without requiring us to try every nearby value. Here the loss is $L(w)=(2w-120)^2$. Its derivative is $4(2w-120)$, which equals −80 at 50. The negative sign tells us that a small increase in the weight lowers the loss.

**One training step.** Gradient descent updates the weight by subtracting a small multiple of the derivative. With a learning rate of 0.05, the new weight is $50-0.05(-80)=54$. The prediction is now 108 and the loss is 144. The learning rate controls step size. For many parameters, the collection of derivatives is the **gradient**.

A neural network composes many adjustable transformations. Training repeats the same basic cycle: predict, measure loss, compute gradients, update parameters. PyTorch’s automatic differentiation computes the derivatives through those operations. During **inference**, the model uses the learned parameters to respond to new input. To judge what it learned, evaluate on examples held out from training.

**Why this matters for agents.** Building an agent usually starts with an already trained model. Adding a new message changes the model’s input for this run. Training or fine-tuning changes its parameters. Next we need to understand what the input and output look like for a language model.

<a id="language"></a>

## 3 · Language and context

A language model receives a sequence of **tokens**. A token can represent a word, a piece of a word, punctuation, or another unit in its vocabulary. At each generation step, the model computes scores for possible next tokens. These scores determine a probability distribution. A decoding rule selects a token, adds it to the sequence, and continues.

Consider the unfinished sentence “She put the ice cream in the …”. Imagine that a toy model assigns *freezer* probability 0.80, *fridge* 0.15, and all other choices together 0.05. Those invented numbers describe possible continuations. Even a high probability for *freezer* gives you no observation of what a particular person actually did.

**How earlier words matter.** Compare “the bank approved the loan” with “the bank of the river flooded.” A Transformer uses attention to combine information across positions. The surrounding words help the network form a different contextual representation of *bank* in each sentence. A model generates an answer using these learned relationships and whatever information is present in its current input.

**A practical test.** Ask, “When does the reading room close today?” If the current schedule is absent, a fluent answer can still be a guess. Provide a dated schedule stating “Wednesday: 18:00,” specify that today is Wednesday, and the model now has evidence for 18:00. A **context window** bounds how much information a model can process in one request. A large collection of documents may exceed it. The next problem is therefore selection: which passage should we include?

<a id="vectors"></a>

## 4 · Vectors and similarity

Start with a small collection of articles. For a pencil-and-paper example, describe each article using two coordinates: how much it discusses **programming** and how much it discusses **cooking**. A vector is an ordered list of numbers. Both sides of a comparison must use the same coordinate order. An embedding model learns useful numerical representations from data. Its dimensions usually have no single human-readable label like the two we chose here.

### From coordinates to a score

Take a programming query $q=[1,0]$ and two articles, $A=[1,0]$ and $B=[3,4]$. The **dot product** multiplies corresponding coordinates and adds the products. For B the score is $1×3+0×4=3$. For A it is 1. B wins by raw dot product even though A points exactly along the query. Why? A dot product depends on both direction and length.

The **L2 norm** is the length of a vector. For B it is $\sqrt{3^2+4^2}=5$. Dividing each coordinate by this length gives $[0.6,0.8]$. This operation is **L2 normalization**. The resulting length is one because $0.6^2+0.8^2=1$.

| Candidate | Raw dot product with q | Dot product after unit normalization |
| --- | ---: | ---: |
| A = [1, 0] | 1 | 1 |
| B = [3, 4] | 3 | 0.6 |
| C = [−1, 0] | −1 | −1 |

For two nonzero vectors, the dot product of their unit vectors equals their **cosine similarity**. It measures directional alignment. If three candidates are $[3,4]$, $[6,8]$, and $[9,12]$, all normalize to $[0.6,0.8]$. They tie for every fixed nonzero query under cosine. A genuine tie tells you the chosen representation and metric cannot distinguish them. If recency matters, use the dates as a separate signal. A zero vector has no direction, so its cosine similarity is undefined.

### From one comparison to a search

Stack one vector per document as the rows of a matrix. Multiplying that matrix by a query vector computes a score for every row. Sorting those scores gives an **exact** ranking under that metric. At larger scales, approximate nearest-neighbor search can examine fewer candidates. HNSW navigates a graph of neighboring vectors. IVF groups vectors and searches selected groups. Product quantization compresses vector representations and can approximate distances. Each choice affects quality, memory, or latency.

If exact search returns A, B, C and an approximate index returns A, C, E, the overlap is two. **Recall@3 is 2/3.** That measures agreement with exact vector search. You still have to read A, B, and C to learn whether they actually answer the question. That is the distinction between finding something similar and finding evidence.

<a id="retrieval"></a>

## 5 · Retrieval and evidence

**Retrieval-augmented generation (RAG)** means finding relevant source material and supplying it to a model when it generates an answer. It helps with changing information because you can update the documents and index independently of the model weights.

Return to the reading-room question. Imagine three passages: **A** gives the regular Wednesday closing time of 18:00, **B** says the room closes at 15:00 on a particular Wednesday for maintenance, and **C** gives borrowing limits. The question names that particular date. A and B are both relevant, but B supplies the exception. Returning only A can produce a plausible, incorrect answer.

1. **Prepare the collection.** Split documents into passages that keep a rule with its conditions. Keep the document ID, effective dates, and source alongside each passage. Splitting “except on maintenance days” from the rule can change what a reader infers.
2. **Retrieve candidates.** Search using embeddings, keywords, or both. Exact identifiers and dates can be particularly useful in keyword or metadata filters.
3. **Select evidence.** A reranker can score the relationship between the question and each candidate more closely. Read the selected passages together to resolve exceptions.
4. **Generate and verify.** Ask for an answer supported by the passages. “15:00 on the specified date, according to the maintenance notice” is verifiable. If the date is missing, asking for the date may be the right response.

**Diagnose before changing the prompt.** If B never entered the candidate set, inspect ingestion and retrieval. If B reached the model and the answer still says 18:00, inspect evidence selection and generation. These are different failure locations and need different tests.

A program can retrieve passages on every request using a fixed workflow. Sometimes the best next step depends on the question: search a document, calculate a value, ask for a missing date, or answer directly. To let a model choose, the application first needs a precise way to describe an available action.

<a id="tools"></a>

## 6 · Tools and decisions

A **tool** is a capability exposed by the application. The **tool schema** describes its name, purpose, and accepted arguments. A **tool call** is a request produced by the model. The application interprets that request and decides whether to execute it.

Consider “How many minutes are in 2.5 hours?” A model with a conversion tool might produce this structured request:

```json
{"name": "hours_to_minutes", "arguments": {"hours": 2.5}}
```

The model proposed a name and a number. Python must still check that the name is allowed and the argument is valid, execute the function, and record the result **150**. If a user instead asks “Convert my session length,” the duration is missing. Asking “How many hours was the session?” is a useful decision. Supplying an invented duration would make a mathematically correct calculation answer the wrong question.

| Term | Responsibility in this example |
| --- | --- |
| Prompt | Explains when the conversion tool is appropriate. |
| Schema | Describes a numeric argument named `hours`. |
| Validator | Rejects missing, unexpected, or invalid arguments before execution. |
| Tool result | Reports the value actually computed, or a specific error. |
| Final answer | Explains the result or asks the user for missing information. |

A schema helps the model form a request. Validation and permissions belong in the program that executes it. A model can also return structured JSON as its final answer; your application decides whether a particular message is an action request or a result for display.

<a id="loop"></a>

## 7 · The agent loop

A single model call can suggest a conversion. It cannot have observed the result of a function your application has yet to run. **A second model call with the tool result in its input closes that gap.** This is the smallest useful example of an agent loop.

| Step | What the program does | What is now known |
| --- | --- | --- |
| 1 | Records “Convert 2.5 hours to minutes.” | The requested conversion and its input. |
| 2 | Calls the model with the conversation and available tool. | The model requested `hours_to_minutes(2.5)`. |
| 3 | Validates the request, computes 150, and appends the tool result. | The program has an observed result. |
| 4 | Calls the model with the updated conversation. | The model can answer “150 minutes.” |
| 5 | Returns the final message. | This run is complete. |

**State** is the information carried between steps. Here it is the conversation history. **Memory** across runs requires a separate decision about what to store, for whom, for how long, and when to retrieve it. Keeping a Python list during one function call gives you run state. Restart the program and that list is gone.

**When is an agent worth using?** For a form that always receives hours and always returns minutes, call the conversion function directly. For a conversational interface that must sometimes calculate, sometimes explain units, and sometimes ask a question, model-directed selection can be useful. A workflow fixes the route in code. An agent delegates some route choices to the model. In both designs the application owns the allowed actions and stopping conditions.

**Predict a failure.** Suppose the model keeps requesting the same conversion after receiving 150. An unbounded loop could run indefinitely. A turn budget gives the application an independent reason to stop. For a tool that changes external state, also design for duplicate requests and uncertain outcomes before allowing retries.

<a id="implementation"></a>

## 8 · Implement the loop from scratch

Write three functions in one file, in the order below. Each function answers a different question. **What can the application execute? What does one decision look like? Who controls the repetition?** The first run uses a scripted model so you can inspect every message. Then you can replace that one component with a local language model.

### 8.1 · Define and validate one action

```python
import json

TOOLS = [{
    "type": "function",
    "function": {
        "name": "hours_to_minutes",
        "description": "Convert a nonnegative duration in hours to minutes.",
        "parameters": {
            "type": "object",
            "properties": {"hours": {"type": "number", "minimum": 0, "maximum": 1000000}},
            "required": ["hours"],
            "additionalProperties": False,
        },
    },
}]


def execute(name, arguments):
    if name != "hours_to_minutes":
        return {"error": "Unknown tool"}
    if not isinstance(arguments, dict) or set(arguments) != {"hours"}:
        return {"error": "Provide exactly one argument named hours"}
    hours = arguments["hours"]
    if type(hours) not in (int, float) or not 0 <= hours <= 1_000_000:
        return {"error": "Hours must be a number between 0 and 1,000,000"}
    return {"minutes": hours * 60}
```

The program only executes a function it recognizes. It rejects a string such as `"2.5"`, a negative duration, and a Boolean such as `True`. In Python, `bool` is a subclass of `int`, so an ordinary integer type check can accidentally accept it.

### 8.2 · Write the part that remembers and repeats

```python
def run(question, decide, max_turns=4):
    history = [
        {"role": "system", "content": (
            "Use the tool for duration conversions. Ask for missing inputs. "
            "Use observed results in your final answer."
        )},
        {"role": "user", "content": question},
    ]
    for _ in range(max_turns):
        message = decide(history, TOOLS)
        history.append(message)
        calls = message.get("tool_calls") or []
        if not calls:
            answer = (message.get("content") or "").strip()
            return answer or "Stopped: empty model response.", history

        for call in calls:
            request = call.get("function") or {}
            name = request.get("name", "")
            result = execute(name, request.get("arguments"))
            history.append({
                "role": "tool",
                "tool_name": name,
                "content": json.dumps(result),
            })
    return "Stopped: model turn limit reached.", history
```

Read this function twice. First follow the route where the model answers immediately. Then follow the route where it asks for a tool. The second route reaches the next loop iteration with two new records: the assistant’s request and the tool’s observation. Keeping both lets you reconstruct why the final answer was produced.

### 8.3 · Test a predictable decision sequence

```python
def scripted_model(history, tools):
    # A test double for the single example below.
    if history[-1]["role"] == "tool":
        result = json.loads(history[-1]["content"])
        return {"role": "assistant", "content": f'{result["minutes"]:g} minutes.'}
    return {"role": "assistant", "content": "", "tool_calls": [
        {"function": {"name": "hours_to_minutes", "arguments": {"hours": 2.5}}}
    ]}


answer, trace = run("Convert 2.5 hours to minutes.", scripted_model)
assert answer == "150 minutes."
assert [m["role"] for m in trace] == ["system", "user", "assistant", "tool", "assistant"]
assert "error" in execute("hours_to_minutes", {"hours": True})
assert "error" in execute("unknown", {})
assert "turn limit" in run("Convert 2.5 hours.", scripted_model, max_turns=1)[0]
print(answer)
```

Run the file with `python agent.py` if you saved it as `agent.py`. You should see **150 minutes.** The scripted decision deliberately returns 2.5 every time it requests a conversion. These tests establish that the application routes messages, executes a tool, and stops. Understanding new wording requires a real model.

### 8.4 · Let a language model choose

With Ollama running locally and a tool-capable model installed, add the following adapter to the same file. Set the environment variable `OLLAMA_MODEL` to the exact installed model name reported by `ollama list`. The adapter sends the history and tool description to the local chat endpoint and returns the assistant message to the same loop. [Ollama tool-calling reference](https://docs.ollama.com/capabilities/tool-calling)

```python
import os
from urllib.request import Request, urlopen


def local_model(history, tools):
    payload = {"model": os.environ["OLLAMA_MODEL"], "messages": history,
               "tools": tools, "stream": False}
    request = Request("http://localhost:11434/api/chat",
                      data=json.dumps(payload).encode(),
                      headers={"Content-Type": "application/json"})
    with urlopen(request, timeout=90) as response:
        return json.load(response)["message"]


if os.environ.get("OLLAMA_MODEL"):
    answer, trace = run(input("Question: "), local_model)
    for message in trace:
        print(json.dumps(message, ensure_ascii=False))
    print(answer)
```

Try “How many minutes is a quarter of an hour?”, “Convert my session length”, and “What does an hour measure?” Read each trace. For the first, look for a call with 0.25 and a tool observation of 15. For the second, look for a clarification. For the third, a direct explanation is sufficient. These are expected behaviors you can evaluate; a particular model can choose poorly.

**Independent reconstruction.** Close the code. On a blank page write the five things your program must retain or control: the available tools, the conversation, the next model message, the tool observation, and the stop condition. Now implement a second read-only tool that converts minutes into hours. Test an input that requires each tool, an ambiguous unit, an unknown tool name, and a model that never stops requesting actions. You can reuse the loop if the boundary between decision and execution is clear.

<a id="evaluation"></a>

## 9 · Evaluate the decision, the evidence, and the answer

A correct final sentence can conceal an incorrect process. A model might guess “150 minutes” without calling the tool. If your requirement is to verify conversions by calculation, test both the answer and the trace.

| Observation | First place to inspect | Smallest useful test |
| --- | --- | --- |
| The model asks for minutes when the user supplied hours. | Decision and tool description | Record the proposed name and arguments for several paraphrases. |
| Correct arguments produce 25 instead of 150. | Tool implementation | Call the function directly with 2.5. |
| The tool returns 150, but the model says 120. | History and final generation | Check the actual messages sent on the second turn. |
| The answer uses an outdated rule. | Retrieval and source dates | Check whether the current passage reached the model. |
| The same action runs twice after a timeout. | Retry and persistence logic | Replay one operation identity and check its effect. |

Start with a small **evaluation set** containing ordinary questions, missing inputs, unknown facts, and tool failures. Write down the expected behavior before running it. Track the share of cases that pass, the tools called, the elapsed time, and any changes in cost. Keep a separate set for checking whether an improvement generalizes.

### Where the advanced subjects fit

These topics answer questions that arise once the basic loop works. Pick the one that explains an observed limitation.

| When you encounter this question | Study this next | What it adds |
| --- | --- | --- |
| How do I process a large corpus? | Generators, NumPy, Pandas, batching | Stream records, inspect data, and operate on many vectors efficiently. |
| Which examples teach a model the behavior I need? | Dataset design, supervised learning, held-out baselines | Compare learned behavior against a simple measurable baseline. Unsupervised methods can reveal groups in unlabeled data. |
| Can I adapt an existing model economically? | LoRA, QLoRA, inference optimization | Learn a small parameter update; QLoRA uses a quantized base model. Benchmark quality, memory, and latency independently. |
| My run has branches, approvals, or long pauses. | Graph orchestration and checkpoints | Represent transitions explicitly and resume from saved state. Bind approval to the exact proposed action. |
| Tools live in separate processes. | Model Context Protocol (MCP) | Give clients and servers a common way to describe and request capabilities. The service still enforces authorization. |
| One task has several dependent steps. | Planning and decomposition | Identify inputs, outputs, and dependencies. Add multiple agents only when separate responsibilities improve measured results. |
| My frontend needs progress after a refresh. | Agent APIs, background workers, integration tests | Persist a run ID and its events. Test disconnects, retries, and duplicate submissions across the boundary. |
| An occasional failure is hard to reproduce. | Tracing and production evaluation | Follow one run across model and tool calls. Record version, latency, and outcome while protecting sensitive data. |

**A final test of understanding.** Someone says, “The agent answered incorrectly; we need a better model.” Can you construct three other explanations and distinguish them using evidence? A missing passage, a faulty tool, and a dropped observation can all produce the same wrong answer. Knowing how to isolate them is part of knowing how to build the system yourself.

### Further study

The [extended lesson collection](https://github.com/salmanfisal/agentic-ai/blob/724fcade739f3759036f78c6948d660d35a94f57/README.md) contains the earlier 52 lessons, numerical labs, and workshop exercises. Use it for additional practice after the corresponding chapter.

- [Python tutorial](https://docs.python.org/3/tutorial/) for functions, collections, iteration, and exceptions.
- [PyTorch learning basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) for tensors, automatic differentiation, and training.
- [Faiss documentation](https://faiss.ai/) for exact and approximate vector search.
- [Ollama tool calling](https://docs.ollama.com/capabilities/tool-calling) for the local model interface used in Chapter 8.
