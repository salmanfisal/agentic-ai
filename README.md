# How AI agents work

**A first course in models, tools, and decisions**

Imagine a child asks you, *“Will the library still be open when I get there?”* You understand every word. Can you answer yet?

You need at least two facts: **when the child will arrive** and **when the library closes**. You might ask the child for the first and consult the library timetable for the second. Once you have both, you can compare them. If the timetable is missing, you can say exactly what you still need to know.

You have just traced the behavior we want to give a computer. Understanding the sentence, finding a fact, comparing two times, and recognizing a missing detail are separate abilities. We will learn one at a time. By the end, you will write a program that can choose a tool, use its result, and recognize when to stop.

## Contents

**Part I · Understand the pieces**  
[1. What a program knows](#facts) · [2. How a model learns](#learn) · [3. How a language model answers](#words)

**Part II · Put the pieces together**  
[4. Give the model a tool](#actions) · [5. Remember what happened](#history) · [6. Follow an agent through a decision](#decision)

**Part III · Build independently**  
[7. Write the loop in Python](#build) · [8. Connect a real model](#connect) · [9. Design and test a different agent](#transfer)

**Further study**  
[How agents search documents](#search) · [Mathematics and advanced engineering](#depth)

---

<a id="facts"></a>

## 1. What a program knows

Imagine a timetable printed on a card. Wednesday’s closing time is 18:00. Cover the card and the fact still exists, but you can no longer read it. A program faces the same distinction: a fact can exist in the world without being available to the program.

### Give one fact a representation

A computer needs a convention for storing the fact. We could store the text “six in the evening.” For a comparison, a number is more convenient. Let midnight be zero and count the minutes since then. Six in the evening becomes 18 × 60 = **1080**. An arrival at 17:30 becomes 17 × 60 + 30 = **1050**. Now one comparison answers the question: 1050 comes before 1080.

There are three separate ideas here:

- **Data** holds an observation, such as a closing time of 1080.
- **An input** supplies the value for this particular question, such as an arrival time of 1050.
- **A function** names a rule you can apply repeatedly. In Python, `def` defines it and `return` gives its answer back to the caller.

```python
def arrives_before_closing(arrival, closing):
    return arrival < closing

print(arrives_before_closing(1050, 1080))  # True
print(arrives_before_closing(1080, 1080))  # False
```

Why use `<`? Our question asks whether the arrival is **before** closing. At exactly 18:00 the answer is false. If we wanted to know whether a building is open, we would also need its opening time and any closures. Precise questions tell you which data and rules you need.

**Try it on paper.** Change the closing time to 17:00 while keeping the arrival at 17:30. The answer changes because one fact changed. The comparison rule stays the same.

We could write this rule because we knew it in advance. But what rule recognizes that “When do you shut?” and “What time do you close?” ask the same thing? That question leads to learning from examples.

<a id="learn"></a>

## 2. How a model learns

Think of adjusting a kitchen scale with a calibration knob. Place a known weight on it, read the error, adjust the knob, and try again. A learning algorithm follows a similar pattern. Its “knobs” are numbers called **parameters**. The calculation that uses them is the **model**. Training adjusts the parameters using examples.

### See one adjustment happen

Suppose a model predicts minutes from hours using `prediction = w × hours`. We already know the conversion factor. Pretend we have to discover it so we can inspect the entire learning process.

1. Give the model an example: **2 hours corresponds to 120 minutes**. The 2 is the input. The 120 is the target we want it to predict.
2. Start the adjustable number `w` at 50. The prediction is 50 × 2 = **100**.
3. Measure the mistake. One possible **loss** is squared error: (100 − 120)² = **400**.
4. Try `w = 55`. Now the prediction is 110 and the loss is **100**. This adjustment improved the model on this example.
5. Test on a fresh input. With `w = 55`, three hours gives 165 minutes. The correct answer is 180. Improvement on one example still leaves work to do.

With many parameters, testing each possible adjustment becomes expensive. A **gradient** tells the training algorithm how the loss changes locally as each parameter changes. A **neural network** combines many adjustable computations. The numbers and operations grow, but the questions stay familiar: what did it predict, how far off was it, and which adjustment helps?

**One distinction to keep.** Training changes the knobs. Using the trained model on a new input is **inference**. When you build your first agent, you will use an already trained language model. Your job is to control what it sees and what actions your program can carry out.

<a id="words"></a>

## 3. How a language model answers

Read “She put the ice cream in the ___.” You can suggest *freezer* without knowing where any real person put anything. That small gap between a plausible completion and an observed fact explains both the usefulness and the limits of a language model.

A language model breaks text into units called **tokens**. A token may be a word, part of a word, or punctuation. During training, a common task is to predict the next token from the preceding ones. During generation, the model scores possible next tokens, chooses one according to a decoding rule, adds it to the text, and repeats. Repeating that operation can produce a whole explanation or a structured request.

### What changes when you add context?

Try reading each question using only the lines above it:

> **Page A**  
> When does the library close on Wednesday?

You understand the request. There is no closing time on the page.

> **Page B**  
> Regular Wednesday hours: 09:00–18:00.  
> When does the library close on a regular Wednesday?

Now **18:00** follows from a line you can point to. The information supplied for this particular request is the **context**. The instruction or question you send is part of the **prompt**. Adding the timetable changes the input; it takes no retraining.

> **Page C**  
> Regular Wednesday hours: 09:00–18:00.  
> On Wednesday 14 May the library closes at 15:00 for maintenance.  
> When does it close on Wednesday 14 May?

Now **15:00** is supported. This time the model has to use the exception as well as recognize the question. A confident answer of 18:00 would still be wrong. You can diagnose that failure by examining the page the model actually received.

So far a person has placed the right text on the page. To let a program obtain information during a conversation, we need a way for the model to ask for it.

<a id="actions"></a>

## 4. Give the model a tool

At an information desk, a visitor can ask a librarian to look up Wednesday’s hours. Saying the request aloud does not open the timetable. Someone must hear it, understand which day was requested, and perform the lookup.

A tool call has the same division of labor. A **tool** is a function the application makes available. A **tool description** tells the model when it is useful. An **argument** is an input supplied to that function. Here is a complete proposed call:

```json
{"name": "closing_time", "arguments": {"day": "Wednesday"}}
```

Read it aloud: “Please run the function named `closing_time`, using Wednesday as its day.” There is no closing time anywhere in that message. The answer becomes available only when the application executes the lookup.

| Moment | Example |
| --- | --- |
| Request from the model | Look up Wednesday. |
| Check by the application | Is this an allowed tool? Is there a day? |
| Observation from the tool | Wednesday’s regular closing time is 18:00. |
| Answer to the reader | On a regular Wednesday, the library closes at 18:00. |

A **schema** describes the shape of an acceptable request. For example, the tool can require a text field named `day`. Your code must still validate what arrives. The text `"Holiday"` might fit the required type while having no matching timetable entry. Return an explicit missing-record result so the application can handle that case.

**Change one detail.** A reader asks “When does it close?” without naming a day. If the timetable varies by day, what input would you send? There is no justified value yet. Asking “Which day?” is already a sensible next action.

<a id="history"></a>

## 5. Remember what happened

Imagine two librarians working different shifts. The first receives the question and finds Wednesday’s timetable. The second must speak to the reader. If the first leaves only the original question on the desk, the second has to start over. Leave the question **and** the lookup result, and the second has something to work with.

A program calls a language model in a similar way. It maintains an ordered record of messages called the **history**. On the next call, it supplies the relevant history to the model. Messages have roles so the receiver can distinguish a request from an observation.

| Role | What goes on the page |
| --- | --- |
| System | The application’s instructions, such as “Use the timetable for regular closing times.” |
| User | The reader’s actual question. |
| Assistant | The model’s proposed tool call or its answer. |
| Tool | The lookup result produced by the application. |

Follow the order with your finger: **user asks → assistant requests a lookup → tool reports 18:00 → assistant answers**. The final answer comes from another model call. That call can use 18:00 because the program added it to the history first.

The history is part of this run’s **state**, meaning information the application carries from one step to the next. To continue after a restart, the application would have to save and restore it. To remember a preference across different conversations, it would need a separate memory policy.

**Predict a bug.** The lookup succeeds, yet the assistant asks for the same lookup again. Before blaming the model, inspect the next request. Did it contain the observation, or did the program accidentally send only the original question?

<a id="decision"></a>

## 6. Follow an agent through a decision

We now have a model that can propose an action, a program that can perform it, and a history that carries the result forward. Put those together with a rule for repetition and you have an **agent loop**: ask the model what to do next, carry out a permitted action, record the result, and ask again until the run ends.

```mermaid
flowchart TD
    A[Read question and history] --> B{Model response}
    B -->|Answer or ask for clarification| C[Return text to reader]
    B -->|Request a tool| D[Validate and execute]
    D --> E[Add observation to history]
    E --> F{Turn budget left?}
    F -->|Yes| A
    F -->|No| G[Stop and report the limit]
```

### Trace three versions of one question

| Reader asks | Information available | Appropriate behavior |
| --- | --- | --- |
| “What does closing time mean?” | An ordinary definition is sufficient. | Explain directly. |
| “What is the regular Wednesday closing time?” | The day is known; the time is in the timetable. | Request a lookup, read its result, answer. |
| “Will I arrive before closing?” | The day and arrival time are missing. | Ask for those details. |

A **workflow** can prescribe exactly the same steps every time. The conversion in Chapter 1 needs only a function call when both numbers are supplied. An agent is useful when the next step depends on what the user means or what an earlier action revealed. The program can delegate that choice while keeping firm control over permissions and limits.

**Trace the harder question.** A reader says, “I arrive at 17:30 on a regular Wednesday. Is that before closing?” A lookup supplies 18:00. Converting the times to 1050 and 1080 gives the comparison you learned in Chapter 1. The answer is yes, by 30 minutes. Notice how little of the work required a model: interpreting the question and selecting the relevant action. Storing facts and comparing numbers are ordinary programming.

What if the model repeatedly asks for the same lookup? A **turn budget** limits how many times your application calls it. Your program needs this independent stopping rule even if the instructions ask the model to finish promptly.

<a id="build"></a>

## 7. Write the loop in Python

Start with an empty file named `agent.py`. Add the next three blocks in order. This first run uses Python’s standard library and a predictable stand-in for the model. That lets you learn what your program controls before introducing a model whose decisions vary.

### A. Give the program one source of facts

A Python dictionary stores values under keys. Here the keys are days. The times are fictional regular hours; a date-specific question would require another source. This small boundary is deliberate.

```python
import json

HOURS = {"monday": "17:00", "wednesday": "18:00"}


def execute(name, arguments):
    if name != "closing_time":
        return {"error": "Unknown tool"}
    if not isinstance(arguments, dict) or set(arguments) != {"day"}:
        return {"error": "Supply exactly one field named day"}
    day = arguments["day"]
    if not isinstance(day, str) or not day.strip():
        return {"error": "Day must be nonempty text"}
    closing = HOURS.get(day.strip().lower())
    if closing is None:
        return {"error": "No regular hours recorded for that day"}
    return {"day": day.strip().lower(), "regular_closing": closing}


assert execute("closing_time", {"day": "Wednesday"})["regular_closing"] == "18:00"
assert "error" in execute("closing_time", {"day": "Sunday"})
```

“Sunday has no record” and “the library is closed on Sunday” are different statements. Returning an error preserves the distinction. If you already know JavaScript, think of this check as the validation you would perform on data arriving at an API boundary.

### B. Write the controller

The parameter `decide` is a function we pass into the controller. It receives the history and returns the next assistant message. Passing the function in lets us swap a predictable response for a real model later. A loop repeats its indented block. A `return` exits the function.

```python
def run(question, decide, max_turns=4):
    history = [
        {"role": "system", "content": (
            "Use closing_time for regular library hours. Ask for the day if missing. "
            "Report missing records. You have no date-specific schedule."
        )},
        {"role": "user", "content": question},
    ]
    for _ in range(max_turns):
        message = decide(history)
        history.append(message)
        calls = message.get("tool_calls") or []
        if not calls:
            answer = (message.get("content") or "").strip()
            return answer or "Stopped: empty answer.", history

        for call in calls:
            request = call.get("function") or {}
            name = request.get("name", "")
            result = execute(name, request.get("arguments"))
            history.append({
                "role": "tool", "tool_name": name,
                "content": json.dumps(result),
            })
    return "Stopped: turn budget reached.", history
```

Read just the four verbs: **decide, append, execute, append**. The first append saves what the assistant requested. The second saves what the program observed. On the next iteration, `decide(history)` sees both. The branch with no tool calls returns the model’s text; that text can also be a clarification question.

### C. Watch the observation reach the answer

This scripted function plays both turns of one known conversation. It always requests Wednesday on the first turn. On the second it must read the actual result, so changing Wednesday’s stored time changes the answer.

```python
def rehearsal(history):
    last = history[-1]
    if last["role"] == "tool":
        record = json.loads(last["content"])
        return {"role": "assistant", "content": record["regular_closing"]}
    return {"role": "assistant", "content": "", "tool_calls": [
        {"function": {"name": "closing_time", "arguments": {"day": "Wednesday"}}}
    ]}


answer, trace = run("When does the library close on a regular Wednesday?", rehearsal)
assert answer == "18:00"
assert [m["role"] for m in trace] == ["system", "user", "assistant", "tool", "assistant"]
assert run("Wednesday hours?", rehearsal, max_turns=1)[0] == "Stopped: turn budget reached."
print(answer)
```

Run `python agent.py`. The output is **18:00**. Now change Wednesday’s stored time to 16:00 and update the two assertions that expect 18:00. Run it again. You have demonstrated that information travels from the timetable, through the tool message, into the answer. You have yet to demonstrate that the decision maker understands a new question. That is exactly what changes next.

<a id="connect"></a>

## 8. Connect a real model

The controller already accepts any function with the shape `decide(history) → assistant message`. An **adapter** is a small function that translates this interface into the format a model service expects. For Ollama, send the messages and the available tool descriptions to its chat endpoint. Pass the returned assistant message back to the controller.

Add this block to the same file. It uses the local server at port 11434 and an installed model that supports tool calling. The name in `OLLAMA_MODEL` must match your installation. [Ollama tool-calling documentation](https://docs.ollama.com/capabilities/tool-calling)

```python
import os
from urllib.request import Request, urlopen

TOOLS = [{
    "type": "function",
    "function": {
        "name": "closing_time",
        "description": "Look up the library's regular closing time for a weekday name.",
        "parameters": {
            "type": "object",
            "properties": {"day": {"type": "string", "description": "A day such as Wednesday"}},
            "required": ["day"],
            "additionalProperties": False,
        },
    },
}]


def ask_model(history):
    payload = {"model": os.environ["OLLAMA_MODEL"], "messages": history,
               "tools": TOOLS, "stream": False}
    request = Request("http://localhost:11434/api/chat",
                      data=json.dumps(payload).encode(),
                      headers={"Content-Type": "application/json"})
    with urlopen(request, timeout=90) as response:
        return json.load(response)["message"]


if os.environ.get("OLLAMA_MODEL"):
    answer, history = run(input("Ask a question: "), ask_model)
    for message in history:
        print(json.dumps(message, ensure_ascii=False))
    print(answer)
```

With Ollama running, use `ollama list` to find your model name. In PowerShell set `$env:OLLAMA_MODEL = "your-model-name"`. In Bash use `export OLLAMA_MODEL="your-model-name"`. Then run `python agent.py` and enter your question. If the connection fails before any assistant message arrives, check the local server and model name first.

### Read the trace like an engineer

Ask “What time do you shut on a regular Monday?” The wording differs from the tool name. Look for a request with **Monday**, a tool observation containing **17:00**, and a final answer consistent with it. Now ask “When do you shut?” Look for a request for the missing day. Finally ask about Sunday. The correct outcome acknowledges the missing record. A model may take the wrong route; each trace shows precisely where it departed from the expected behavior.

<a id="transfer"></a>

## 9. Design and test a different agent

Can you build another agent without copying the library example? Take a different question: *“Do I have enough flour to make two batches of this recipe?”* Before writing code, work it out yourself. If one batch needs 200 g and the cupboard contains 350 g, two batches need 400 g. You are short by 50 g.

### Turn that reasoning into a design

1. **Identify the facts.** Name the recipe, the number of batches, flour per batch, and the amount in the cupboard. Mark which facts the question supplies and which a tool must observe.
2. **Choose the smallest useful tools.** For example, one lookup reads a recipe and another reads pantry quantities. Define what each returns when an item is missing. Keep the multiplication and unit comparison deterministic.
3. **Define the decisions.** If several recipes match, ask which one. If the units are incompatible, ask for a conversion or return the limitation. If the evidence is complete, compare quantities and explain the difference.
4. **Write the loop from memory.** Sketch the history before and after each call. Decide where the turn limit belongs. Only then compare your design with Chapter 7.
5. **Prove the behavior.** Test a shortage, an exact match, a missing recipe, and an ambiguous quantity. Use a scripted decision maker first, then run those cases with a real model.

| Test | What counts as success |
| --- | --- |
| Need 400 g, have 350 g | Reports a **50 g shortage** using the observed amounts. |
| Need 400 g, have 400 g | Reports enough for exactly two batches. |
| Recipe exists, pantry has no flour record | Reports an unknown quantity. A missing record gives no measurement. |
| User supplies “two cups,” recipe expects grams | Recognizes that a compatible conversion is needed before comparison. |

**Your completion check:** hand your agent a new pantry amount without changing its prompt. Can you predict which tool result changes, which decision stays the same, and how the final answer changes? Can you identify the first incorrect step when a test fails? Those are observable signs that you understand the system you built.

---

<a id="search"></a>

## Further study · How can an agent search a shelf of documents?

Our timetable tool had a precise key: Wednesday. Suppose the question becomes “May I borrow a book for longer during exams?” The answer might sit in a handbook under *renewal policy*. You do not know the exact document key in advance. The new problem is **retrieval**, selecting material that can help answer a question.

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

### From a search result to an answer

**Retrieval-augmented generation (RAG)** means finding relevant source material and supplying it to a model when it generates an answer. It helps with changing information because you can update the documents and index independently of the model weights.

Consider a reader asking about an exceptional closing time. Imagine three passages: **A** gives the regular Wednesday closing time of 18:00, **B** says the room closes at 15:00 on a particular Wednesday for maintenance, and **C** gives borrowing limits. The question names that particular date. A and B are both relevant, but B supplies the exception. Returning only A can produce a plausible, incorrect answer.

1. **Prepare the collection.** Split documents into passages that keep a rule with its conditions. Keep the document ID, effective dates, and source alongside each passage. Splitting “except on maintenance days” from the rule can change what a reader infers.
2. **Retrieve candidates.** Search using embeddings, keywords, or both. Exact identifiers and dates can be particularly useful in keyword or metadata filters.
3. **Select evidence.** A reranker can score the relationship between the question and each candidate more closely. Read the selected passages together to resolve exceptions.
4. **Generate and verify.** Ask for an answer supported by the passages. “15:00 on the specified date, according to the maintenance notice” is verifiable. If the date is missing, asking for the date may be the right response.

**Diagnose before changing the prompt.** If B never entered the candidate set, inspect ingestion and retrieval. If B reached the model and the answer still says 18:00, inspect evidence selection and generation. These are different failure locations and need different tests.


<a id="depth"></a>

## Further study · How the mathematics and engineering fit together

### Derive the adjustment you saw in Chapter 2

Recall the two-hour example. If the weight is 50, the model predicts 100 instead of 120. Its loss can be written as $L(w)=(2w-120)^2$. Move the weight from 50 to 51: the loss falls from 400 to 324. That is the change over one whole step. The **derivative** tells us the slope at the starting point for an infinitesimally small step. For this function it is $4(2w-120)$, or −80 at 50. The minus sign tells us which direction goes downhill. With a learning rate of 0.05, gradient descent moves to $50-0.05(-80)=54$. The new loss is 144. You have just calculated one training update by hand.

### Choose your next topic by the question it answers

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
