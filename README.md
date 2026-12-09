# Agentic AI Engineering Handbook

Imagine someone opens your Angular app and asks, **“Should I follow up on ticket T-17?”** The ticket database knows how long it has waited. A policy document says when to follow up. A language model can explain the answer once your program gathers both pieces of evidence. This course teaches you to build the program that connects them.

Start with variables, lists, and functions. Familiarity with JavaScript helps. Use Python 3.11+ for the examples, including the asynchronous lessons. You can run the first agent offline with the Python standard library.

**How to study** · Read one lesson in order, trace its worked example on paper, then build its exercise from a blank file. Test an edge case and explain one design choice aloud. Open the deeper material when you want another scenario or a check on your reasoning.

## Reading map

| Stage | What you will learn | Lessons |
| --- | --- | ---: |
| [1. Python Engineering](#stage-1) | Get comfortable writing the Python that powers data pipelines, tools, and agents. | 4 |
| [2. Mathematics for AI](#stage-2) | Build the mathematical intuition you’ll apply to vectors, learning, and model evaluation. | 3 |
| [3. Mathematics & AI/ML Foundations](#stage-3) | Connect the math behind embeddings and retrieval to practical machine learning. | 15 |
| [4. Deep Learning & PyTorch](#stage-4) | Train, debug, and evaluate neural networks with reproducible experiments. | 3 |
| [5. LLM Engineering](#stage-5) | Turn language models into reliable application components. | 3 |
| [6. Fine-tuning & Model Optimization](#stage-6) | Decide when adapting model weights makes sense and measure the result. | 3 |
| [7. RAG & Knowledge Engineering](#stage-7) | Build document retrieval that can be inspected, tuned, and evaluated. | 3 |
| [8. Agentic AI Fundamentals](#stage-8) | Build a bounded agent loop with clear tools, state, and stopping rules. | 3 |
| [9. Agent Frameworks & Orchestration](#stage-9) | Represent agent behavior as explicit nodes and edges that can be debugged. | 3 |
| [10. Advanced Agentic Systems](#stage-10) | Compose specialized steps and measure which complexity pays off. | 3 |
| [11. AI Backend Engineering](#stage-11) | Serve agent capabilities behind APIs that support persistent sessions and streaming. | 3 |
| [12. Production AI Engineering](#stage-12) | Deploy and operate AI features under measurable quality and reliability targets. | 3 |
| [13. Portfolio & Career Preparation](#stage-13) | Package finished projects into demos you can explain and defend. | 3 |

**For hands-on work** · [Follow one request](#ticket-case) · [Build a support agent](#workshop) · [Portfolio projects](#projects)

**Your first five minutes** · A tool is a function your program can call. A model can request that function. Your application checks the request, runs it, and passes the result back. An agent loop repeats that exchange until it can answer or reaches a limit.

```python
tickets = {"T-17": "waiting for review"}

def lookup_ticket(ticket_id):
    return tickets.get(ticket_id, "unknown ticket")

assert lookup_ticket("T-17") == "waiting for review"
assert lookup_ticket("T-99") == "unknown ticket"
```

You now have the first tool. Read Stage 1 to turn it into a reliable Python component. Later, you will give a model permission to request it.

<a id="stage-1"></a>

## 1. Python Engineering

Get comfortable writing the Python that powers data pipelines, tools, and agents.

- [1.1 Python for JavaScript developers](#s1-l1)
- [1.2 Iteration and resource management](#s1-l2)
- [1.3 Typed, testable Python](#s1-l3)
- [1.4 Async programming](#s1-l4)

<a id="s1-l1"></a>

### 1.1 · Python for JavaScript developers

Begin at the point where a tool sends data back to your app. One event records one thing that happened, such as a ticket lookup finishing. A list holds the events in order; a dictionary holds the fields of one event, such as its ID. We will turn a list of events into rows for an Angular screen.

**Work through this question.** Your Angular screen shows a tool run twice after a retry. The server sent the event IDs [7, 7, 9]. How would you keep the original log while building a clean list for the screen?

**Choose what each collection remembers.** Keep [7, 7, 9] in a list because the order of events tells a story. Keep a set called seen for membership checks and a second list called clean for the display order. Read 7, add it to both. Read the next 7, find it in seen, skip it. Read 9, add it to both. Now clean is [7, 9]. A dictionary could hold a different answer, the count for each ID, giving {7: 2, 9: 1}.

**Take a view of the history.** Suppose clean holds dictionaries with id and tags fields. The expression [e['id'] for e in clean] builds the display IDs in one pass. clean[:1] builds a new list containing the first event. The slice ends just before index 1. Predict what happens if you append a tag to the event inside that slice.

**Trace what was actually copied.** The new list contains a reference to the same event dictionary. Mutating its tags changes what the original log displays too. This is the same trap as spreading an array of objects in JavaScript. If the UI owns only the tags, create a new dictionary and a new tags list for that event. Deep copying the entire history also isolates nested objects, at the cost of copying more data.

**Give the display rule a name.** Wrap the transformation in def display(events, *, limit=10). The star makes callers name the limit, so display(events, limit=2) tells you exactly what 2 means. An options dictionary {'limit': 2} can be unpacked with display(events, **options). The function can now build its display result without mutating the audit log.

One agent run needs two versions of the same story. The ordered history preserves every retry for debugging. The deduplicated display stays readable. Choosing the data structure and choosing which objects to copy are decisions about those two promises.

**Worked example · Trace a nested copy**

1. Start with event = {'tags': ['search']}. Assign draft = event.copy(). The dictionaries are distinct, but both 'tags' entries refer to one list.
2. Run draft['tags'].append('review'). Looking up event['tags'] now returns ['search', 'review'] because append changed the shared list.
3. To give the draft its own list, start from the original input and use draft = {**event, 'tags': list(event['tags'])}. Appending to this list leaves the original tags intact.

**Where this comes up.** A tool inspector displays original request metadata beside the user's edits. Copy the nested fields the editor can modify so a screen refresh still shows the input that actually ran.

<details><summary>Theory, terminology, and a second explanation</summary>

**Why does editing a copy sometimes change the original?**

In Python a name refers to an object. A list stores references in order, so you can reach an item by position. A dictionary connects a key to a value, so you can retrieve an event using its ID. Both collections let you change their contents after creation.

Copying an outer collection creates another container. The objects reached through its entries may still be shared. Think of spreading an object in TypeScript and then editing an array inside it. Before copying, decide which parts of the data the caller should own.

**Collections, comprehensions, and slicing**

Lists preserve order, dictionaries map keys to values, and sets keep unique members. A comprehension builds a collection from an iterable in one expression. For example, [x * 2 for x in values if x > 0] doubles positive values. The slice values[1:3] includes indices 1 and 2.

**Mutability, references, and shallow versus deep copying**

Assignment binds another name to the same object. A shallow copy creates a new outer collection but shares nested objects. If a = [[1]] and b = a.copy(), b[0].append(2) also changes a. Use copy.deepcopy(a) when nested mutable data needs independent ownership.

**Functions, unpacking, and keyword arguments**

Python calls can bind parameters by position or by name. In def search(query, *, limit=5), limit is keyword-only. Call search('Angular', limit=3), or unpack a dictionary with search(**{'query': 'Angular', 'limit': 3}). A parameter named *args collects extra positional arguments and **kwargs collects extra keyword arguments.

Draw the containers and the references between them before assuming a copy is independent.

</details>

**Practice**

- Group and deduplicate a list of tool events using Python collections.

<details><summary>Check your understanding</summary>

Two events have different IDs but both call lookup_ticket. Would deduplicating on the tool name preserve the audit story?

It would collapse legitimate separate calls. Use an event or operation identity that represents the duplicate you actually want to detect, and keep the raw ordered history.

</details>

**Connection.** You can represent one record. Next, handle a stream of thousands of records without keeping every one in memory.

[Further reading · The Python Tutorial](https://docs.python.org/3/tutorial/)

<a id="s1-l2"></a>

### 1.2 · Iteration and resource management

A Python list keeps its items ready in memory. A file of agent events may be too large to load that way. Iteration means asking for the next item when you need it. Resource management means releasing the file when you finish reading.

**Work through this question.** A trace file contains a million tool calls. You only need the first two failed calls. Would you wait for Python to load and filter the whole file before showing the first result?

**Follow one line at a time.** Imagine four lines with statuses ok, fail, ok, fail. A generator loops over the file and yields a parsed record only on fail. The first next() reads lines one and two, returns the second record, then pauses. The next call resumes at line three and returns the fourth. Pausing the function preserves its local position.

**Make the line numbers trustworthy.** Loop over enumerate(file, start=1) before filtering. The failures now carry line numbers 2 and 4, useful when inspecting the original log. Enumerating after filtering would label the same records 1 and 2. A generator expression can transform each yielded pair into its event ID without creating a second full list.

**Keep the resource alive for the consumer.** Open the file with a with block and consume the generator inside that block. Returning a generator over file from inside the block closes the file before the caller asks for a line. If you time this pipeline, start the clock before consuming it and stop after the second result. Timing only generator creation measures how long it took to prepare the iterator.

An iterator remembers where reading stopped. A generator expresses that pause in Python. The context manager controls the lifetime of the file. Together they let an agent inspect the start of a huge trace and close the file as soon as it has the evidence it needs.

**Worked example · Follow a generator through two reads**

1. Inside with open(path) as f, create lines = (line.strip() for line in f). Constructing this expression has yet to consume a line.
2. If the file contains A, B, C on separate lines, next(lines) returns 'A', then next(lines) returns 'B'. Calling list(lines) now returns ['C'].
3. A second list(lines) returns []. To read events again, reopen or rewind the file and create a new iterator. Consume it before exiting the with block.

**Where this comes up.** For an agent run with a long JSON Lines trace, stream records into counters. Keeping only counts and the current record bounds memory when each record is small, even as the trace grows.

<details><summary>Theory, terminology, and a second explanation</summary>

**How can a program read a large file one event at a time?**

An iterable can supply an iterator. An iterator keeps its current position and gives the caller the next item on demand. A generator is a convenient way to write one. At each yield it gives back a value and pauses with its local variables intact.

Laziness lets the consumer set the pace. If it asks for two events, a generator can stop reading after two. The file still needs a clearly defined owner and lifetime. A with block closes its handle even when parsing raises an exception.

**Iterators, generators, and generator expressions**

An iterator produces one item per next() call and raises StopIteration when exhausted. A function containing yield is a generator function. The expression (line.strip() for line in file) strips lines on demand, so process it while the file is open.

**zip, enumerate, map, filter, and reduce**

zip combines corresponding items and stops at the shortest input by default. enumerate adds indices. map transforms, filter selects, and functools.reduce folds a sequence into one result. For example, dict(zip(['name', 'limit'], ['search', 5], strict=True)) builds a dictionary and flags mismatched lengths.

**Decorators and context managers**

A decorator wraps or transforms a function when it is defined. A timing decorator can record elapsed time around calls. A context manager controls entry and cleanup. For example, with open('events.jsonl') as file closes the file even if parsing fails.

A generator is a one-pass source. Keep the underlying resource open for the duration of consumption.

</details>

**Practice**

- Stream JSON Lines with a generator and time it with a decorator.

<details><summary>Check your understanding</summary>

What happens if the millionth line contains the first failure?

The consumer waits while the generator scans to that line. Streaming keeps memory bounded by the current records, but the selection rule can still require reading the whole input.

</details>

**Connection.** A stream delivers one record at a time. The next question is whether each record has the shape your tool expects.

[Further reading · The Python Tutorial](https://docs.python.org/3/tutorial/)

<a id="s1-l3"></a>

### 1.3 · Typed, testable Python

You can now store and read a tool request. Before running it, decide which inputs count as valid. A type describes a value your code expects; a test checks what the code actually does with a particular input.

**Work through this question.** Your search tool accepts a limit from 1 to 50. A model sends {'limit': -4}. The JSON is readable. What piece of your system knows that this request makes no sense?

**Write down the promise.** An annotation such as limit: int helps a developer or type checker see the intended type. Python can still receive −4, which even has the correct type. The promise has two parts: an integer must arrive and its value must lie in an allowed range. A dataclass can carry the accepted configuration after checking it.

**Test the boundary before searching.** At the tool entry point, check that limit is an integer and 1 ≤ limit ≤ 50. Decide whether the string '5' is allowed. If you choose strict input, reject it too. A validation library such as Pydantic can express strict typing and bounds in a model. Translate validation failure into a small error the agent can use to correct the request.

**Make the test prove where failure happened.** Inject a fake search function that records each call. Pass 5 and expect exactly one call with 5. Pass −4 and expect an input error plus zero calls. Test 1 and 50 as accepted and 0 and 51 as rejected. Check the call count because a function could accidentally query the database and then return the right-looking error.

The schema describes a legal tool request, validation protects the actual operation, and the tests show the boundary works. Store the dependency versions with the project so another developer can reproduce the same validation behavior in a clean environment.

**Worked example · Specify a result limit**

1. Write the rule first. A search limit is a whole number between 1 and 50 inclusive. Decide whether a string such as '3' may be converted.
2. For a strict Python check, type(limit) is int accepts 3 and rejects True. Check the inclusive range next. Reject 0 and 51 before querying storage.
3. Test 1, 50, 0, 51, True and '3'. Assert the accepted values pass through and the rejected values never reach the search function.

**Where this comes up.** A search agent generates JSON arguments from a user request. A strict limit prevents an accidental request for thousands of results while the validation error gives the agent a chance to correct the call.

<details><summary>Theory, terminology, and a second explanation</summary>

**What makes a Python function a dependable tool boundary?**

A tool boundary is where data from a caller enters your application. A type hint helps an editor or checker reason about values. Runtime validation inspects the actual incoming value. A dataclass can bundle fields, while a validator can enforce field types and ranges.

A contract also specifies what happens when input is invalid. Validate before expensive work, raise a specific error, and let the API boundary translate it into a clear response. Tests should exercise both a typical request and the smallest examples that break the contract.

**Type hints, dataclasses, and Pydantic validation**

Type hints describe expected types for tooling. A dataclass generates boilerplate such as __init__. Pydantic models can validate runtime input as well. In a search tool, model the limit as an integer restricted to 1 through 50 and reject invalid requests before searching.

**Exceptions, logging, and pytest**

Catch specific exceptions at a boundary that can handle them. Log contextual details without credentials. In pytest, use pytest.raises(ValueError) to assert that a tool rejects a negative limit, then separately assert that a valid limit returns the expected result.

**Virtual environments, packaging, and dependency management**

A virtual environment isolates installed packages. Declare dependencies in pyproject.toml and use a lockfile where supported to reproduce versions. Create an environment with python -m venv .venv, install the project there, and verify tests run from a clean environment.

Define types, boundaries and failure behavior together. Reproduce the same checks in a clean environment.

</details>

**Practice**

- Build and test a typed function that validates tool arguments.

<details><summary>Check your understanding</summary>

A well-typed request times out after validation. Should the agent report a bad limit?

The request already passed the input checks. Report a service timeout separately so retry logic and the user receive an accurate account of what failed.

</details>

**Connection.** Once one call behaves predictably, several independent calls can share the time they spend waiting.

[Further reading · The Python Tutorial](https://docs.python.org/3/tutorial/)

<a id="s1-l4"></a>

### 1.4 · Async programming

A function that calls another service spends time waiting for a response. Async programming lets other work proceed during that wait. Start with two independent lookups and follow which one can run while the other waits.

**Work through this question.** A support assistant needs a ticket and its release notes. The ticket service takes two seconds and the notes service takes three. Neither request needs the other's answer. How long should the user wait?

**Draw two waiting periods.** If you await the ticket call before starting the notes call, the waits cover seconds 0–2 and 2–5. Start both at second zero and the waits overlap. Under these ideal timings both results are available at second three. The event loop can let another task run whenever the current coroutine yields while waiting for I/O.

**Distinguish creating work from scheduling it.** Calling an async Python function gives you a coroutine object. Creating two such objects alone does not start the requests. With await asyncio.gather(ticket(), notes()), the two coroutines are scheduled and their results are collected in input order. A synchronous, blocking HTTP call inside either coroutine would occupy the event-loop thread and undermine the overlap.

**Decide how much waiting is acceptable.** Suppose release notes now take 30 seconds. Set a deadline for that request and return a specifically labeled missing-notes result if the ticket alone is useful. Cancel unnecessary work when the user disconnects and release response streams in their async context managers. When 100 tickets arrive, a semaphore can cap simultaneous requests so one burst cannot occupy every downstream slot.

Concurrency follows the information dependencies. Independent tool requests may overlap. A response that depends on both still waits for the slower one or an explicit fallback. Measuring the wait and labeling any missing evidence keeps the answer honest.

**Worked example · Sketch a two-slot timeline**

1. Assume three independent requests A, B and C each spend 100 ms waiting. Run them in order and the idealized wall time is 300 ms.
2. With two slots, schedule A and B at time zero. Around 100 ms one slot frees and C starts. All three finish around 200 ms, excluding scheduling overhead.
3. If C stalls, a per-call timeout inside its slot lets the task release resources. Decide whether one missing result makes the whole answer unusable.

**Where this comes up.** An assistant loads a ticket, its public documentation and incident history. Fetch independent inputs together. Fetch a follow-up that needs the ticket's ID only after that ID arrives.

<details><summary>Theory, terminology, and a second explanation</summary>

**What is Python doing while a tool waits for a response?**

A coroutine describes work that can pause. A task schedules a coroutine on the event loop. When one task awaits an unfinished network operation, the loop can run a different ready task. This helps when independent operations spend time waiting.

Concurrency needs limits. A semaphore restricts how many calls enter an expensive section, while a timeout bounds the wait. Cancellation should propagate after cleanup so callers can abandon work when a browser tab closes or a deadline expires.

**Coroutines, tasks, and the event loop**

Calling an async function creates a coroutine. Awaiting it lets the event loop run other tasks while it waits for asynchronous I/O. Schedule two independent requests with asyncio.gather(fetch(a), fetch(b)). Synchronous blocking calls inside a coroutine still block the event loop.

**Timeouts, cancellation, and bounded concurrency**

Give I/O a deadline with asyncio.timeout and do cleanup when cancellation propagates. Bound parallel calls using a semaphore. For example, cap 100 enrichment requests at five concurrent calls and apply a per-request timeout so slow services cannot hold slots indefinitely.

**Async context managers and streaming**

An async context manager awaits setup and cleanup, and async for consumes an asynchronous stream. Use async with for an HTTP response and iterate through chunks inside the block so a disconnect or early exit releases the connection.

Map dependencies and deadlines before choosing how many requests to run concurrently.

</details>

**Practice**

- Fetch three independent inputs concurrently with a timeout and log the outcomes.

<details><summary>Check your understanding</summary>

The notes endpoint now requires the release ID found in the ticket. Can you still start both requests at second zero?

First fetch the ticket and extract its release ID. That dependency puts the two calls in sequence. Other independent calls can still overlap with either one.

</details>

**Connection.** You now have the Python pieces to execute tools. The next stage changes questions: how can a program turn observations into numerical scores?

[Further reading · The Python Tutorial](https://docs.python.org/3/tutorial/)

[Back to the reading map](#reading-map)

<a id="stage-2"></a>

## 2. Mathematics for AI

Build the mathematical intuition you’ll apply to vectors, learning, and model evaluation.

- [2.1 Functions and logarithms](#s2-l1)
- [2.2 Derivatives and gradients](#s2-l2)
- [2.3 Probability and uncertainty](#s2-l3)

<a id="s2-l1"></a>

### 2.1 · Functions and logarithms

In programming, a function receives an input and returns a result. In mathematics we focus on the relationship between those values. Studying that relationship helps us understand the scores, costs and probabilities an AI system produces.

**Work through this question.** Imagine a model choosing between two response tokens. It assigns the first answer-token a probability of 0.5 and, after that choice, the next a probability of 0.25. How would you score that exact two-token sequence?

**Multiply along one path.** Out of 100 imagined runs, about 50 take the first choice. About a quarter of those take the second. The path probability is 0.5 × 0.25 = 0.125. Multiplying works because the second probability already describes the choice after the first token. You have just used a function that maps two conditional probabilities to one sequence score.

**Ask how many halvings happened.** Starting from 1, one halving gives 0.5, two give 0.25, and three give 0.125. On a graph of (halvings, probability), the points (0,1), (1,0.5), (2,0.25) lie on the exponential curve 2 raised to minus the number of halvings. Turning the question around gives a logarithm. log₂(0.125) is −3 because 2⁻³ = 0.125.

**Replace a product with a running sum.** The token log scores are −1 and −2. Adding them gives −3, exactly the log of the joint probability. With many tiny probabilities, the product can fall below what the computer can represent. A sum of log scores can remain representable. On the real-number log graph the input must be positive. A zero-probability path is handled as negative infinity in log scoring.

The language model produces a probability at each step. A product describes one full path. A logarithm lets you accumulate that path score by addition while preserving the ordering of positive probabilities. You can compare alternatives, but a longer path also introduces more factors, so define what length comparison your application needs.

**Worked example · Compare two short sequences**

1. Assume a model gives the first sequence successive conditional token probabilities of 1/2 and 1/4. Multiplying gives 1/8.
2. Their base-two log scores are −1 and −2. Adding gives −3, and raising 2 to −3 recovers 1/8.
3. A second sequence with probabilities 1/2 and 1/2 has total log score −2. It outranks −3. A zero probability has no finite logarithm.

**Where this comes up.** A text generator can accumulate log probabilities while extending candidate sequences. Longer sequences accumulate additional nonpositive terms, so comparisons across different lengths need an explicit scoring choice.

<details><summary>Theory, terminology, and a second explanation</summary>

**Why do tiny probabilities often appear as log scores?**

A function gives one output for each input in its domain. A logarithm asks which exponent produces a positive input. For instance, log₂(8) equals 3 because 2³ equals 8. Equal steps on a log scale represent equal ratios.

Multiplying many small probabilities can produce numbers too small to represent reliably on a computer. Taking a logarithm turns a product into a sum. For a fixed log base greater than one, the larger original probability still gets the larger score.

**Functions, domains, and graphs**

A function maps each allowed input to one output. Its domain is the set of allowed inputs. For f(x) = x², every real x is allowed, outputs are nonnegative, and plotting x = −2, 0, and 2 gives 4, 0, and 4.

**Exponentials and logarithms**

An exponential raises a fixed base to a changing power. A logarithm inverts that operation. Doubling 8 to 16 changes log₂(x) from 3 to 4. In probability calculations, log(ab) = log(a) + log(b) lets you accumulate many positive factors as a sum.

Read a log score as the exponent needed to reconstruct the original positive value.

</details>

**Practice**

- Compare linear and logarithmic changes by plotting both.

<details><summary>Check your understanding</summary>

Two possible paths have base-two log scores −4 and −2. Which describes the more probable path, and by what factor?

The path with −2 has probability 1/4. The path with −4 has probability 1/16. Dividing gives a factor of four.

</details>

**Connection.** Knowing the output at one input leads to a new question: how quickly would that output change if you nudged the input?

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

<a id="s2-l2"></a>

### 2.2 · Derivatives and gradients

A derivative measures how sensitive an output is to a tiny change in an input. For a constant such as f(x) = 50, changing x never changes the output, so the derivative is zero. With that starting point, we can study functions whose slopes do change.

**Work through this question.** A toy model predicts search time as w × pages + b. For a two-page search the measured time is 5 milliseconds. Starting at w = 1 and b = 0, which small edit would reduce the model's error?

**Measure a change with the other knob held still.** The prediction is 2, giving an error of 2 − 5 = −3. Square the error to get a loss of 9. Increase w to 1.01 while keeping b = 0. The prediction becomes 2.02 and the loss is 2.98² = 8.8804. Over this small interval, loss changes by −0.1196 for a 0.01 change in w, a slope of −11.96.

**Follow the effect through the intermediate prediction.** Shrinking the interval gives the derivative at w = 1. For squared error, the slope with respect to the prediction is twice the error, or −6. Each extra unit of w changes the prediction by 2 because there are two pages. Combine the effects: −6 × 2 = −12. Multiplying these linked slopes is the chain rule.

**Give each knob its own slope.** Increase b by one small unit instead. Its slope on the prediction is 1, so the loss slope with respect to b is −6 × 1 = −6. Collect both partial derivatives into the gradient (−12, −6), ordered as (w, b). To lower the loss, move a short distance in the opposite direction. With step size 0.01, w becomes 1.12 and b becomes 0.06. The new prediction is 2.30 and loss falls to 7.29.

The input produces a prediction. Comparing that prediction with an observed target produces a loss. The chain rule traces how a tiny parameter change reaches that loss. Gradient descent uses that information to choose the next parameter values. This toy update has the same structure as a weight update in a much larger model.

**Worked example · Check a slope with two measurements**

1. Let loss L(w) = (2w − 3)². At w = 1 the inner value is −1. The outer square has slope 2 × (−1), while the inner expression has slope 2.
2. Multiply the slopes to get −4. A small increase in w should lower the loss near this point.
3. At w = 1.01 the loss is 0.9604, down from 1. The measured slope is (0.9604 − 1)/0.01 = −3.96, close to the derivative.

**Where this comes up.** If a model's training loss rises after a small update, estimating the slope for one weight by hand can reveal a sign error in a gradient implementation.

<details><summary>Theory, terminology, and a second explanation</summary>

**How can a tiny change tell us which direction reduces an error?**

A derivative measures how quickly one output changes when one input moves near its current value. You can estimate it by moving the input a small distance and dividing the change in output by that distance. The derivative is the limiting slope as the distance approaches zero.

When a function has several inputs, hold the others fixed to find each partial derivative. The resulting list is the gradient. For nested calculations, the chain rule multiplies local rates along a path, connecting an internal parameter to the final output.

**Derivatives and the chain rule**

The derivative measures the local rate of change. A constant has derivative zero. The chain rule multiplies derivatives of composed functions. For f(x) = (3x + 1)², multiply the outer derivative 2(3x + 1) by the inner derivative 3.

**Partial derivatives and gradient direction**

A partial derivative changes one input while holding the others fixed. The gradient collects all partial derivatives. For f(x, y) = x² + 3y², the gradient at (1, 2) is (2, 12). Its negative points toward the steepest local decrease.

The sign gives a local direction of change. The magnitude estimates how much the output responds to a small step.

</details>

**Practice**

- Differentiate a quadratic by hand and verify with a finite difference.

<details><summary>Check your understanding</summary>

If the training example had zero pages, could that example teach this model how w should change?

For zero pages the prediction equals b. Changing w has no effect on that prediction, so its gradient from this example is zero. The example can still update b.

</details>

**Connection.** You can describe how a score changes. Real observations also vary by chance. Next you’ll learn to reason about that uncertainty.

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

<a id="s2-l3"></a>

### 2.3 · Probability and uncertainty

Imagine the same classifier answering many requests. Some are easy and some are difficult. Probability describes how often an outcome is expected under particular conditions. The condition matters: accuracy among all tickets and accuracy among urgent tickets answer different questions.

**Work through this question.** Your agent flags tickets that may need escalation. It catches 9 out of every 10 genuine escalations. If it flags today's ticket, can you confidently say there is a 90% chance the ticket needs escalation?

**Count the people entering each group.** Imagine 1,000 tickets, of which 10 genuinely need escalation. Your detector flags 9 of those 10. Suppose it also flags 10 of the other 990 tickets. There are now 19 flagged tickets in one pile. Pick one uniformly from that pile. Nine of the nineteen are genuine, so the chance is about 47%.

**Read the condition before dividing.** Among genuine escalations, the flagged fraction is 9/10. Among flags, the genuine fraction is 9/19. Each denominator describes a different world you have restricted attention to. Bayes' rule reconstructs the second fraction from the chance of a flag given a true escalation, the base escalation rate, and the overall flag rate: (9/10 × 10/1000) ÷ (19/1000) = 9/19.

**Translate the fraction into expected work.** Give a randomly selected flag the value 1 if genuine and 0 otherwise. Its expected value is 9/19. Its variance is p(1−p), here (9/19)(10/19), because individual flags can still differ from that average. If the same rate holds for a future batch of 38 flags, expect about 18 genuine escalations. A particular batch can contain a different count.

An agent that routes work needs the probability relevant to its decision. The detector's catch rate answers a monitoring question. The fraction genuine among flags answers the reviewer's question. Counting real outcomes in the deployment population connects the two.

**Worked example · Count alerts in a batch of 1,000**

1. Suppose 10 of 1,000 requests contain an incident. A detector flags 8 of those 10, giving 80% incident detection.
2. It also flags 22 of the 990 ordinary requests. An analyst sees 30 alerts altogether.
3. Among the flagged requests, 8/30, about 27%, contain an incident. The remaining 22 alerts still consume review time.

**Where this comes up.** When building a ticket triage agent, estimate how many alerts a reviewer receives at the actual production incident rate. A benchmark containing equal numbers of incidents and normal tickets can give a misleading picture of the queue.

<details><summary>Theory, terminology, and a second explanation</summary>

**What does a positive flag tell us when the event is rare?**

Probability describes how much weight to assign to possible outcomes. Conditional probability restricts the group under consideration. An alert rate among genuine incidents answers a different question from the incident rate among alerts. The denominator tells you which group you are measuring.

Bayes' rule combines a starting frequency, or prior, with how likely the observation is under each possible explanation. For beginners, counting examples in each group often makes the calculation easier than memorizing a formula.

**Conditional probability and Bayes’ rule**

Conditional probability updates the chance of an event given evidence. Bayes’ rule gives P(A|B) = P(B|A)P(A)/P(B). If 10 of 100 documents are relevant and a filter flags 8 relevant plus 12 irrelevant documents, relevance among flagged documents is 8/20 = 40%.

**Distributions, expectation, and variance**

A distribution assigns probabilities to outcomes. Expectation is the probability-weighted average and variance is the expected squared distance from that average. For a fair 0-or-1 outcome, the mean is 0.5 and the variance is 0.25.

Write down the group after the word ‘given’ and count the denominator within that group.

</details>

**Practice**

- Update an estimate with Bayes’ rule and explain how the base rate affects it.

<details><summary>Check your understanding</summary>

A specialist queue has 100 genuine cases among 1,000 tickets. This time the detector flags 90 genuine and 9 other cases. How trustworthy is a flag there?

There are 99 flags, including 90 genuine cases. The chance is 90/99, about 91%. A higher base rate changes the meaning of a flag even with very similar detector behavior.

</details>

**Connection.** So far each calculation has used a few numbers. Next, organize many related measurements so a program can calculate with them together.

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

[Back to the reading map](#reading-map)

<a id="stage-3"></a>

## 3. Mathematics & AI/ML Foundations

Connect the math behind embeddings and retrieval to practical machine learning.

- [3.1 Linear Algebra](#s3-l1)
- [3.2 Vector Fundamentals](#s3-l2)
- [3.3 Vector Operations](#s3-l3)
- [3.4 Dot Product](#s3-l4)
- [3.5 Approximate Nearest Neighbor](#s3-l5)
- [3.6 Hierarchical Navigable Small World](#s3-l6)
- [3.7 Inverted File Index](#s3-l7)
- [3.8 Product Quantization](#s3-l8)
- [3.9 Matrix Operations](#s3-l9)
- [3.10 Statistics and Probability for ML](#s3-l10)
- [3.11 Calculus and Optimization](#s3-l11)
- [3.12 NumPy and Pandas](#s3-l12)
- [3.13 Supervised Learning](#s3-l13)
- [3.14 Unsupervised Learning](#s3-l14)
- [3.15 Neural Network Foundations](#s3-l15)

<a id="s3-l1"></a>

### 3.1 · Linear Algebra

Start with one ticket. Its waiting time, 3 days, is one number: a scalar. Store two measurements in a fixed order, such as [days waiting, number of replies], and you have a vector. Stack several tickets as rows and you have a matrix. Linear algebra is the mathematics of working with these objects.

**Work through this question.** A search tool has three support articles. For each one, count mentions of two ideas, password and payment. The rows are A [3, 1], B [0, 2], C [1, 1]. Before doing any math, what question does the number 2 answer?

**Name the axes before naming the object.** In row B the second slot counts payment mentions. The value 2 is one number, a scalar. Reading the whole row gives [0, 2], two ordered measurements describing one article. That row is a vector. The ordering matters because [2, 0] would describe a different article.

**Stack the articles and trace one lookup.** Put the three rows in the order A, B, C. This rectangular table is a matrix with shape (3, 2), read as three articles by two features. In NumPy, X[1, 1] gives 2 because indexing starts at zero. X[:, 1] means every row in column 1, giving [1, 2, 1], the payment counts across the collection.

**Keep the row when the tool expects a batch.** Ask NumPy for X[1] and you receive shape (2,), a vector. Ask for X[1:2] and you receive shape (1, 2), a table containing one row. Both hold the numbers 0 and 2. An API that expects a batch of articles may iterate over the first axis, so passing the vector could make it iterate over two individual numbers.

A retrieval pipeline can store one document per row and one measured quantity per column. A scalar reads one cell, a vector carries one article, and a matrix carries the collection. Learned embeddings replace the counts with learned coordinates, while the row-and-column bookkeeping remains.

**Worked example · Read a two-document matrix**

1. Choose the column order ['reset', 'card', 'pin']. The document 'reset pin' has row [1, 0, 1]. The document 'card pin pin' has row [0, 1, 2].
2. Stack the rows. The shape is (2, 3) because there are two documents and three features. The entry at row 1, column 2 using zero-based indexing equals 2.
3. In NumPy, X[0] has shape (3,), while X[0:1] has shape (1, 3). The slice retains the document axis for code that expects a batch.

**Where this comes up.** An embedding endpoint may accept a batch even when a user enters a single question. Retaining the batch axis lets one implementation serve both one question and a hundred.

<details><summary>Theory, terminology, and a second explanation</summary>

**How does a table of documents become something a model can calculate with?**

A scalar holds one measurement. A vector holds a sequence of measurements, and a matrix arranges them into rows and columns. The same numbers can describe different objects depending on their shape and on the meaning assigned to each axis.

Imagine representing each document by its counts of three words in a fixed vocabulary. Each document gets one row with three entries. Stacking those rows into a matrix allows one operation to score a whole batch against a query. Learned embeddings use a similar arrangement with learned coordinates.

**Scalars, vectors, and matrices**

A scalar is one number, a vector is an ordered collection of numbers, and a matrix is a rectangular array. A single model score is a scalar, one document embedding is a vector, and 100 embeddings of length 384 form a 100 × 384 matrix.

**Dimensions and shapes**

Shape tells you the size along each axis. In NumPy, a shape of (384,) is a rank-one array, while (1, 384) reserves an axis for the batch. Both contain 384 entries, but transposing the former leaves its shape unchanged.

Name every axis and check its size before interpreting the values.

</details>

**Practice**

- Identify the shape of a dataset, an embedding, and a batch of embeddings.

<details><summary>Check your understanding</summary>

Your encoder returns shape (4, 384) after processing four article chunks. What does its second row represent? What shape preserves that chunk as a batch?

The second row contains 384 coordinates for the second chunk. X[1:2] selects the chunk while retaining shape (1, 384). X[1] would return shape (384,).

</details>

**Connection.** You can recognize the containers. Next, look inside a single vector to understand what a coordinate, length and direction tell you.

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

<a id="s3-l2"></a>

### 3.2 · Vector Fundamentals

The last lesson organized measurements into rows. Zoom in on one row, [3, 4]. As an ordered pair it identifies a point; drawn from the origin it also gives an arrow. Its length and its direction answer different questions. We’ll need that distinction when comparing two items.

**Work through this question.** Two troubleshooting articles mention password resets and billing errors. A has counts [3, 4] and B has [6, 8], ordered as [password, billing]. Are they different because of their subject mix or because one contains more mentions?

**Imagine walking to the article.** Start at the origin of a sheet of graph paper. For A walk three units to the right along the password axis, then four up the billing axis. Draw an arrow directly from the origin to your destination. Those two coordinates locate the end of one vector. B lands twice as far along the same line because both coordinates doubled.

**Separate size from direction.** The direct distance for A is √(3² + 4²) = 5. For B it is √(6² + 8²) = 10. This straight-line length is the Euclidean norm. The direction tells you the ratio of the coordinates. A and B share that ratio. A third article C = [4, 3] also has length 5, yet points closer to the password axis.

**Choose which difference the search should notice.** If the question is about topic mix, A and B should look alike. If the question is how many mentions an article has, their size matters. And if one encoder writes [billing, password] while the other writes [password, billing], neither lengths nor matching component products can rescue comparisons made under the wrong feature labels.

A vector represents an item after you decide what the coordinates mean. The length and direction capture different information. Before using a similarity formula in a search agent, decide which information the representation was designed to preserve.

**Worked example · Compare three support documents**

1. Use [payment mentions, refund mentions]. Document A is [3, 4]. Its length is √(3² + 4²) = 5.
2. Document B is [6, 8]. Its length is 10 and the refund-to-payment ratio is still 4/3. A and B point the same way.
3. Document C is [4, 3]. It has length 5, yet payments now outnumber refunds. Length alone loses that distinction.

**Where this comes up.** A support search feature may want short and long articles on a similar mix of topics to rank together. Choose whether document length should influence relevance before choosing a scoring rule.

<details><summary>Theory, terminology, and a second explanation</summary>

**What does it mean for two feature vectors to point in the same direction?**

A vector gives one coordinate per feature. Its meaning depends on using the same features, units and order across records. In two dimensions you can picture a vector as an arrow from the origin to its endpoint. Many-dimensional vectors follow the same rules even when they are hard to draw.

Length measures total magnitude. Direction captures the proportions among coordinates. Doubling every entry stretches the arrow while keeping its direction. For text counts that might indicate a longer document discussing topics in the same proportions.

**Vector coordinates and dimensions**

A coordinate is one entry of a vector, and the dimension is the number of entries. A feature vector [70, 2] could mean [price, days to ship]; reversing those entries changes the meaning. Compare vectors only when their coordinate systems match.

**Magnitude, direction, and feature representations**

Magnitude is vector length and direction is its orientation. The vector [3, 4] has length 5 and points in the same direction as [6, 8]. In feature vectors, differences in units can dominate length, so choose scaling based on the meaning of each feature.

Equal lengths can hide different feature mixtures. Equal directions can hide different sizes.

</details>

**Practice**

- Write a feature vector for three sample items and explain each dimension.

<details><summary>Check your understanding</summary>

An article D has counts [0, 0]. Can you say it points in the same direction as A?

D stays at the origin, with length zero. It provides no direction at all. A search tool needs a fallback for this case before it compares directions.

</details>

**Connection.** Once you can distinguish length from direction, you can change one while preserving the other. That is the reason to study vector operations.

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

<a id="s3-l3"></a>

### 3.3 · Vector Operations

You already know that [3, 4] has length 5. Multiply both coordinates by 2 and you get [6, 8]: same direction, twice the length. Dividing each coordinate by the original length does the reverse kind of scaling. The result [0.6, 0.8] has length 1. This operation is L2 normalization.

**Work through this question.** Yesterday a support guide had counts [3, 4] for password and billing topics. An editor removes one password mention and adds two billing mentions. What changes when you treat those edits as a vector of their own?

**Represent a change in the same coordinates.** The edit is [−1, 2]. Add the matching slots: [3 + (−1), 4 + 2] = [2, 6]. To recover what happened, subtract yesterday's vector from today's: [2 − 3, 6 − 4] = [−1, 2]. In NumPy arrays the plus operator adds coordinates. For two ordinary Python lists it concatenates their contents. Convert to arrays or explicitly pair the values.

**Distinguish scaling from feature weighting.** Doubling yesterday's entire vector gives 2 × [3, 4] = [6, 8]. The topic mix stays the same. Giving password twice the weight of billing uses a vector of weights: [2, 1] multiplied component by component with [3, 4] gives [6, 4]. Now the direction changes. Predict which operation would change how a direction-based search ranks documents.

**Keep direction while fixing length.** Yesterday's length was √(3² + 4²) = 5. Divide both coordinates by that one length to get [0.6, 0.8]. Its length is √(0.36 + 0.64) = 1. Doubling the original gives length 10, so [6, 8] normalizes to the same [0.6, 0.8]. This is L2 normalization. Dividing each coordinate by itself would erase the ratio that tells you the topic mix.

**Treat an empty measurement deliberately.** An empty article gives [0, 0], whose length is zero. Dividing by that value is undefined. Have the retrieval pipeline skip the empty chunk or return an explicit marker that says its direction is unavailable. Otherwise one empty input can introduce invalid scores into a whole batch.

Use addition and subtraction to express updates, weights to change the importance of dimensions, and normalization to preserve a direction at unit length. These decisions prepare the document vectors for a dot product that can compare them with a query.

**Worked example · Normalize a change in activity**

1. Yesterday's activity was [2, 1] and today's is [5, 5], measured in the same two categories. Subtract yesterday from today to get the change [3, 4].
2. Compute its length as √(9 + 16) = 5. Divide both coordinates by 5 to get [0.6, 0.8]. Its length is √(0.36 + 0.64) = 1.
3. A second customer changes by [6, 8]. Dividing by 10 produces the same direction. If there is no change, [0, 0] should be recorded or skipped explicitly.

**Where this comes up.** A dashboard groups similar patterns of change across teams of different sizes. Normalizing reveals direction, while keeping the original norm separately preserves the scale of each change.

<details><summary>Theory, terminology, and a second explanation</summary>

**How do we compare directions while removing differences in length?**

Vector operations act on matching coordinates. Addition combines corresponding amounts, subtraction gives a displacement, and multiplying by a scalar changes every coordinate by the same factor. These operations assume consistent feature definitions and units.

Normalization divides each coordinate by the vector's length, producing a unit vector with its original direction. The Euclidean norm is the square root of the sum of squared coordinates. The zero vector has no direction, so it needs a deliberate handling rule before division.

**Vector addition and subtraction**

Add or subtract vectors by combining corresponding coordinates. For a = [3, 4] and b = [1, 2], a + b = [4, 6] and a − b = [2, 2]. Interpret a − b as the displacement from b to a.

**Scalar multiplication and element-wise multiplication**

Scalar multiplication scales every entry by the same number: 2 × [3, 4] = [6, 8]. Element-wise multiplication uses one factor per coordinate: [3, 4] * [2, 5] = [6, 20]. A dot product sums those coordinate products to give 26.

**Magnitude and unit vectors**

The Euclidean norm is the square root of the sum of squared entries. For [3, 4] it is √(9 + 16) = 5. Dividing by 5 yields [0.6, 0.8], a unit vector in the same direction.

**Normalization and zero-vector handling**

Normalize a nonzero vector with v / ||v|| to remove its length from similarity calculations. For [0, 0], its norm is zero and its direction is undefined. Check the norm before dividing and reject or handle zero vectors according to your application’s contract.

Choose a zero-vector policy and keep the original magnitude if the application needs it later.

</details>

<details><summary>NumPy notebook · shape, length, and direction</summary>

```python
import numpy as np

values = np.array([20, 30, 40, 50])
print(values.reshape(2, 2).tolist())  # [[20, 30], [40, 50]]
a = np.array([1, 2, 3, 4, 5, 6])
b = np.array([20, 30, 40, 50, 60, 70])
print(a.size, np.linalg.norm(a), a @ b)  # 6, sqrt(91), 1120
```

For [3, 4], [6, 8], and [9, 12], normalization gives [0.6, 0.8] every time. Cosine therefore ties them for any fixed nonzero query. If your application needs to break the tie, preserve another meaningful signal, such as the document’s date.

</details>

**Practice**

- Implement addition, subtraction, and scalar multiplication.
- Implement the norm and normalization with a zero-vector check.

<details><summary>Check your understanding</summary>

A teammate normalizes [3, 4] by dividing by 7, the sum of its entries. Did that create a Euclidean unit vector?

Its Euclidean length is 5/7. Dividing by 7 makes these nonnegative entries sum to one, useful for proportions. Dividing by 5 produces the unit length needed here.

</details>

**Connection.** Normalization gives you control over whether length affects a comparison. Next you need a calculation that compares two vectors and produces one score.

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

<a id="s3-l4"></a>

### 3.4 · Dot Product

The previous lesson described one vector at a time. A search system has two: a question and a candidate passage. How can it turn those two lists of numbers into one score? The dot product multiplies each pair of matching coordinates and adds the results. We’ll work out what that score keeps, and what normalization can erase.

**Work through this question.** Imagine building search for a support desk. A user cares strongly about password resets and a little about billing. Write those priorities as q = [2, 1]. Article A covers those topics at levels [3, 0], article B at [2, 2]. Which article should the agent read first?

**Turn each matching feature into a vote.** For A, password contributes 2 × 3 = 6 points. Billing contributes 1 × 0 = 0. Total 6. For B the two contributions are 2 × 2 = 4 and 1 × 2 = 2. Total 6 again. The tie is meaningful: B lost two password points and gained two billing points. Pair matching coordinates, multiply each pair, then add the products. That rule is the dot product.

**Change the question and keep the articles.** Make the query entirely about password resets: q = [1, 0]. Predict the ranking before multiplying. A now scores 3, B scores 2. The zero coordinate switches billing off. In learned embeddings coordinates can be negative too. With q = [2, 1], a hypothetical vector [1, −2] gives 2 − 2 = 0. Its contributions cancel. For two nonzero vectors this zero dot product means their directions are perpendicular.

**Notice when length changes the answer.** Restore q = [2, 1]. Duplicate A's counts to make A′ = [6, 0]. Its raw score jumps to 12 even though its topic mix stayed exactly the same. The geometric formula explains why: q · d = length(q) × length(d) × cos(angle). Doubling the document's length doubles its score. That may suit a model trained to use raw dot scores. It can also reward repetition in a count-based search.

**Compare direction only and explain the previous tie.** Divide the dot score by both lengths to get cosine similarity. The query's length is √5. For A the score is 6/(√5 × 3) ≈ 0.894. For B it is 6/(√5 × √8) ≈ 0.949. The raw scores tied, but B points closer to the query's direction. A′ still gives 12/(√5 × 6) ≈ 0.894. Once both sides are unit vectors, their dot product directly gives this cosine score. A vector of length zero has no direction, so its cosine similarity is undefined.

If [3, 4], [6, 8], and [9, 12] represent three documents, their lengths are 5, 10, and 15. Divide each vector by its own length and all three become [0.6, 0.8]. Every query therefore gives them identical cosine scores. Search cannot recover a distinction those coordinates discarded. If you need the exact document, use its ID; if you need the most useful one, compare their text or relevant metadata. The question becomes a vector, every document supplies another vector, and one scalar per document lets the retriever sort the candidates. The score depends on the features and the metric. Follow a single score all the way back to the terms that produced it before interpreting a high rank as useful evidence.

**Worked example · Rank the same documents twice**

1. Let query q = [1, 1]. Document A = [2, 2] scores 1×2 + 1×2 = 4. Document B = [5, 0] scores 5. Raw dot product ranks B first.
2. The lengths are √2 for q, √8 for A and 5 for B. Cosine(q,A) = 4/(√2 × √8) = 1. Cosine(q,B) = 5/(√2 × 5) ≈ 0.707.
3. A matches the query's proportions exactly. B wins the raw ranking because of its large first coordinate. For unit vectors the dot product equals cosine similarity.

**Where this comes up.** In a document search app, use the similarity convention supported by the embedding model. Evaluate a few known query and document pairs before changing normalization, since it can reorder results.

<details><summary>Theory, terminology, and a second explanation</summary>

**Why might two similarity scores disagree about the best document?**

The dot product multiplies pairs of corresponding coordinates and adds the products. Each positive product adds support and each negative product subtracts support. The output is one number. Matching coordinate definitions and dimensions are essential for the score to have meaning.

Geometrically the dot product equals the product of the two lengths and the cosine of their angle. For nonzero vectors, dividing by both lengths yields cosine similarity. This exposes whether a large raw score comes mainly from strong alignment or from a candidate's length.

**Compute the dot product by hand and interpret its sign.**

Multiply matching coordinates and sum them: [2, 3] · [4, 5] = 2×4 + 3×5 = 23. For two nonzero vectors the sign indicates whether the angle is acute (positive), obtuse (negative), or 90° (zero). Validate equal lengths before pairing entries in Python.

The dot product turns two vectors into one number. Pair coordinates that represent the same dimension, multiply each pair, then add the products. Positive and negative terms can cancel. For nonzero vectors, a zero result means their directions are perpendicular. If either input is the zero vector, the score is also zero, but the angle is undefined.

Take a = [2, 3, 4] and b = [4, 8, 6]. The three products are 8, 24, and 24, so the result is 56. Now try [2, 3] and [3, −2]: 2×3 + 3×(−2) = 0. Both vectors have length √13. The zero comes from cancellation, and the vectors are perpendicular.

**Relate dot product to angle and vector magnitude.**

The identity a · b = ||a|| ||b|| cos(θ) shows that raw dot product depends on both alignment and length. For a = [1, 0] and b = [3, 4], the angle has cosine 3/5, and the dot product is 1×5×3/5 = 3.

The formula a · b = ||a|| × ||b|| × cos(θ) splits the score into direction and length. Multiplying one vector by a positive number preserves its direction and scales the dot product by that number. This matters when comparing embeddings whose norms differ.

Use query q = [1, 0] and candidate b = [3, 4]. The length of b is 5, and its component pointing along q is 3. Therefore cos(θ) = 3/5. Doubling b gives [6, 8], so the dot product grows from 3 to 6 while the cosine stays at 0.6.

**Compare dot product with cosine similarity after normalization.**

Cosine similarity divides the dot product by both vector norms. For query [1, 0], raw dot product ranks [3, 4] above [1, 0] (3 vs. 1). Cosine reverses that order (0.6 vs. 1). If all vectors are normalized to unit length, dot product equals cosine.

Cosine similarity compares directions by dividing the dot product by both norms. L2 normalization sets each nonzero vector’s norm to one, so dot product on normalized vectors is cosine similarity. In a retrieval system, use the similarity metric expected by the embeddings and the index. A zero vector can have a dot product but has no cosine similarity.

Rank three candidate documents for q = [1, 0]. A = [1, 0] scores 1 by dot product and 1 by cosine. B = [3, 4] scores 3 and 0.6. C = [−1, 0] scores −1 on both. Raw dot product ranks B → A → C. Cosine ranks A → B → C because A points directly along the query.

A dot product measures alignment and scale together. Inspect vector norms when a ranking surprises you.

</details>

<details><summary>Python lab and expected result</summary>

Run this in Python 3.10 or later. Trace the two rankings before running the code, then change B to (6, 8) and run it again.

```python
from math import hypot, isclose

def dot(a, b):
    if len(a) != len(b):
        raise ValueError("Vectors must have the same dimensions")
    return sum(x * y for x, y in zip(a, b))

def cosine(a, b):
    score = dot(a, b)
    norm_product = hypot(*a) * hypot(*b)
    if norm_product == 0:
        raise ValueError("Cosine requires nonzero vectors")
    return score / norm_product

query = (1, 0)
documents = {"A": (1, 0), "B": (3, 4), "C": (-1, 0)}

def rank(score):
    return sorted(documents, key=lambda key: score(query, documents[key]),
                  reverse=True)

assert dot((2, 3, 4), (4, 8, 6)) == 56
assert dot((2, 3), (3, -2)) == 0
assert isclose(cosine(query, (6, 8)), 0.6)
assert rank(dot) == ["B", "A", "C"]
assert rank(cosine) == ["A", "B", "C"]

for function, a, b in [(dot, (1,), (1, 2)), (cosine, (0, 0), query)]:
    try:
        function(a, b)
    except ValueError:
        pass
    else:
        raise AssertionError("Expected ValueError")

print("Dot product:", rank(dot))
print("Cosine:", rank(cosine))
```

Both with B = (3, 4) and B = (6, 8), all assertions pass. The raw ranking is B, A, C. The cosine ranking is A, B, C.

**What is [1, 2, −1] · [3, 0, 4], and what does its sign tell you?**

3 + 0 − 4 = −1. The two nonzero vectors form an obtuse angle.

**If you double a nonzero document vector, which score changes for a fixed nonzero query?**

The raw dot product doubles, so it can change the ranking. Cosine stays the same because the document norm doubles too.

**Why should the implementation validate vector dimensions before calling zip?**

Without validation or strict mode, zip stops at the shorter input and silently calculates a score over only the shared prefix.

</details>

**Practice**

- Implement dot(a, b) in Python and reject mismatched lengths.
- Rank three example embeddings by dot product, then compare with cosine similarity.

<details><summary>Check your understanding</summary>

For q = [2, 1], article C = [4, 2] and article D = [2, 1] have the same mix as the question. Predict their raw and cosine rankings before calculating.

C gives 2 × 4 + 1 × 2 = 10 and D gives 2 × 2 + 1 × 1 = 5, so C wins by raw dot product. Both point in exactly the query's direction, so both have cosine similarity 1.

Build a Python search function that accepts a query, document vectors, k, and a metric. Return the top k document IDs with their scores. Start from a blank file and use the lesson only when you get stuck.

- Check that raw dot product and cosine produce different rankings on the lesson dataset.
- Define a stable tie-breaker by document ID. Verify that duplicate scores return the same order across runs.
- Test invalid dimensions, zero vectors for cosine, and an empty index. Decide how to handle k outside the available range and document the behavior.

**Interview prompt.** Why can a document with weaker directional alignment rank first? Explain when you would normalize stored vectors and where you would validate inputs.

</details>

**Connection.** You can now score one candidate. With a million candidates, scoring every one may take too long. Approximate nearest-neighbor search is the next lesson because it decides which candidates get scored.

[Further reading · NumPy · Dot product](https://numpy.org/doc/stable/reference/generated/numpy.dot.html)

<a id="s3-l5"></a>

### 3.5 · Approximate Nearest Neighbor

In the dot-product lesson you ranked passages by a score. Here we study the search itself. A nearest neighbor is the stored item closest to the query under a chosen rule. Exact search checks every item. Approximate search takes a shortcut that can miss a close item. We’ll use distances on a number line so you can see exactly which item gets missed.

**Work through this question.** Your support agent retrieves the two closest guide sections to a question. Imagine a tiny embedding with one coordinate so you can see every distance. The question sits at 4.9. Guide A sits at 4.8, B at 5.1, C at 4.0 and D at 8.0. Which two would a full search return?

**Build an answer key you can check.** Subtract the query coordinate from each guide coordinate and take the absolute value. The distances are 0.1 for A, 0.2 for B, 0.9 for C and 3.1 for D. Smaller means closer under this metric. Score everything and sort, and your exact top two are A and B. In real retrieval the coordinates come from an encoder and you choose a compatible distance or similarity measure.

**Trade a shorter search for a possible miss.** Before any questions arrive, group the guides into two lists using representative centers 4 and 6. Assign each guide to its closer center. A and C join the first list, B and D the second. For the new query, the center distances are 0.9 and 1.1. Search only the first list and you return A and C. C did not beat B on distance. B never entered the competition.

**Count what the shortcut actually recovered.** Exact top two: {A, B}. Approximate top two: {A, C}. Only A overlaps, so recall@2 = 1/2. Search both lists and the candidate set contains all four guides, recovering A and B. In this example that returns recall@2 to 1 and doubles the number of guide comparisons from two to four. The index also needed two center comparisons. With just four guides a shortcut offers little reason to exist.

**Test the trade-off at application scale.** For a large collection, searching a few promising lists can avoid scoring most guides. The number of lists searched in this kind of index is called nprobe. Hold the corpus, queries, metric and k fixed, compare several settings against exact results, and measure elapsed time over many requests. Fewer comparisons suggest less work. Timing tells you whether the actual implementation is faster.

**Ask what the language model can now see.** Suppose B contains the only troubleshooting exception and C contains a similar but incomplete rule. If the retriever passes A and C to the model, that exception is absent from its evidence. If even exact search failed to surface the exception, widening the approximate search would not fix that problem. You would need to inspect the representation, chunk boundaries or ranking itself.

The encoder maps questions and passages into a shared space. The metric defines closeness. The index chooses where to look. The scorer ranks the visited candidates, and the selected passages become the model's context. An exact baseline tests the shortcut. Separately checking whether the passages answer the question tests the usefulness of the whole retrieval pipeline.

**Worked example · Measure one approximate search**

1. For k = 3, suppose an exact search returns chunk IDs [A, B, C]. An approximate search on the same vectors returns [A, C, D].
2. The two lists share A and C. Recall@3 is 2/3, about 67%. Returning the right IDs in a different order would still count them as matches.
3. Repeat using a fixed collection of realistic queries. Average recall and record a latency distribution, including the slow tail. Compare settings at the same k and metric.

**Where this comes up.** A RAG assistant first retrieves chunks, then passes selected text to a language model. If the index skips the sole chunk with a required fact, the generation step lacks that evidence. Track retrieval agreement and answer quality independently.

<details><summary>Theory, terminology, and a second explanation</summary>

**How can a search engine skip most documents and still retrieve useful neighbors?**

Start with exact nearest-neighbor search. Represent a question and each document chunk as vectors from the same embedding model. Score every candidate under the same metric, sort them, and keep the best k. This gives a reference ranking for that dataset and metric.

An approximate nearest-neighbor index organizes the vectors ahead of time so a query can skip candidates that appear unpromising. It trades the possibility of overlooking a true neighbor for less work during a search. Recall@k measures agreement with the exact top k. Human relevance is a separate question.

**Exact versus approximate search**

Exact search scores every candidate and returns the true top k for the chosen metric. Approximate nearest neighbor (ANN) search uses an index to spend work on promising candidates. If a search skips the region containing the true nearest vector, it can return a close result while missing the exact best match.

Exact nearest-neighbor search provides a reference ranking for a fixed metric. An ANN index uses structure such as a graph or coarse clusters to find promising candidates and spends less work scoring vectors. This can miss a true neighbor. An exact reference lets you measure how often that happens.

Suppose exact search gives [A, B, C] for a query. An approximate search explores one cluster and returns [A, C, D]. D can be very similar to the query even though B was closer. Increasing coverage may recover B at the cost of scoring more vectors.

**Recall@k, latency, and index trade-offs**

Recall@k is the overlap between the exact and approximate top k divided by k. If four of the exact top five appear in the approximate list, recall@5 is 0.8. Benchmark both methods with the same queries, metric, and k, then compare recall, latency, build time, and index size.

Recall@k compares the two top-k sets, so a reordering alone does not lower recall. Latency measures how long queries take. Measure them together on a fixed workload, ideally with enough repeated queries to report a median and a p95. Keep the metric, dataset, and k fixed.

For exact [A, B, C] and approximate [A, C, D], there are two shared IDs, so recall@3 is 2/3. If scanning a second cluster recovers B and produces [A, B, C], recall rises to 1.0. Record how many candidates were scored, then time larger workloads to see the actual latency cost.

**Where ANN sits in a RAG retrieval pipeline**

In a RAG pipeline, embed the query, retrieve candidate chunks using ANN, optionally rerank them, and pass selected text to the language model. If a relevant chunk never makes the candidate set, reranking cannot recover it. Measure candidate recall separately from answer quality.

Retrieval supplies the evidence a RAG model can use. Measure ANN recall against exact vector search to see how well the index reproduces that ranking. Measure evidence retrieval against human-labeled relevant documents to check whether the ranking itself is useful. These metrics answer different questions.

For “Why is my Angular subscription still running?”, an ANN candidate list might omit the document that explains cleanup. Compare with exact search. If exact finds it, tune candidate coverage. If neither finds it, inspect the chunking, embeddings, and query before tuning the index.

Tune against an exact baseline, then check whether the retrieved passages actually support the user's questions.

</details>

<details><summary>Python lab and expected result</summary>

Run this small candidate-limited search in Python. It simulates skipping a cluster so you can see the effect before using an ANN library.

```python
documents = {"A": (1, 0), "B": (2, 0), "C": (3, 0), "D": (10, 0)}
query = (0, 0)

def top_k(ids, k):
    def squared_distance(doc_id):
        x, y = documents[doc_id]
        return (x - query[0]) ** 2 + (y - query[1]) ** 2
    return sorted(ids, key=squared_distance)[:k]

def recall_at_k(expected, actual):
    return len(set(expected) & set(actual)) / len(expected)

exact = top_k(documents, 3)
approximate = top_k(["A", "C", "D"], 3)

assert exact == ["A", "B", "C"]
assert approximate == ["A", "C", "D"]
assert recall_at_k(exact, approximate) == 2 / 3
assert recall_at_k(exact, top_k(["A", "B", "C", "D"], 3)) == 1.0
print(f"Recall@3: {recall_at_k(exact, approximate):.1%}")
```

Recall@3 prints 66.7%. Including the candidate B raises recall to 100%. The small simulation demonstrates recall, while the existing exercise asks you to benchmark a real index.

**Exact top five and ANN top five share four IDs. What is recall@5?**

4/5 = 0.8, or 80%. Their order does not affect this overlap metric.

**If exact search misses the relevant document too, what should you inspect?**

Check ingestion, chunking, embedding quality, the query, and the similarity metric. ANN tuning mainly helps recover candidates the exact ranking already favors.

</details>

<details><summary>Pencil-and-paper lab · which neighbors disappear?</summary>

A through F have distances 1 through 6 in that order. Group 1 contains A, C, E. Group 2 contains B, F. Group 3 contains D. The exact top three are A, B, C.

Scanning group 1 returns A, C, E, so recall@3 is 2/3 after three comparisons. Scanning groups 1 and 2 returns A, B, C, so recall@3 is 3/3 after five comparisons. Change k to 4 and repeat. Candidate count measures work. Measure time separately.

</details>

**Practice**

- Use an exact search baseline to measure recall@k for an approximate index.

<details><summary>Check your understanding</summary>

The index returns [B, A] while exact search returns [A, B]. What is recall@2? Would that guarantee the same answer if the application forwards only the first passage?

Recall@2 is 1 because both sets contain the same two IDs. The first passage differs, so an application that forwards only the first one can give the model different evidence. Measure quality at the cutoff your application actually uses.

Add exact search and candidate-limited search behind the same interface. Compare both on at least 20 fixed queries and report recall@k, candidate count, and median and p95 query time.

- Use the same dataset, query set, k, and distance metric for both methods.
- Create one query that loses a true neighbor when a cluster is skipped. Capture the expected and actual IDs in a regression test.
- Benchmark at two candidate budgets and explain which setting you would ship under a latency budget.

**Interview prompt.** Your ANN recall@10 improves but your answer accuracy stays flat. What would you measure next, and why?

</details>

**Connection.** You have measured what a search shortcut can lose. Next, HNSW gives you a specific shortcut: follow links between nearby vectors instead of checking the whole collection.

[Further reading · Faiss · Similarity search and indexes](https://faiss.ai/)

<a id="s3-l6"></a>

### 3.6 · Hierarchical Navigable Small World

ANN named the goal: retrieve nearby vectors with less searching. HNSW is one way to get there. Treat each vector as a place on a map and a stored link as a road. Search follows roads toward the query, using sparse upper layers for long moves and a denser lower layer for detail.

**Work through this question.** Suppose a support agent needs the manual page closest in meaning to a question. Picture each page as a house on a single road. The question is at address 48. You can read the address of your current house and its linked neighbors. How would you reach the right street without visiting every house?

**Take a long jump first.** On the sparse upper map, enter at 5. It links to 45, which links to 95. The distances to 48 are 43, 3, and 47. Move from 5 to 45. Moving onward to 95 would take you farther away. Descend at 45. Computing those little distances plays the role of comparing real embedding vectors.

**Use the denser map near the destination.** On the bottom map, 45 links to 42 and 52. Both are farther from 48 than 45 is. But suppose 52 links to 49. Stopping at the first local best returns 45, distance 3. Keeping 52 as another candidate lets you inspect 49, distance 1. This is why a search can benefit from exploring a temporarily worse option.

**Choose how much exploration to buy.** HNSW is the search index built from these layered neighbor links. At query time efSearch controls the size of the candidate list the search can retain. Raising it generally explores more of the graph. When building the graph, M controls its connectivity and efConstruction controls how widely insertion searches for good links. A search-time setting cannot add a missing link to an existing graph.

Turn the user’s question into a vector, use the upper layers to approach a useful neighborhood, then expand candidates in the denser lower graph. Look up the text attached to the best vector IDs and give it to the agent. To judge the shortcut, compare its returned IDs and timings with an exact scan on the same questions.

**Worked example · Follow a small illustrative search**

1. On a number line, query 8.2 has distance 7.2 from an entry at 1. An upper-layer link to 7 reduces the distance to 1.2.
2. On the bottom layer, suppose 7 links to 8 and 10. The distances are 0.2 and 1.8. Point 8 is the closest among the points examined.
3. If a point at 8.1 is reachable through a less promising route, narrow exploration can miss it. A wider candidate pool gives more routes a chance at the cost of extra comparisons.

**Where this comes up.** For interactive knowledge search, build an index once and compare several efSearch settings against exact results. Raising the search budget can be worthwhile for difficult queries, but its latency impact depends on the graph and hardware.

<details><summary>Theory, terminology, and a second explanation</summary>

**How does a graph help find a nearby vector?**

Imagine each stored vector as a point with links to selected neighbors. A graph search can move along links toward points that score better for the query. HNSW keeps several layers. The sparse upper layers allow long moves across the collection, while the dense bottom layer allows finer exploration.

Search starts from an entry point and moves down through the graph. At the bottom it keeps multiple promising candidates so it can explore competing routes. The search breadth efSearch affects query work, while M influences graph connectivity and efConstruction influences the breadth used when building the index.

**Layered proximity graphs and search traversal**

HNSW connects vectors in a graph. Sparse upper layers support long steps toward the query; the dense bottom layer refines the search among local neighbors. Think of entering a city via a few major roads and then exploring nearby streets.

**M, efConstruction, and efSearch**

M controls graph connectivity, efConstruction controls exploration while building, and efSearch controls exploration for each query. Try efSearch values such as 16, 32, and 64 on a fixed index and compare recall@k and p95 query latency. Changes to M generally require rebuilding the index.

Graph links define which routes exist. Search breadth determines how many of those routes get explored.

</details>

<details><summary>FAISS notebook · compare graph search with an exact answer</summary>

Install the optional packages with `python -m pip install numpy faiss-cpu`. Both indexes below return squared Euclidean distances. Lower is closer.

```python
import faiss
import numpy as np

rng = np.random.default_rng(7)
vectors = rng.random((10_000, 384), dtype=np.float32)
queries = rng.random((20, 384), dtype=np.float32)
exact = faiss.IndexFlatL2(384)
graph = faiss.IndexHNSWFlat(384, 32)
graph.hnsw.efConstruction = 200
for index in (exact, graph):
    index.add(vectors)
_, truth = exact.search(queries, 5)
for budget in (10, 50, 100):
    graph.hnsw.efSearch = budget
    _, found = graph.search(queries, 5)
    hits = sum(len(set(a) & set(b)) for a, b in zip(truth, found))
    print(budget, hits / truth.size)
```

The last column is mean recall@5 across the same 20 queries. Use representative embeddings and measure latency before choosing a budget for an application.

</details>

**Practice**

- Vary efSearch and record how recall and latency change.

<details><summary>Check your understanding</summary>

You double efSearch and get exactly the same page for one question. Was the parameter ignored?

That result alone cannot tell you. A wider search can examine extra candidates and still keep the same winner. Compare recall over many queries and measure latency separately.

Benchmark an HNSW index against exact search. Keep the index fixed while sweeping the search budget and record the quality and latency for each setting.

- Use identical queries and distance metrics in the exact and approximate systems.
- Report recall@k and p95 across at least three search budgets.
- Repeat one run to check variability and distinguish index build settings from query settings.

**Interview prompt.** A teammate asks you to improve recall without rebuilding the graph. Which parameter would you try first, and how would you check success?

</details>

**Connection.** HNSW narrows the search by following links. Next you’ll build a different shortlist by dividing the collection into groups.

[Further reading · Faiss · Similarity search and indexes](https://faiss.ai/)

<a id="s3-l7"></a>

### 3.7 · Inverted File Index

HNSW gave every vector neighbors to visit. An inverted file index organizes the same collection into groups. Each group has a representative point called a centroid. A query first chooses nearby centroids, then searches the vectors in their groups.

**Work through this question.** Imagine putting help articles into numbered drawers so you can open only the most promising drawers for each question. What happens to an article filed just across a drawer boundary? Use numbers on a line as tiny stand-ins for embeddings.

**File each page once.** Suppose previous training on representative pages put the two drawer centers at 0 and 10. These centers are centroids. Nearest-center assignment files page 1 in drawer A, and pages 5.1 and 9 in drawer B. The boundary is 5. In an inverted file index each drawer stores a list of vector IDs. The number of drawers is nlist.

**Predict the drawer, then inspect its contents.** Ask about 4.9. It is 4.9 away from center 0 and 5.1 away from center 10, so A wins. With one drawer open, the closest available page is 1, distance 3.9. Now inspect the excluded page 5.1. Its actual distance is only 0.2. An accurate comparison inside A still missed the global winner.

**Recover the miss and count the cost.** With nprobe = 2, open both lists. Distances to 1, 5.1, and 9 are 3.9, 0.2, and 4.1. Return 5.1. For this query the top-one match with exhaustive search improves from zero to one. You scored three full page vectors instead of one, in addition to comparing the two centers. FAISS IndexIVFFlat uses full stored vectors for the comparisons inside selected lists.

Training chooses representative centers, indexing assigns pages to lists, and serving assigns a question to some of those lists. The approximation happens when you choose which drawers to open. Measure how often excluded drawers contain a needed page before choosing nprobe for your agent.

**Worked example · Miss a point at a cluster boundary**

1. Suppose centroids are fixed at 0 and 10 on a number line. The stored points 3 and 5.1 go into different lists because each belongs to its nearer centroid.
2. For query 4.9, centroid distances are 4.9 and 5.1. With nprobe = 1, search only the list near 0 and return point 3 at distance 1.9.
3. With nprobe = 2, both lists are searched. Point 5.1 is only 0.2 away, so it becomes the nearest result. On real indexes nprobe cannot exceed nlist.

**Where this comes up.** An internal document index may have many uneven clusters. Probing five lists does not guarantee examining five equal-sized groups. Measure the number of candidates and query latency as well as recall.

<details><summary>Theory, terminology, and a second explanation</summary>

**Why does searching more clusters sometimes recover a missing neighbor?**

An inverted file index divides the space into groups. During training, k-means estimates representative points called centroids. Each stored vector is assigned to a list associated with a nearby centroid. The number of lists is nlist.

At query time, rank the centroids and inspect only the nearest nprobe lists. In an IVF flat index, selected entries retain full vectors and receive exact distance calculations within the selected lists. Approximation arises because another list can hold a closer vector near a boundary.

**K-means centroids and nlist**

An IVF index learns coarse centroids using k-means and assigns each stored vector to an inverted list. nlist is the number of lists. With 10,000 vectors and nlist = 100, the average list has 100 entries, though real lists may differ substantially in size.

**nprobe and the latency–recall trade-off**

nprobe determines how many of the nearest lists IVF scans per query. With nprobe = 5, the search scores candidates in five lists, which can recover good matches near a cluster boundary. Compare nprobe = 1 and 5 at fixed k and measure recall against exact search.

**FAISS IndexIVFFlat**

FAISS IndexIVFFlat stores original vectors in inverted lists. Create it with a coarse quantizer, train on representative vectors, add your data, then set nprobe before calling search. Distances within the scanned lists are exact for the selected metric; approximation comes from skipping other lists.

nlist sets the partition at build time. nprobe sets how much of that partition a query searches.

</details>

**Practice**

- Compare an IVF index at nprobe values of 1 and 5, keeping the queries fixed.

<details><summary>Check your understanding</summary>

In an IVF-Flat index with 100 nonempty lists, what happens if you probe all 100?

Every indexed vector is a candidate. With the same distance metric and tie handling, you can reproduce exhaustive results. You have given up the main saving from skipping lists.

Train an IVF index on representative vectors. Measure how changing nprobe affects retrieval coverage for a fixed set of queries.

- Include a query near a cluster boundary.
- Compare nprobe = 1, 5, and nlist where supported, using the same exact baseline.
- Record recall, p95 latency, and how uneven the inverted lists are.

**Interview prompt.** Why might nprobe = 5 behave differently on two indexes with the same vector count?

</details>

**Connection.** Grouping reduces the number of vectors inspected. Each stored vector still occupies memory. Next, compress the vector itself.

[Further reading · Faiss · Similarity search and indexes](https://faiss.ai/)

<a id="s3-l8"></a>

### 3.8 · Product Quantization

Even a shortlist can contain long vectors. Product quantization saves space by breaking each vector into smaller pieces and storing a short code for each piece. The code refers to a representative pattern that approximately reconstructs the original values.

**Work through this question.** Your agent’s search index no longer fits in memory. Two stored vectors are [1, 2, 9, 10] and [2, 3, 10, 11]. Their first halves resemble each other, and their second halves do too. Could a small shared dictionary avoid writing four full numbers for every page?

**Spend memory once on reusable patterns.** Split each vector into two pairs. Imagine training produced two choices for the first pair, A0 = [1, 2] and A1 = [8, 8]. The second pair has B0 = [0, 0] and B1 = [9, 10]. Each pair has its own dictionary, called a codebook. Choose the nearest entry in each codebook.

**Encode a page and see what disappeared.** For [2, 3, 10, 11], the nearest first entry is A0 and the nearest second entry is B1. Store the pair of IDs (0, 1). Reading the code back gives [1, 2, 9, 10]. Each subvector has only two choices, so each ID could take one bit if tightly packed. Real memory savings depend on packing, dataset size, and codebook overhead.

**Predict a ranking mistake before computing it.** Use [2, 3, 10, 11] as the query. Its true squared distance to the identical page is zero and to the first page is 1² + 1² + 1² + 1² = 4. Both pages have the same code, though. The approximate first-half distance is 2 and the second-half distance is 2 for both, producing a tie at 4. Summing precomputed per-half distances makes comparisons cheap.

Product quantization replaces pieces of a vector with reusable IDs. IVF can first reduce which pages are considered, then PQ can shrink and score their representations. One source of error is skipping a page entirely. Another is changing the ranking among pages you kept. Compare exact, IVF-Flat, and compressed results to locate the loss.

**Worked example · Encode four values with two choices per block**

1. Split x = [1, 2, 8, 9] into [1, 2] and [8, 9]. Suppose the first codebook holds [0, 0] and [2, 2], and the second holds [6, 6] and [9, 9].
2. The closest representatives are [2, 2] and [9, 9]. With zero-based codes the vector is stored as (1, 1). Its reconstructed approximation is [2, 2, 9, 9].
3. For query [1, 2, 9, 9], squared distance to the reconstruction is 1. Squared distance to the original is also 1 here, but for query x itself they are 2 and 0. Compression can change candidate order.

**Where this comes up.** When full embeddings exceed the memory budget, IVF-PQ can first shortlist clusters and then score compact codes. Keeping originals elsewhere allows exact reranking of a shortlist, with extra storage and reads.

<details><summary>Theory, terminology, and a second explanation</summary>

**How can a search index remember a vector in fewer bytes?**

Product quantization splits each vector into smaller coordinate blocks. For each block position, training learns a codebook of representative blocks. Encoding replaces the original block with the ID of its nearest representative. Many stored vectors can share the same codebooks.

During search, compute distances from each block of the query to its codebook entries. A stored vector supplies the IDs to look up. With squared Euclidean distance, summing the selected block distances estimates distance to the original vector. Different originals can share a code and become indistinguishable at this stage.

**Subvectors, codebooks, and distance approximation**

Product quantization splits an embedding into subvectors and learns a codebook for each part. Each subvector is stored as an index into its codebook. For 128 dimensions split into 16 parts with 256 centroids each, the PQ code uses 16 bytes before metadata instead of 512 bytes of float32 values.

**IVF-PQ and compression trade-offs**

IVF-PQ combines coarse candidate selection with compressed vector codes. Compression reduces memory and may increase distance error. Plot recall and query latency for IVF-Flat and IVF-PQ at several nprobe values with the same dataset and exact baseline.

Report code size, shared codebook overhead and retrieval recall together when deciding whether compression pays off.

</details>

**Practice**

- Compare flat and compressed indexes on size, recall, and latency.

<details><summary>Check your understanding</summary>

If two pages have identical PQ codes, can increasing the number of IVF lists probed break their PQ score tie?

Once both pages are under consideration, their codes yield the same approximate distance. Use finer codes or retain original vectors for exact reranking when that distinction matters.

</details>

**Connection.** You’ve finished the search-index sequence. Return to exact computation next: matrices let you score a whole batch together.

[Further reading · Faiss · Similarity search and indexes](https://faiss.ai/)

<a id="s3-l9"></a>

### 3.9 · Matrix Operations

You used a dot product to score one pair. Put many vectors in rows and you can repeat the same computation across an entire table. Matrix multiplication organizes those dot products. Its dimensions tell you whether the intended pairs can line up.

**Work through this question.** Your router scores each support ticket for two teams. For one ticket, multiply each feature by its importance and add the results. A matrix is a way to do that familiar dot product for many tickets and teams together. Let’s make every output cell mean something.

**Give the axes names.** Ticket A has [2 login mentions, 1 payment mention]. Ticket B has [0, 3]. Stack those rows to make X = [[2, 1], [0, 3]]. Give login mentions weights [3, 0] for the login and billing teams, and payment mentions weights [1, 2]. The weight table W = [[3, 0], [1, 2]] has features as rows and teams as columns.

**Fill the table one cell at a time.** For A and the login team, follow A’s row across X and the login column down W. The score is 2×3 + 1×1 = 7. A’s billing score is 2×0 + 1×2 = 2. B’s two scores are 3 and 6. The output X @ W is [[7, 2], [3, 6]]. The shared feature axis disappears because you summed over it.

**Read a model layer’s shape before running it.** To give billing a baseline of 1, add [0, 1]. Each ticket gets the same pair, yielding [[7, 3], [3, 7]]. This reuse across rows is broadcasting. If your weights were stored as one row per team, transpose them first. A square toy matrix can hide a mistaken transpose because both orientations have the same shape. Check a known cell by hand.

A document embedding batch and a neural layer use the same pattern. Each row represents an item, each column in the weight table describes an output, and each resulting cell is one dot product. Write the axis names beside the shapes before interpreting a score.

**Worked example · Calculate two scores per item**

1. Use input rows [1, 2] and [3, 1]. Let the two output weight columns be [2, 1] and [0, 3].
2. For the first row, the scores are 1×2 + 2×1 = 4 and 1×0 + 2×3 = 6. For the second they are 7 and 3.
3. The result is [[4, 6], [7, 3]]. Adding bias [1, −1] to each row gives [[5, 5], [8, 2]]. In NumPy, X @ W performs the matrix product.

**Where this comes up.** A ticket classifier might score one ticket against several routes. Write the semantic axis names beside the shapes to catch an accidental transpose, especially when two dimensions happen to have the same size.

<details><summary>Theory, terminology, and a second explanation</summary>

**How does one operation score every example in a batch?**

A matrix is a rectangular collection with two axes. In machine learning it often stores one sample per row and one feature per column. A weight matrix can map input features into a different set of outputs. To multiply, each sample row pairs with every output column.

Each entry of the result is a dot product along the shared feature axis. If the input shape is (batch, features) and the weights are (features, outputs), the output shape is (batch, outputs). A transpose swaps axes, while broadcasting can apply one bias to every row.

**Matrix multiplication and transpose**

For A shaped (m, n) and B shaped (n, p), A @ B has shape (m, p). Each result is a dot product of a row of A and a column of B. A batch shaped (8, 4) times weights shaped (4, 3) produces (8, 3); transposing the weights changes their shape to (3, 4).

**Broadcasting and shape checks**

Broadcasting aligns dimensions from the right, allowing sizes to match or one of them to be 1. An array shaped (8, 3) plus a bias shaped (3,) adds the same bias to every row. A column bias of shape (8, 1) instead adds a different value to each row.

Follow one output cell from its row and column, then use the same reasoning for the full batch.

</details>

**Practice**

- Multiply a batch of row vectors by a weight matrix and verify the output shape.

<details><summary>Check your understanding</summary>

Three tickets each have four features and the router serves five teams. What shapes go in and come out?

The ticket table is (3, 4) and the weights are (4, 5). Each ticket gets five scores, so the result is (3, 5). A length-five bias can adjust every row.

</details>

**Connection.** A batch gives you many scores. Statistics helps you decide whether a pattern across those scores is meaningful.

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

<a id="s3-l10"></a>

### 3.10 · Statistics and Probability for ML

A run on ten questions gives you ten observations. The mean summarizes their center; their spread tells you how different the observations are. If you collect ten different questions, the summary can change. This lesson connects a measured result with the uncertainty around it.

**Work through this question.** An agent answered four trial questions in 1, 1, 2, and 8 seconds. A teammate says the agent takes three seconds. Another says it usually takes about one or two. Can both be reading the same observations correctly?

**Choose the question before choosing the statistic.** The mean is (1 + 1 + 2 + 8)/4 = 3 seconds. It answers how total waiting time would be distributed evenly. The median is halfway between the middle times, (1 + 2)/2 = 1.5 seconds. A very slow run pulls the mean upward. Looking at the individual times reveals a delay the median mostly hides.

**Ask how much a fresh sample could differ.** Pretend those four observed runs are the available population. Draw four runs with replacement. One possible resample is [1, 1, 1, 2], mean 1.25. Another is [1, 2, 8, 8], mean 4.75. Repeating this procedure is a bootstrap. The spread tells you how sensitive the estimated mean is to which observed examples get sampled.

**Make a fair before-and-after comparison.** Suppose a new version takes [1, 1, 2, 4] on the same questions. Compare within each question first. New minus old gives [0, 0, 0, −4], average −1 second. All the observed gain came from one question. Repeat on more representative queries and resample whole question pairs together to preserve that pairing.

A benchmark has two layers. First choose a measure that describes the user experience, such as average time or slow-tail latency. Then ask how much the estimate might move with new examples. Four related questions from one document provide little evidence about an entire production workload.

**Worked example · Inspect a latency sample**

1. Suppose five response times are 100, 100, 100, 100 and 600 ms. Their mean is 200 ms and their median is 100 ms.
2. A bootstrap resample of five requests could include the slow request twice and three 100 ms requests. Its mean is 300 ms. A sample containing five 100 ms requests gives 100 ms.
3. Repeated samples show sensitivity to the observed slow case. Five requests are too few to establish a stable production tail, and resampling cannot add traffic patterns you never measured.

**Where this comes up.** Compare two retrievers on the same questions and examine per-question gains and losses. If a few questions drive the average, inspect those cases and gather more representative examples before declaring a winner.

<details><summary>Theory, terminology, and a second explanation</summary>

**Is a model improvement bigger than the noise in our measurement?**

A statistic summarizes a sample. The mean balances all observed values, while the median is the middle after sorting. A few unusually large values can pull the mean upward. Which summary helps depends on whether you care about total cost, a typical request or a slow user experience.

A metric measured on a sample changes when the sample changes. A bootstrap estimates this variation by repeatedly sampling observations with replacement and recomputing the statistic. For paired comparisons, resample query IDs and keep both systems' outcomes for each chosen query.

**Descriptive statistics and distributions**

Describe a distribution with location, spread, and shape. A latency sample of [20, 21, 22, 400] ms has a median of 21.5 ms and a mean of 115.75 ms. Report percentiles when slow outliers matter to users.

**Sampling and uncertainty in metrics**

A metric calculated from a sample changes with the data you pick. Bootstrap by sampling evaluation cases with replacement, recomputing the metric, and examining the spread. When comparing two systems on the same queries, resample query pairs to preserve that comparison.

Report the sample unit, sample size and variation alongside a single headline score.

</details>

**Practice**

- Measure how a metric changes across different resamples of a small dataset.

<details><summary>Check your understanding</summary>

All four trials used one short FAQ. Will taking 10,000 bootstrap samples tell you how the agent handles long manuals?

Every resample reuses the short-FAQ observations. It can explore variation within those observations. You need representative long-manual queries to learn about that workload.

</details>

**Connection.** Measuring model errors is the first half of learning. Next, use those errors to decide how a parameter should change.

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

<a id="s3-l11"></a>

### 3.11 · Calculus and Optimization

Earlier you measured sensitivity with derivatives. Now give that measurement a job: adjust a parameter to reduce prediction error. A loss is a number describing the error. Its gradient tells you the local direction of steepest increase, which guides a small move toward lower loss.

**Work through this question.** Estimate a model call’s runtime from its input length. For a toy example, a request of length 2 takes 6 units of time. Your rule says prediction = weight × length. Start the weight at 1. How can a program discover which way to turn that one knob?

**Make an error into a number to minimize.** The initial prediction is 1×2 = 2, four units too low. Use squared error as the loss, L = (prediction − target)². Here L = (2 − 6)² = 16. Squaring gives a positive cost for either direction of error and charges a large error more heavily.

**Follow a tiny change through both links.** Near prediction 2, the slope of squared error with respect to prediction is 2×(2 − 6) = −8. Increasing the weight by a tiny amount increases the prediction twice as much because the length is 2. Multiply those two sensitivities to get −16. This is the chain rule. A negative slope means a small increase in weight reduces loss.

**Test both the direction and the step size.** Subtract learning rate × slope. With a rate of 0.1 the next weight is 1 − 0.1×(−16) = 2.6. Predict 5.2, giving loss 0.64. With rate 0.5 the new weight would be 9, prediction 18, and loss 144. A slope describes the neighborhood around the current weight. A large jump can cross the best value and land far beyond it.

Predict, measure error, trace how changing a parameter affects that error, and take a small downhill step. A neural network repeats this same sequence for many parameters and many examples. A model that fits this one request still needs evaluation on unseen lengths.

**Worked example · Update one regression weight**

1. Use prediction ŷ = wx for one example x = 2, y = 4. At w = 0, the prediction is 0 and squared loss (ŷ − y)² is 16.
2. The gradient is 2(ŷ − y)x = −16. With learning rate 0.1, the new w is 0 − 0.1×(−16) = 1.6. Its prediction is 3.2 and loss falls to 0.64.
3. From the same starting point a rate of 0.5 produces w = 8. The prediction becomes 16 and loss becomes 144. The correct sign alone could not guarantee a good step.

**Where this comes up.** When training a small baseline model, log the loss and gradient norm over time. Compare candidate rates using identical starting weights and batches so the change in step size is interpretable.

<details><summary>Theory, terminology, and a second explanation</summary>

**Why can a model move downhill and still overshoot?**

Training starts with a loss, a number that measures how far predictions are from the desired outputs. A gradient gives the local rate of change of that loss with respect to the model's parameters. Gradient descent subtracts a fraction of the gradient to move toward lower loss.

The learning rate sets that fraction. The gradient describes a local slope, so a long step can cross the minimum and land at a worse point. Tracking the loss after each update lets you see slow progress, oscillation or divergence.

**Loss, gradients, and chain rule**

A loss turns prediction error into a scalar objective. If the prediction is w×x and the loss is (w×x − y)², the chain rule gives the gradient with respect to w as 2(w×x − y)x. At w = 1, x = 2, and y = 4, the gradient is −8.

**Gradient descent and learning rate**

Gradient descent updates w to w − learning_rate × gradient. With w = 1, gradient −8, and rate 0.1, the next w is 1.8. A very large rate can jump across the minimum repeatedly; a very small rate can make progress too slow.

A gradient gives direction locally. Recompute it after each parameter update.

</details>

**Practice**

- Implement gradient descent for a scalar regression model.

<details><summary>Check your understanding</summary>

At weight 3, what will another update using this same example do?

The prediction is 3×2 = 6 and the prediction error is zero. Its contribution to the gradient is zero, so this example alone leaves the weight at 3.

</details>

**Connection.** You can trace an update on paper. Next, prepare the arrays and tables that let you repeat such calculations on a dataset.

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

<a id="s3-l12"></a>

### 3.12 · NumPy and Pandas

The math assumed clean rows with known meanings. Real data may have blank cells, repeated IDs or different units. Pandas helps you inspect and organize labeled tables; NumPy performs calculations on numerical arrays. The boundary between the two is where you verify the data still means what you think.

**Work through this question.** Your retrieval dashboard claims a model averages 100 ms. The raw records include missing times and repeated document names, so which rows actually contributed to that number? Trace the rows before trusting the chart.

**Preserve the meaning of each row.** Three completed search requests have document IDs [A, A, B] and times [100, missing, 300] ms. The unit of observation is one request. Excluding the unmeasured duration gives a measured mean of (100 + 300)/2 = 200 ms with coverage 2 of 3. Substituting zero would give about 133 ms by inventing a fast measurement.

**Use labels when joining and grouping.** Make a Pandas table of the three requests. Join a document table that maps A to Guide and B to FAQ on document ID. A many-to-one merge should keep all three request rows. Group by category and average observed durations. Guide gets 100 ms from one measured request, FAQ gets 300 ms from one. A duplicated A in the lookup table would multiply request rows, so check key uniqueness.

**Switch to an array when the columns have a fixed meaning.** Suppose A and B also have coordinates [[1, 0], [0, 2]]. For query [1, 1], subtract the query from every row to get [[0, −1], [−1, 1]]. Squaring and summing across columns gives squared distances [1, 2]. In NumPy this is ((vectors − query)**2).sum(axis=1). Keep the original ID order so the nearest row still points to A.

Pandas keeps labeled events and metadata aligned while you clean and summarize them. NumPy handles the repeated numeric work on aligned coordinates. Carry IDs and missing-value counts across that handoff so an agent’s retrieval score can be traced back to an actual document and a measured request.

**Worked example · Summarize a small search log**

1. Suppose the latency column contains [100, missing, 300] in milliseconds for three search requests. Check the missing count before choosing how to summarize.
2. The mean of the two observed latencies is (100 + 300)/2 = 200 ms. Filling missing with zero would give about 133 ms and introduce a measurement you never made.
3. Convert the two observed values into an array named times. The element-wise condition times > 250 gives [False, True]. Its mean is 0.5, the slow fraction among observed requests.

**Where this comes up.** A monitoring job joins request logs to model versions. Check that each version key appears once in the lookup table so a join cannot accidentally count a request twice. Keep a count of missing latencies alongside the mean.

<details><summary>Theory, terminology, and a second explanation</summary>

**When should a data pipeline use a labeled table and when should it use an array?**

Pandas stores named columns and indexed rows. It is useful when you need to select records by a condition, join related tables or summarize groups. NumPy arrays operate on positions and shapes, making repeated numerical calculations across many records concise.

The boundary between them is important. Select numeric columns in an explicit order before converting to an array. A missing value can propagate through a calculation and mismatched join keys can silently discard or duplicate records. State the intended units and row identity before aggregating.

**Vectorized NumPy operations and indexing**

Vectorized NumPy operations apply array computations in bulk. If embeddings has shape (100, 384) and query has shape (384,), embeddings @ query produces 100 dot products. Index with embeddings[mask] to select rows using a Boolean array.

**Pandas filtering, joins, and groupby**

Filter rows by a condition, join tables on declared keys, and use groupby to aggregate rows. For example, filter tool events to successful calls, merge tool metadata on tool_id, and group by tool category to calculate median latency. Check key uniqueness to avoid multiplying rows unexpectedly.

**Missing values and data validation**

Detect missing data with isna() and validate types, ranges, and unique keys before computing metrics. A missing latency means the duration is unknown, while a zero can be a valid measurement. Track each case explicitly and fit imputation on training data only.

Preserve row identity and units in the table, then choose feature columns deliberately before vectorizing.

</details>

**Practice**

- Clean a small table, aggregate it, and vectorize a distance calculation.

<details><summary>Check your understanding</summary>

If you use sum(axis=0) on the squared differences, what do the two resulting numbers mean?

They collect error per coordinate across documents. For this example the sums are [1, 2] by coincidence, but they represent features. They cannot be used as per-document distances. Giving the axes names catches this silent bug.

</details>

**Connection.** Once the rows are usable, pair examples with known outcomes and train your first supervised model.

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

<a id="s3-l13"></a>

### 3.13 · Supervised Learning

Suppose past tickets include both their text and the team that resolved them. The known team is a label. Supervised learning uses examples with labels to learn a mapping for future inputs. A held-out set lets you check whether that mapping works on examples the model hasn’t trained on.

**Work through this question.** You want an agent to route urgent support tickets to a human. Out of ten test tickets, only two are genuinely urgent. A rule that sends everything to the normal queue claims 80% accuracy. Would you deploy it?

**Write down what success costs.** The rule gets eight normal tickets right and misses both urgent ones. Accuracy is 8/10, but urgent-ticket recall is 0/2. Classification predicts a category such as urgent. A model predicting the number of minutes until resolution would instead perform regression and need a numeric error measure.

**Train on examples the router could actually see.** Collect older tickets with their eventual human-assigned urgency as the target label. Use fields available at arrival as inputs, and reserve newer examples for validation and a final untouched test. Including the later escalation decision as an input would reveal the answer during training. This shortcut is called leakage.

**Count useful alerts and missed emergencies separately.** Suppose the trained router flags three of the ten test tickets, including both truly urgent ones. Precision is 2 correct alerts out of 3 issued. Recall is 2 found out of 2 urgent. There is one false alert and no missed urgent ticket in this small sample. Choose the score threshold on validation data according to the cost of both kinds of mistakes.

Historical labels teach a relationship between inputs and outcomes. A split that resembles future use checks whether the relationship transfers. A baseline gives the comparison meaning, and precision and recall expose costs that a single accuracy number conceals.

**Worked example · Read a confusion table**

1. In 100 held-out tickets, 10 really need escalation. A model flags 8 tickets, 6 of which genuinely need escalation. It misses the remaining 4 real escalations.
2. Precision is 6/8 = 75%, the fraction of flags that are correct. Recall is 6/10 = 60%, the fraction of real escalations detected.
3. Always predicting ordinary gives 90% accuracy and zero recall on escalations. Inspect the four missed tickets and two false alarms to judge the operational trade-off.

**Where this comes up.** To train on historical support tickets, exclude the final resolution note from prediction inputs if it appears only after triage. Split by time or customer when production use involves future tickets or unseen customers.

<details><summary>Theory, terminology, and a second explanation</summary>

**How can we tell whether a classifier learned a useful rule?**

Supervised learning uses examples with known target values. A regression model predicts a quantity such as latency. A classifier predicts a category such as whether a ticket needs escalation. A baseline is a simple reference, such as always choosing the most common class.

Training data fits the model. Validation data supports choices such as a decision threshold. An untouched test set estimates performance after those choices. Data leakage occurs when the training or evaluation process uses information that would be unavailable when making a real prediction.

**Regression and classification baselines**

Regression predicts numerical values and classification predicts labels or label probabilities. Compare a delivery-time regressor with a median-duration baseline, or a spam classifier with a majority-class baseline. Choose a metric tied to your task.

**Train, validation, and test splits**

Use training data to fit parameters, validation data to choose settings, and a held-out test set for final assessment. Split before fitting preprocessing. For a time-dependent task, train on earlier records and test on later records to mimic deployment.

**Precision, recall, and data leakage**

Precision is TP/(TP+FP), while recall is TP/(TP+FN). With 8 true positives, 2 false positives, and 4 missed positives, precision is 0.8 and recall is about 0.67. Duplicated records across train and test can make both metrics appear better than they are.

Match the evaluation split to deployment and measure the mistakes that matter to the people using the predictions.

</details>

**Practice**

- Compare a classifier with a baseline on a held-out set and inspect errors.

<details><summary>Check your understanding</summary>

A stricter threshold flags only one ticket, correctly, and misses the second urgent one. What improves and what worsens?

Precision rises to 1/1 because the one alert is correct. Recall falls to 1/2 because half the urgent tickets never reached a human. The preferable operating point depends on the relative consequences.

</details>

**Connection.** Labels make this evaluation possible. What can you learn from a collection where nobody has supplied the answers?

[Further reading · scikit-learn · User guide](https://scikit-learn.org/stable/user_guide.html)

<a id="s3-l14"></a>

### 3.14 · Unsupervised Learning

The previous model had an answer key. Now imagine a folder of unlabeled tickets. You can still look for groups of similar tickets or directions in which their measurements vary together. These tasks are called unsupervised learning. The resulting groups need interpretation.

**Work through this question.** A support team has measurements for documents but no labels saying which family each document belongs to. Each document has two scores. Four points are A = [1, 1], B = [1, 3], C = [7, 7], and D = [7, 9]. Can the data suggest useful groups?

**Let examples vote with their distance.** Try two representative centers initially at A and D. B is 2 units from A and much farther from D. C is 2 units from D and much farther from A. Assign each point to its nearer center. This gives {A, B} and {C, D}. You supplied the number of groups yourself.

**Replace each representative with its group average.** The first group’s new center is [1, 2], and the second group’s center is [7, 8]. Each point now sits 1 unit from its center, so total squared distance is 4. Reassign and average again. The assignments stay the same here. This repeated process is K-means.

**Decide what a plot or group can really tell you.** To compress a high-dimensional picture, first center the data by subtracting the overall mean, here [4, 5]. A becomes [−3, −4] and D becomes [3, 4]. PCA finds directions in which the centered points spread out most and projects onto them. It can make a picture easier to inspect. It cannot tell you what a group means to customers. Read real documents and check the effect of scaling features.

Clustering offers candidate groups when labels are unavailable. PCA offers a compact view of variation. For a retrieval agent, the groups might become coarse search lists. Decide whether they are useful by measuring retrieved evidence, because a tidy-looking plot is only a picture of the chosen features.

**Worked example · Run a clustering iteration by hand**

1. Use response lengths [1, 2, 8, 9] and start two centers at 1 and 8. Nearest-center assignment groups [1, 2] together and [8, 9] together.
2. Update the centers to (1 + 2)/2 = 1.5 and (8 + 9)/2 = 8.5. Reassigning these four points yields the same two groups.
3. Inspect sample messages. If one group contains short acknowledgements and the other full explanations, the clusters may describe response style. They do not establish quality by themselves.

**Where this comes up.** A team clusters support conversations to discover recurring themes. Inspect representative examples and compare several initializations and feature choices before naming the groups.

<details><summary>Theory, terminology, and a second explanation</summary>

**What can we learn from examples that have no labels?**

Unsupervised learning searches for structure using the inputs alone. K-means assigns points to their nearest center, then replaces each center with the mean of its assigned points. Repeating these steps seeks groups with small squared distances to their centers. Feature scaling changes what counts as near.

Principal component analysis, or PCA, finds directions along which centered data varies the most. Projecting records onto a few such directions makes them easier to visualize. A two-dimensional projection can hide separation present in later components, and a discovered group still needs interpretation.

**K-means and cluster quality**

K-means alternates between assigning points to the nearest centroid and moving centroids to cluster means. It seeks low within-cluster squared distance. Scale features where appropriate and inspect cluster sizes and representative points before giving the groups semantic labels.

**Dimensionality reduction and PCA**

PCA finds orthogonal directions of maximum variance in centered data. Projecting onto two components makes a high-dimensional dataset plottable. Check the explained variance ratio before assuming the plot shows most of the structure.

An algorithm discovers patterns under your distance metric. Give a cluster a meaning only after inspecting its members.

</details>

**Practice**

- Cluster a small dataset and visualize it with a two-component PCA projection.

<details><summary>Check your understanding</summary>

If you allow four centers for four distinct documents, the distance to the nearest center can become zero. Did you discover a better taxonomy?

A separate center can memorize each point. The training distance rewards extra centers, but those groups may explain nothing or fail on new documents. Check stability, sample contents, and the downstream task.

</details>

**Connection.** Both labeled and unlabeled problems depend on how inputs are represented. Next, see how a network learns transformations of those inputs.

[Further reading · scikit-learn · User guide](https://scikit-learn.org/stable/user_guide.html)

<a id="s3-l15"></a>

### 3.15 · Neural Network Foundations

A weighted sum combines features into one number. A neural network repeats that operation in layers and applies nonlinear functions between layers, letting later calculations depend on patterns learned earlier. Training adjusts the weights using the error at the output.

**Work through this question.** Suppose the urgency of a support ticket rises only after its signal clears a threshold. One straight line cannot stay flat over a whole range and then start rising. How could a handful of arithmetic operations build that bend?

**Build a switch that can also carry a magnitude.** Take a toy signal x = 3. Compute z = w×x − 2 with w = 1, giving z = 1. Keep a positive result and replace a negative one with zero. This function, ReLU, gives hidden value h = 1. With x = 1, z would be −1 and h would be 0. The threshold creates the bend.

**Read the answer and measure the miss.** Let the output be y = 2h. For x = 3, predict 2. Suppose the target urgency score is 4. The squared-error loss is (2 − 4)² = 4. The hidden unit detected the signal, yet the final prediction is still too low.

**Trace responsibility through the same path in reverse.** At y = 2 the loss slope is 2×(2 − 4) = −4. Output y changes twice as fast as h. The positive ReLU passes small changes through, and z changes three times as fast as w. Multiply −4×2×1×3 to get −24. Backpropagation performs this chain-rule accounting. If z were strictly negative, the ReLU slope would be zero on that example.

A layer combines inputs; an activation bends the relationship; an output turns hidden signals into a score. Training sends sensitivity backward along those operations. Attention extends the idea with interactions between tokens, using dot products to decide which token information to combine. Those calculations can also participate in backpropagation.

**Worked example · Trace one active neuron**

1. Let x = 2, weight w = 1 and fixed bias b = −1. The value before activation is wx + b = 1. ReLU(1) = 1, so the prediction is 1.
2. For target 3, squared loss is (1 − 3)² = 4. The slope with respect to the prediction is 2(1 − 3) = −4.
3. Here ReLU has slope 1, and wx + b has slope x = 2 with respect to w. Multiply the local slopes to get −4 × 1 × 2 = −8. A small increase in w should lower loss.

**Where this comes up.** A routing model can turn ticket features into scores for several queues. If a unit produces zero for every training example, checking its inputs before ReLU helps explain why its incoming weights may receive zero gradient.

<details><summary>Theory, terminology, and a second explanation</summary>

**How does a neural network connect a wrong prediction to the weight that produced it?**

A layer multiplies inputs by learned weights and adds a bias. An activation applies a function to the resulting values. For instance, ReLU returns positive inputs unchanged and maps negative ones to zero. Nonlinear activations let stacked layers represent relationships that one linear transformation cannot express.

A forward pass computes the prediction and its loss. Backpropagation works backward through the same operations, applying the chain rule to calculate how each weight affects loss. The optimizer then uses these gradients to choose a parameter update.

**Layers, activations, and loss**

A dense layer computes a weighted combination plus a bias; an activation allows nonlinear behavior. For x = [2, 1], w = [0.5, −2], and bias 0, the pre-activation is −1 and ReLU returns 0. The loss measures how the final prediction compares with the target.

**Backpropagation intuition**

Backpropagation reuses downstream gradients and applies the chain rule from the loss toward earlier parameters. For y = 2w and L = (y − 4)², at w = 1 the output gradient is −4 and dy/dw = 2, yielding dL/dw = −8.

**How attention uses dot products**

Attention compares each query with keys using dot products. It scales the scores by √dₖ, turns them into weights with softmax, and averages value vectors using those weights. The output can emphasize information from tokens with higher query–key scores.

Keep the prediction, loss, gradient and optimizer update distinct when tracing training.

</details>

**Practice**

- Trace the forward pass and one gradient in a small network by hand.

<details><summary>Check your understanding</summary>

For the original x = 3, increase w from 1 to 1.01 and keep all else fixed. Does the loss move as predicted?

z becomes 1.03, y becomes 2.06, and the loss is 1.94² = 3.7636. The true drop of 0.2364 is close to the local gradient prediction of 24×0.01 = 0.24.

</details>

**Connection.** You can trace a small network by hand. Next use PyTorch to store its numbers and calculate its gradients.

[Further reading · Dive into Deep Learning · Mathematical preliminaries](https://d2l.ai/chapter_preliminaries/index.html)

[Back to the reading map](#reading-map)

<a id="stage-4"></a>

## 4. Deep Learning & PyTorch

Train, debug, and evaluate neural networks with reproducible experiments.

- [4.1 Tensors and autograd](#s4-l1)
- [4.2 Training loops](#s4-l2)
- [4.3 Attention and Transformers](#s4-l3)

<a id="s4-l1"></a>

### 4.1 · Tensors and autograd

The network from the previous lesson needs arrays for its inputs and weights. PyTorch calls these arrays tensors. As you calculate with them, automatic differentiation can track the operations needed to find how a loss depends on each weight.

**Work through this question.** You have already differentiated one weight by hand. Now imagine doing the same for every weight in a network. A tensor library can record the arithmetic and follow it backward for you, provided the numbers have the shape and meaning you intended.

**Make a batch small enough to inspect.** Take input lengths x = [1, 2], target times t = [2, 4], and a trainable scalar weight w = 1. In PyTorch, create w with torch.tensor(1.0, requires_grad=True). Multiplying x by the scalar reuses the same weight for both examples, producing predictions [1, 2]. Put the tensors on the same device to perform the arithmetic.

**Predict the gradient before asking for it.** The mean squared loss is ((1 − 2)² + (2 − 4)²)/2 = 2.5. At this weight the two examples contribute derivatives −2 and −8 before averaging, so the mean gradient is −5. Calling loss.backward() fills w.grad with −5. The operations used to make loss form the computation graph that automatic differentiation follows backward.

**Catch two silent surprises.** If you compute a fresh forward pass and call backward again without clearing w.grad, the gradient becomes −10 because gradients accumulate. Also check shapes. Subtracting targets shaped (2,) from predictions shaped (2, 1) produces a (2, 2) table that mixes every prediction with both targets. Align the axes before interpreting its loss.

A tensor supplies numbers and axes. Broadcasting lets one weight serve two inputs. The forward computation turns predictions into one scalar loss, and autograd traces it back to the shared weight. Confirm a new training pipeline with a tiny batch whose output and gradient you can already predict.

**Worked example · Trace one weight from prediction to gradient**

1. Let the input x be 2, the target be 5, and the trainable weight w start at 2. The prediction w × x is 4. Squaring the error gives a loss of (4 − 5)² = 1.
2. The derivative with respect to the prediction is 2 × (4 − 5) = −2. Changing w changes the prediction twice as fast because x = 2. Multiplying those sensitivities gives a weight gradient of −4.
3. With a learning rate of 0.1, the new weight is 2 − 0.1 × (−4) = 2.4. Predict again to get 4.8 and a smaller loss of 0.04.

**Where this comes up.** A batch predictor unexpectedly produces a whole table of errors. Predictions shaped (32, 1) minus labels shaped (32,) broadcast to (32, 32). Align both shapes first so each prediction is compared with its own label.

<details><summary>Theory, terminology, and a second explanation</summary>

**How does a model know which way to move a weight?**

A tensor holds numbers in named-by-position dimensions called axes. Think of a spreadsheet with one row per example and one column per feature. A batch of two tickets with three features each has shape (2, 3). A bias with shape (3,) can be added to every row because the three columns line up. This reuse across rows is called broadcasting. Shape and device both matter when you combine tensors.

During a forward pass, PyTorch records differentiable operations involving tensors that require gradients. Starting from a scalar loss, backward() follows those operations in reverse and uses the chain rule to calculate how sensitive the loss is to each trainable number. Repeated backward passes accumulate gradients on leaf parameters, so a typical training loop clears old gradients before calculating a new update.

**Tensor broadcasting and device placement**

PyTorch tensors carry shape, dtype, and device. Broadcasting can add a bias shaped (3,) to outputs shaped (8, 3). Move both model and input batch to the same device before running the forward pass, and check dtype when mixing integer labels with floating-point inputs.

**Automatic differentiation and gradient accumulation**

Autograd records differentiable tensor operations and computes gradients when you call backward(). For x = 3 and loss = x², x.grad becomes 6. Gradients accumulate across backward calls, so call optimizer.zero_grad() between ordinary training steps.

Check the shape of each intermediate result. A valid tensor operation can still express the wrong comparison.

</details>

**Practice**

- Reproduce a finite-difference gradient with PyTorch autograd.

<details><summary>Check your understanding</summary>

Can you check the −5 gradient without using autograd?

For this example L(w) = 2.5(w − 2)². At w = 1.01 the loss is 2.45025, and at 0.99 it is 2.55025. Their difference divided by 0.02 gives −5. A small symmetric change estimates the local slope.

</details>

**Connection.** One computed gradient explains one update. The training loop repeats that update across batches and checks whether it helps.

[Further reading · PyTorch · Learn the basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html)

<a id="s4-l2"></a>

### 4.2 · Training loops

You know how to calculate a prediction and its gradient. Training arranges those operations in order: take a batch, predict, measure loss, compute gradients, update parameters, and repeat. Validation measures performance on separate data while you choose training settings.

**Work through this question.** A training loop is easier to trust when you can narrate one entire lap and verify it with a calculator. Use the runtime estimator again. The batch contains input lengths [1, 2] and target times [2, 4]. Start with one shared weight w = 1.

**Take a measurement before changing anything.** A dataset supplies examples. A loader groups them into batches. On this batch, predict [1, 2] and compare against the targets. The mean squared loss is (1 + 4)/2 = 2.5. Distinguish a batch, which usually triggers one update, from an epoch, which passes through the training dataset once.

**Run one update and read its evidence.** Clear old gradients, compute the loss and call backward(). The average slope is −5. Plain gradient descent with rate 0.1 gives w = 1 − 0.1×(−5) = 1.5. The next predictions on the same batch are [1.5, 3]. Its new loss is (0.25 + 1)/2 = 0.625. In PyTorch, optimizer.step() applies the configured update to trainable parameters.

**Ask an unseen example a separate question.** Hold out length 3 with target 6. With weight 1.5 it predicts 4.5, giving validation loss 2.25, down from 9 at the initial weight. Evaluate without updating. For a richer model, falling training loss alongside repeatedly rising validation loss can signal overfitting. Compare checkpoints, consider regularization such as weight decay, and reserve a final test set.

The training batch supplies a direction for changing weights. Validation shows whether those changes also help held-out examples. Track both curves when training an agent’s router or reranker. A reproducible run records the split, optimizer, and selected checkpoint alongside the performance figure.

**Worked example · Choose a checkpoint for a ticket classifier**

1. Set aside 20 of 100 independent labeled tickets for validation. With 80 training tickets and a batch size of 8, each epoch contains 10 updates.
2. For each training batch, clear old gradients, compute predictions and loss, call backward(), and step the optimizer. At epoch end, measure validation loss with fixed weights.
3. Suppose validation losses across three epochs are 0.61, 0.42, and 0.53 while training losses fall throughout. Among those checkpoints, epoch two has the lowest validation loss. Keep a separate test set for the final estimate.

**Where this comes up.** A help desk tags several messages from a single incident. Group the whole incident into one split so a near-identical follow-up cannot make validation look deceptively easy.

<details><summary>Theory, terminology, and a second explanation</summary>

**What happens during one pass through a training dataset?**

A dataset supplies input and target pairs. A loader groups them into batches so the model can process several examples together. An epoch means one pass over the training set. Each batch produces predictions and a loss, a number that measures disagreement with the targets. Gradients turn that disagreement into a direction an optimizer can use to adjust the weights.

Validation uses separate examples to estimate how well those adjustments transfer. Evaluate with training-only behavior such as dropout disabled, and keep validation data out of weight updates. When the training loss keeps falling while validation loss rises over several checks, the model may be fitting peculiarities of the training set.

**Datasets, loaders, and batches**

A Dataset provides examples by index; a DataLoader groups them into batches and can shuffle the training order. For 100 samples and batch size 32, you get batches of 32, 32, 32, and 4 unless drop_last is enabled. Validate batch shapes before passing them to the model.

**Optimizers, regularization, and validation**

An optimizer updates parameters from gradients. Regularization, such as weight decay, can improve generalization. Run validation with model.eval() and torch.no_grad(). If training loss keeps falling while validation loss rises, investigate overfitting.

Training decides how to update weights. Validation informs which training choices to keep.

</details>

**Practice**

- Train a small classifier and plot the train and validation curves.

<details><summary>Check your understanding</summary>

Suppose you run optimizer.step() while iterating through the validation loader. What claim can you still make about its score?

It measures performance on examples that influenced the parameters. It no longer gives a clean held-out estimate. Restore the pre-validation checkpoint and evaluate with updates disabled.

</details>

**Connection.** With training in place, you can ask what calculation a language model learns to perform between words. Attention is one such calculation.

[Further reading · PyTorch · Learn the basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html)

<a id="s4-l3"></a>

### 4.3 · Attention and Transformers

The meaning of a word can depend on the words around it. Attention computes how strongly one position should draw information from other positions. Your dot-product knowledge returns here: a query scores keys, and those scores determine how values are mixed.

**Work through this question.** In a ticket message, the word “it” borrows meaning from an earlier word. How could a model decide how much information to borrow from each position? Trace one tiny example. The numbers here are chosen so you can follow them; a real model learns the transformations that produce them.

**Give matching and message content separate jobs.** At the position for “it”, take a two-number query q = [1, 1]. Two earlier positions have keys k₁ = [1, 1] and k₂ = [0, 0]. Their values, the information available to carry forward, are v₁ = [4, 0] and v₂ = [0, 2]. The query and key decide a match. The value determines what that match actually contributes.

**Turn matches into a weighted mixture.** Dot products give scores [2, 0]. Divide by √2 because each key has two coordinates, yielding about [1.414, 0]. Softmax converts them to shares using exp(score) divided by the sum of both exponentials. The result is about [0.804, 0.196]. The mixed value is 0.804×[4, 0] + 0.196×[0, 2], approximately [3.216, 0.392].

**Give the model a sense of order.** Suppose the answer word appears later in the training sentence. A left-to-right generator must predict without reading that future word. A causal mask excludes future scores before softmax, giving those positions zero weight. Position information additionally distinguishes where allowed words occur. A typical bidirectional encoder can attend on both sides of a token; a causal decoder uses earlier positions and the current one.

Project a sequence into queries, keys, and values. Match keys with each query, apply the mask, normalize scores, and combine the allowed values. Many heads can learn different mixtures. A Transformer layer also applies further transformations and residual connections. Your agent repeatedly invokes a model made of such layers as it reads user messages and tool observations.

**Worked example · Mix two pieces of evidence**

1. Imagine one query has scaled scores of 0 and ln(3) against two allowed keys. Exponentiating those scores gives 1 and 3.
2. Divide by their sum of 4. The attention weights are 0.25 and 0.75. If their values are the single numbers 2 and 10, the mixed output is 0.25 × 2 + 0.75 × 10 = 8.
3. If the second key is a future position in a causal decoder, mask it before softmax. The first key now receives all the weight, giving an output of 2.

**Where this comes up.** A document encoder can use words on both sides to represent a phrase. An autocomplete model must generate before the later words exist. Applying the causal mask during training matches what the autocomplete model will see at use time.

<details><summary>Theory, terminology, and a second explanation</summary>

**How does one word pick up information from another?**

A transformer turns each token into a vector. In an attention head, learned transformations make three vectors from each position. The query expresses what information that position seeks, a key describes what a position offers, and a value carries the information it can contribute. A dot product measures compatibility between a query and each key.

Divide the scores by the square root of the key dimension, apply any mask, then use softmax to turn the scores into positive weights that sum to one over allowed positions. The weighted sum of the values becomes the output for that query. Position information helps distinguish order. A causal mask lets a decoder predict the next token using only positions available so far.

**Queries, keys, and values**

Queries express what each token is looking for, keys determine which tokens match, and values carry the information being combined. Compute softmax(QKᵀ/√dₖ)V. In self-attention, the same input sequence feeds three learned projections for Q, K, and V.

**Masking, positional information, and encoder versus decoder models**

A mask disallows selected attention edges. A causal mask lets token 3 attend to tokens 1 through 3. Position information helps represent ordering. Encoders commonly use bidirectional attention, while autoregressive decoders use causal attention for next-token prediction.

Keys determine the weights, values determine what gets mixed, and the mask determines what can participate.

</details>

**Practice**

- Implement single-head attention and test a causal mask.

<details><summary>Check your understanding</summary>

Both allowed keys now get equal scores. What vector arrives at “it”, and why?

Softmax gives each key one half, regardless of their shared score. Half of [4, 0] plus half of [0, 2] gives [2, 1]. Equal matching scores split the contribution evenly even though the contents differ.

</details>

**Connection.** Attention helps explain how a model processes context. Next, follow what an application actually sends to a language model and receives back.

[Further reading · PyTorch · Learn the basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html)

[Back to the reading map](#reading-map)

<a id="stage-5"></a>

## 5. LLM Engineering

Turn language models into reliable application components.

- [5.1 Model behavior and context](#s5-l1)
- [5.2 Prompts and structured outputs](#s5-l2)
- [5.3 Tool calling](#s5-l3)

<a id="s5-l1"></a>

### 5.1 · Model behavior and context

A language model receives a sequence of tokens, which are units of text, and produces scores for possible next tokens. Your application chooses what context goes in. A record from your database can affect an answer only if the system gives the model access to that information.

**Work through this question.** A colleague asks your support assistant, “Is ticket T-17 resolved?” You know the sentence needs a yes or a no. Does the model know which one? Start by imagining exactly what arrives at the model when you send that question.

**Look inside the envelope.** The text is split into small units called tokens. A token can be a whole word, a piece of a word, or punctuation. Different models may split T-17 differently. The model receives the question and any messages your app includes. If the ticket record never entered that envelope, the actual status is still sitting in your database.

**Watch an answer grow.** The model estimates which token could follow the input, chooses one, adds it to the sequence, and repeats. Imagine just two possible continuations for illustration: “Yes” gets 0.6 and “No” gets 0.4. Those numbers describe likely continuations of text. They do not tell you the chance that T-17 is resolved. Adding a lookup result saying “waiting for review” changes the evidence the next token can depend on.

**Make room before you ask.** Imagine a model limit of 1,000 tokens shared between input and output. Your instructions take 120, chat history takes 580, and the latest ticket evidence takes 100. That leaves 200 available for generation. Another 250 tokens of unrelated history would put the input alone over the limit. Trim old chatter while keeping the exact ID and latest lookup result. This finite working space is the context window.

**Change one setting and measure.** Send the same evidence several times. With lower temperature, high-scoring next tokens receive more emphasis. With higher temperature, more alternatives get a chance. Record correct statuses, generated tokens, time until the first token, and time until completion. A more varied wording can still give the same correct status. A faster first token can still lead to a slow complete reply.

The ticket travels from the database into a message, the message becomes tokens, and the model generates a reply conditioned on those tokens. Context selection determines which facts are available. Sampling affects how the answer is expressed. Your agent will need to control both.

**Worked example · Budget a support conversation**

1. For an illustrative combined limit of 4,000 tokens, count 400 for instructions, 900 for history, 1,600 for retrieved text, and 100 for the question. The input totals 3,000.
2. Reserve 600 for the answer. The planned total is 3,600, leaving 400 tokens of headroom. Adding another 700-token passage would exceed the budget by 300.
3. Choose a more relevant passage or trim redundant history. Compare time to first token and total completion time separately, since generating a longer answer can increase the latter.

**Where this comes up.** A release-note assistant can use a more varied sampling configuration to brainstorm headlines. Its version numbers still need checking against the supplied release record, whatever the sampling setting.

<details><summary>Theory, terminology, and a second explanation</summary>

**What does a language model do when you press Send?**

A tokenizer splits text into units called tokens and maps them to numbers. A token may be a word, part of a word, or punctuation. The model processes the sequence and assigns scores to possible next tokens. A decoding rule selects one, appends it to the sequence, and repeats until a stopping condition is reached.

The context window limits how much the model can process in a request. Instructions, conversation history, retrieved passages, and generated tokens all compete for space under the serving system’s limits. Temperature changes the concentration of token probabilities. Lower settings generally favor high-scoring continuations, while higher settings allow more variation. A confident continuation can still contain an error.

**Tokens, context windows, and inference**

Tokenization breaks text into model-specific units. The context window limits how much tokenized information the model can process per request. In autoregressive inference, each generated token becomes context for the next one. Budget for instructions, history, retrieved text, and completion.

**Sampling settings and latency**

Temperature changes how sharply the model favors likely tokens, and top-p limits sampling to tokens covering a probability mass. Compare outputs on repeated prompts, holding the model and context fixed. Track time to first token and total latency separately.

Measure token usage with the target tokenizer and evaluate generated answers against evidence.

</details>

**Practice**

- Compare outputs and token costs across two sampling configurations.

<details><summary>Check your understanding</summary>

The assistant confidently gives yesterday’s status. Would lowering temperature repair it?

First inspect the actual messages. If they contain only yesterday’s record, lower temperature can make the same stale answer more repeatable. Fetch the current record, include it with the ticket ID, then measure accuracy again.

</details>

**Connection.** A free-form reply is readable by a person. To drive a UI reliably, define the structure the application can accept.

[Further reading · Ollama · Tool calling](https://docs.ollama.com/capabilities/tool-calling)

<a id="s5-l2"></a>

### 5.2 · Prompts and structured outputs

A prompt supplies instructions and task data. A schema states what fields and values the result may contain. Think of your Angular component receiving a response: it needs a predictable shape and a meaningful value before it can display the correct state.

**Work through this question.** Your Angular component expects an object with a ticket ID and a status. A perfectly understandable reply such as “T-17 is waiting for review” makes the component show a blank status badge. How do you turn a language task into a dependable data contract?

**Start from the consuming component.** Suppose the badge supports waiting, resolved, and unknown. Write down the smallest useful value: {"ticket_id":"T-17","status":"waiting"}. Both fields are required, and the status must be one of those three strings. Now the model and the renderer have a shared definition of success. This definition is the output schema.

**Teach the translation with one example.** Give a short instruction: map a supplied ticket record into those fields and use unknown when the record lacks a status. Show a different ID, T-24, with “work finished” mapped to resolved. Then provide T-17 with “waiting for review”. The instruction sets the rule, the example demonstrates the mapping, and the current record supplies the fact.

**Test syntax, shape, and truth separately.** Try three responses. The sentence from the opening fails JSON parsing. The object {"ticket_id":"T-17","status":"paused"} parses but fails the allowed-values check. An object claiming resolved passes both checks yet contradicts the record. Validate at the application boundary and compare factual fields with the trusted record whenever the mapping is known.

**Treat a partial answer as unfinished.** A stream might pause after the text “res” inside a JSON string. Keep the badge pending until a complete object has been parsed and checked. For a malformed reply, one bounded retry can include the exact validation failure. If that attempt fails, show a recoverable error. If your service already has the canonical status, mapping it directly in code is simpler.

Work backward from the UI: define its contract, demonstrate the desired mapping, supply the evidence, and validate before rendering. You will reuse this same boundary in the opposite direction when a model sends arguments to an agent tool.

**Worked example · Classify a message before routing it**

1. For “I cannot sign in”, define a result with category restricted to access, billing, or other, plus a required quote copied from the message.
2. A result with category access and quote “cannot sign in” passes the allowed-category check and the evidence check. A result containing category login fails the enum rule.
3. Return the specific validation error to a bounded repair attempt. If the response still fails, route the message to manual review. Keep the original input and validation outcome available for evaluation.

**Where this comes up.** An Angular dashboard expects named ticket categories. A schema prevents unexpected keys from silently breaking grouping, while a labeled sample of real tickets measures whether the chosen categories actually match user intent.

<details><summary>Theory, terminology, and a second explanation</summary>

**How do you turn an unpredictable answer into data your UI can use?**

A prompt states the task, identifies the input, and specifies the desired output. A worked example can clarify ambiguous labeling rules. A schema describes the shape of a result, including required fields, types, and allowed values. Together they make the contract explicit for the model and the application consuming its response.

A response can fit a schema and still be factually wrong. Parse the completed payload, check the schema, then apply domain rules such as whether a cited identifier belongs to the supplied records. When streaming, a partial JSON fragment may be incomplete. Show provisional text separately and commit application state only after validation succeeds.

**Instructions, examples, and output schemas**

Specify the task, show examples of ambiguous cases, and define a schema for anything consumed by code. For an issue classifier, use a category enum and a short reason. Test both a typical example and an input that belongs to multiple categories.

**Retries, validation, and streaming**

Validate complete output before acting on it. When support is available, constrained generation can help match a schema, but business rules still need checks. Cap retries and surface errors. Treat streamed fragments as partial until the message is complete.

Validate structure in code and test meaning with representative examples.

</details>

**Practice**

- Parse and validate a structured answer and handle malformed output.

<details><summary>Check your understanding</summary>

The model returns valid JSON for T-24 when the user asked about T-17. Which check should catch it?

Compare the returned ID with the requested ID. Both values can be strings and satisfy the schema. The mismatch is a task-level error, so reject the result before updating T-17’s badge.

</details>

**Connection.** A structured object can describe a proposed action as well as an answer. That leads directly to tool calling.

[Further reading · Ollama · Tool calling](https://docs.ollama.com/capabilities/tool-calling)

<a id="s5-l3"></a>

### 5.3 · Tool calling

You already know how to validate structured output. This time the object asks your program to do something, such as look up a ticket. Tool calling is the exchange in which the model proposes the call, your code executes it, and the result comes back as evidence.

**Work through this question.** A model can produce the sentence “I checked T-17” without ever touching your ticket system. What would have to happen inside your program for that sentence to be earned?

**Hand over a menu of allowed operations.** Publish a description for lookup_ticket: it reads one record and takes a single string named ticket_id. The model sees the name, description, and parameter shape. The actual database function stays inside your application. For “Where is T-17?”, the model can now propose lookup_ticket with {"ticket_id":"T-17"}.

**Make one small decision in code.** Your dispatcher looks up the proposed name in an allowlist. It checks the argument type and the caller’s access, then calls the matching Python function. If the proposal contains the number 17, reject it and return a clear argument error. Silently guessing a prefix could send you to the wrong record.

**Follow the observation back to the answer.** Imagine the function returns {"ticket_id":"T-17","status":"waiting"}. Append the original assistant tool request and its matching tool response to the conversation. On the next model call, that observation is evidence for “T-17 is waiting.” Without the second call, your app has a lookup result but has not yet asked the model to explain it.

A tool call crosses the model–application boundary twice. A request travels out, your code validates and executes it, and an observation travels back. The bounded agent loop in Stage 8 will repeat this exchange when the first observation creates a new question.

**Worked example · Look up a delivery without guessing its status**

1. The user asks where order A17 is. The model requests lookup_order with order_id set to A17. The server checks the identifier and confirms the signed-in user can view it.
2. The lookup returns status dispatched and a tracking event timestamp. Pass these fields back with the corresponding tool-call identifier.
3. The assistant can now report the recorded dispatch. If no delivery estimate came back, it can say that the estimate is unavailable. A malformed identifier gets a validation result before the lookup runs.

**Where this comes up.** A customer support assistant might know an order number copied into the chat. Ownership is still checked by the application against the signed-in account on every lookup.

<details><summary>Theory, terminology, and a second explanation</summary>

**Who actually executes an action requested by a model?**

A tool exposes a named application capability with a description and an argument contract. The model may return a request to call it. Your application receives that request, checks its name and arguments, verifies the caller’s permissions, and decides whether execution is allowed. A tool request itself has no effect on the underlying service.

After execution the application sends a structured result back into the conversation, associated with the original call. The model can then explain the result or request another allowed action. A finite step limit, clear error results, and timeouts keep the loop understandable when a dependency is unavailable.

**Tool schemas and argument validation**

A tool schema names the action and defines its arguments. A read-only search tool might require query and accept limit from 1 to 20. Validate those types and bounds in the backend and enforce authorization against the caller’s identity.

**Executing tools and returning results to the model**

When the model emits a tool call, dispatch the validated arguments, collect a structured result, and send it back with the matching call identifier. For a catalog lookup, return found records or a typed error so the model can explain the result or ask for clarification.

Keep authority, validation, and execution in application code. Use the model to select and explain permitted actions.

</details>

**Practice**

- Wire a read-only tool into a model loop and test an invalid argument.

<details><summary>Check your understanding</summary>

A model proposes close_ticket even though you exposed only lookup_ticket. What should the next trace entry contain?

Record an unknown-tool error and leave the ticket unchanged. If you continue the model conversation, return that error as the observation so the model can choose a supported next step.

</details>

**Connection.** You can change model behavior through context and tools. Next, establish a baseline before deciding whether training the model would help.

[Further reading · Ollama · Tool calling](https://docs.ollama.com/capabilities/tool-calling)

[Back to the reading map](#reading-map)

<a id="stage-6"></a>

## 6. Fine-tuning & Model Optimization

Decide when adapting model weights makes sense and measure the result.

- [6.1 Dataset design and baselines](#s6-l1)
- [6.2 LoRA and QLoRA](#s6-l2)
- [6.3 Efficient inference](#s6-l3)

<a id="s6-l1"></a>

### 6.1 · Dataset design and baselines

Before changing weights, collect examples of what good behavior means. Run the current system on them. That starting measurement is a baseline. It lets you distinguish a missing fact, a confusing instruction and a recurring behavior that might benefit from training.

**Work through this question.** Your assistant sends eight of twenty password-reset tickets to the billing queue. A teammate suggests fine-tuning. Before spending a day training, can you design an experiment that tells you what actually went wrong?

**Define one decision you can score.** Use an input ticket and one expected queue per example. A ticket saying “I forgot my password” has label account-access. Agree on ambiguous cases with the people who route real tickets. If two identical inputs have different expected labels because annotators followed different rules, the training signal itself is inconsistent.

**Keep an honest exam paper.** Group duplicates, near-duplicates, and messages from the same incident before dividing the data. Reserve a final test set. Use separate development examples while changing the system. Otherwise a copied support template can appear on both sides and make memorization look like generalization.

**Try the smallest plausible fix.** On a development set of 20 tickets, 12 correct is 60%. Inspect the eight failures. If each contains “locked out” and the instructions omit that phrase, add a clear routing example and rerun. If three depend on a policy that changed yesterday, retrieve the current policy. If many distinct phrasings still defeat a stable rule, compare fine-tuning on separate labeled examples.

**Measure what changed.** Suppose the better prompt routes 17 of the same 20 correctly. That is 85%, a 25 percentage-point improvement on that development set. Inspect which categories gained or lost. Freeze your choice before opening the final test set. A result on examples used to choose the prompt is still development evidence.

The baseline gives you a starting measurement. Error inspection tells you whether the missing ingredient is an instruction, a changing fact, or a repeated behavior that may benefit from training. A held-out test measures how the selected solution transfers.

**Worked example · Evaluate a proposed routing model**

1. Define three ticket queues and label boundary cases. Keep multiple messages about the same incident together when splitting the data.
2. On 50 validation tickets, a simple prompt routes 39 correctly, or 78%. An adapter routes 42 correctly, or 84%. Inspect the three-ticket net gain and identify which errors changed.
3. Suppose rare billing tickets now route less reliably. Compare category-level results and the cost of those mistakes before choosing a model. Confirm the decision on held-out test incidents.

**Where this comes up.** An internal policy bot misses yesterday’s rule change. Retrieve the latest approved policy for this problem. Consider tuning separately if the bot repeatedly fails to follow the required answer format even when it has the correct evidence.

<details><summary>Theory, terminology, and a second explanation</summary>

**How can you tell whether fine-tuning is worth doing?**

A baseline is the result you can already achieve with a specified model, prompt, and evaluation procedure. Start with examples of the behavior users need. If the answer depends on changing facts, retrieval can supply current evidence. If the problem is a repeated mapping from input to desired behavior, labeled examples can test whether fine-tuning improves that mapping.

Each instruction example pairs a realistic input with a target response that follows a consistent rule. Separate training data from held-out data before iterating. Group related records together so duplicates and paraphrases cannot cross the split. Use validation for decisions and a final untouched test set to estimate performance after those decisions.

**Prompting versus retrieval versus fine-tuning**

Start with a prompt-only baseline for instruction changes. Use retrieval for current or private facts that can be supplied as evidence. Fine-tuning changes model weights and can teach repeated behavioral patterns. Compare all candidates against the same held-out tasks.

**Instruction datasets, held-out examples, and data quality**

An instruction dataset pairs inputs with desired responses. Include ambiguous inputs and expected handling. Reserve a test set before training and deduplicate by underlying problem, so paraphrases of the same issue cannot inflate measured gains.

Write down the target behavior and measure a simple baseline before spending compute on training.

</details>

**Practice**

- Build a small typed dataset and reserve a held-out evaluation split.

<details><summary>Check your understanding</summary>

Ten test tickets come from the same incident as training tickets. Why is moving only the identical sentences insufficient?

Near-duplicate wording, customer details, and incident-specific clues can still reveal the label. Move the whole related group to one split, then evaluate on genuinely independent incidents.

</details>

**Connection.** Once you have a repeatable task and held-out examples, examine how to adapt weights without updating the entire model.

[Further reading · Google · Rules of machine learning](https://developers.google.com/machine-learning/guides/rules-of-ml)

<a id="s6-l2"></a>

### 6.2 · LoRA and QLoRA

A model stores much of what it learned in large weight matrices. LoRA learns a compact change to selected matrices while leaving the original weights fixed. QLoRA adds a low-precision representation of the base model to reduce training memory needs.

**Work through this question.** Your routing model has a stable pattern of mistakes. You want to train it on corrected tickets, but updating every weight is expensive. Could you leave the original model in place and teach it a small correction?

**Picture a correction sheet.** A layer transforms an input vector using a matrix of weights W. Ordinary fine-tuning can update W directly. Instead, keep W fixed and add a learned correction to the layer output. The ticket still passes through the original layer. Your training examples teach the extra path how to adjust the result.

**Calculate what becomes smaller.** For a toy 4-by-4 matrix, a fully unrestricted correction contains 16 numbers. A rank-one correction can be written as a 4-by-1 column multiplied by a 1-by-4 row. That uses 4 + 4 = 8 trainable numbers. If the row is [1, 0, 0, 0], only the first input feature drives this correction. The column determines how that one signal changes each output.

**Locate the trade-off.** That shared signal means rank one cannot express every possible correction. More rank gives the update more independent directions and adds parameters. Low-Rank Adaptation, or LoRA, applies these small trainable factors to selected layers. Choose the layers and rank using held-out routing results, while keeping the base model frozen.

**Separate storing from learning.** QLoRA also stores the frozen base weights in a low-bit representation, commonly four bits. During training the system uses a suitable computation precision and learns adapter weights. Memory still goes to activations, adapter state, and computation buffers. A four-bit base does not imply the entire training run uses four bits per number.

Stage 3 matrix multiplication now pays off. A small pair of matrices produces a structured correction. LoRA trains that correction, QLoRA reduces frozen-base storage, and the evaluation set tells you whether either choice improves ticket routing.

**Worked example · Count the trainable numbers**

1. Take one weight matrix with 1,000 rows and 1,000 columns. Updating every entry would train 1,000,000 parameters.
2. At rank 8, use factors shaped (1,000, 8) and (8, 1,000). Together they contain 8,000 + 8,000 = 16,000 trainable parameters, or 1.6% of this matrix’s original count.
3. Their product has shape (1,000, 1,000), so the scaled correction fits the frozen layer. Evaluate the adapted model on unseen examples to see whether rank 8 provided enough capacity.

**Where this comes up.** A support team wants different response styles for two products. Separate small adapters can reuse a common base. Packaging each adapter with the correct base revision is essential when comparing deployments.

<details><summary>Theory, terminology, and a second explanation</summary>

**How can a small adapter change a large model?**

A neural network contains matrices of learned weights. Low-rank adaptation, or LoRA, freezes a chosen weight matrix and learns a correction built from two smaller matrices. Their shared inner dimension is called the rank. This constrains what the correction can represent and reduces the number of trainable parameters.

QLoRA combines trainable adapters with a quantized, frozen base model. Quantization stores the base weights using compact representations and recovers approximate values for computation. The training job still needs memory for activations, adapter gradients, and optimizer state, so fitting the weights in memory is only one part of estimating feasibility.

**Low-rank adapters and target modules**

LoRA freezes base weights and learns a low-rank weight update. For a square 1,024-dimensional projection and rank 8, two adapter matrices use 16,384 trainable entries in place of a full 1,048,576-entry update. Choose target modules and rank using validation results.

**Quantized base models and adapter training**

QLoRA keeps the base model frozen in a quantized representation while training adapters. The base needs less memory, but activations, adapters, and optimizer state still consume memory. Evaluate quality and actual peak memory on the workload you plan to use.

Adapter parameter count depends on the targeted dimensions and rank. Peak training memory also depends on the batch and sequence length.

</details>

**Practice**

- Train a small adapter and compare held-out results to the base model.

<details><summary>Check your understanding</summary>

For a 100-by-80 target matrix and rank 4, how many factor entries are trainable, ignoring bias and scaling?

The factors can be 100 by 4 and 4 by 80. That is 400 + 320 = 720 trainable entries for this adapter. Their product has the required 100-by-80 shape, with at most four independent update directions.

</details>

**Connection.** Training changes what the model does. Serving it raises a different problem: how quickly and cheaply can it produce acceptable answers?

[Further reading · Google · Rules of machine learning](https://developers.google.com/machine-learning/guides/rules-of-ml)

<a id="s6-l3"></a>

### 6.3 · Efficient inference

Inference means using a trained model to generate an output. A user notices waiting time; an operator also cares how many requests finish per minute and how much memory they use. These measurements can move in different directions.

**Work through this question.** Eight people ask the support assistant for help at once. You hear two complaints: “I waited too long for the first word” and “the server finishes too few tickets per minute.” They sound alike, but they measure different things.

**Time the trip of one ticket.** Start a timer when a request arrives, then mark when processing starts, when the first output token appears, and when the answer finishes. Imagine 200 ms in a queue, 300 ms to process the prompt, and 500 ms to finish generation after the first token. The first token arrives at 500 ms and completion at 1,000 ms.

**Give several requests a shared ride.** If four separate requests each occupy the device for one second, sequential service finishes four in four seconds. Suppose a measured batch finishes four in 1.6 seconds. Throughput becomes 2.5 requests per second. Someone waiting for that batch to form can still see a slower first token, so measure the distribution of per-user waits as well.

**Spend memory on the right work.** Quantization stores weights in fewer bits, potentially freeing memory for larger batches. Quality and speed depend on the model, hardware, and implementation. A cache can reuse prior work, such as the shared instruction prefix. Reusing a completed answer for T-17 after its status changes would return a stale fact. Cache keys, scope, and freshness matter.

Use the same routing questions and target hardware for each configuration. Record memory, requests per second, first-token latency, complete-response latency, and correct answers. The right choice is the one that meets the support desk’s response target while preserving the needed task quality.

**Worked example · Compare two serving configurations**

1. Replay the same 20 requests, each generating 50 tokens. The run produces 1,000 output tokens. If configuration A takes 10 seconds, its aggregate output throughput is 100 tokens per second.
2. Configuration B finishes in 8 seconds, giving 125 tokens per second. If its 95th-percentile time to first token rises from 0.4 to 0.9 seconds, interactive users may experience a slower start.
3. Compare both on the same answer-quality checks and memory budget. Repeat with longer prompts and realistic concurrency before picking a configuration.

**Where this comes up.** A nightly summarization queue can tolerate waiting for a batch. A live coding assistant benefits from a quick first response. The same throughput measurement can inform different deployment choices for these workloads.

<details><summary>Theory, terminology, and a second explanation</summary>

**How do you make generation faster without losing track of quality?**

Latency measures how long one request waits. Throughput measures how much work a system completes per unit of time. Batching groups requests so hardware can do more work together. A queue that waits to form batches can improve throughput while increasing the wait experienced by an individual user.

Quantization uses lower-precision representations of weights, which can reduce memory use. Its speed depends on hardware and available kernels. A key-value cache stores intermediate attention information from earlier tokens so later generation steps can reuse it. Longer sequences and more concurrent requests increase cache memory demand.

**Quantization, batching, and caching**

Quantization reduces weight precision; batching groups requests; caching reuses work such as prefix computation where supported. Benchmark each separately. Batching can improve tokens per second while increasing wait time if requests queue for a batch.

**Throughput, latency, and output quality**

Throughput measures work completed per unit time; latency measures how long a request waits. Track p50 and p95 latency together with quality scores. Compare configurations at identical concurrency, prompt lengths, and generation limits.

Report request latency, throughput, memory, and task quality together under a stated workload.

</details>

**Practice**

- Record memory, latency, and quality for two inference configurations.

<details><summary>Check your understanding</summary>

A batch doubled throughput, yet the slowest users wait longer. What would you inspect first?

Separate queue time from execution time in traces. A long wait to fill batches can explain both observations. Reduce the maximum batching delay and measure throughput and tail latency again.

</details>

**Connection.** You now have a model you can serve. To answer questions about changing documents, next supply fresh evidence at request time.

[Further reading · Google · Rules of machine learning](https://developers.google.com/machine-learning/guides/rules-of-ml)

[Back to the reading map](#reading-map)

<a id="stage-7"></a>

## 7. RAG & Knowledge Engineering

Build document retrieval that can be inspected, tuned, and evaluated.

- [7.1 Ingestion and chunking](#s7-l1)
- [7.2 Retrieval and reranking](#s7-l2)
- [7.3 Grounding and RAG evaluation](#s7-l3)

<a id="s7-l1"></a>

### 7.1 · Ingestion and chunking

A model cannot read a whole company handbook on every request if the handbook exceeds the available input space. Retrieval-augmented generation first selects relevant text and then uses it to help answer. Ingestion prepares that text. Chunking divides it into pieces that can be retrieved individually.

**Work through this question.** A handbook has one rule for ordinary tickets and a different rule for urgent ones. Imagine handing a colleague a slip of paper that says only ‘after two days’. Could they safely apply it?

**Keep the condition attached.** Read the source aloud: ‘Ordinary requests: follow up after two days. Urgent requests: call the duty desk immediately.’ A fixed cut after ‘Urgent requests’ strands its instruction on the next slip. The two strings still exist in storage, yet neither slip on its own explains the urgent rule.

**Cut at a change in meaning.** Make one passage for each complete rule. Repeat the heading if both passages need it. A chunk is this independently retrievable piece. Some overlap helps when a definition carries into the next paragraph. Too much overlap fills the answer window with copies of the same sentence.

**Give the slip a return address.** Store the passage alongside handbook version 3, section ‘Follow-up’, and its source identifier. When version 4 changes two days to three, replace or retire the stale passage. Retrieve the ordinary rule and follow its identifier back to the source as a check.

Ingestion turns a human document into small pieces that still make sense alone. Chunk boundaries preserve meaning; metadata preserves where that meaning came from. Retrieval can only return what this step preserved.

**Worked example · Index a leave policy with a meaningful exception**

1. A section says requests need five days’ notice. The next sentence exempts emergency leave. Keep those sentences together under the Requests heading.
2. Store the text with its document ID, revision, section heading, and source location. When rendering a citation, use those fields to open the original passage.
3. Ask “How soon can I request emergency leave?” Inspect the retrieved text. If the rule appears without its exception, revise the boundary and rerun the query.

**Where this comes up.** In an installation guide, a command and its prerequisites may sit under neighboring headings. Include enough heading context to identify the applicable platform, especially when commands differ between systems.

<details><summary>Theory, terminology, and a second explanation</summary>

**What must happen before an assistant can search a handbook?**

Ingestion turns a source document into searchable records. First parse its structure, including headings, paragraphs, lists, and tables. Then split it into chunks, each small enough to retrieve and read while preserving a coherent claim. A chunk that separates an exception from its rule can lead to a confidently incomplete answer.

Keep the original source identity, version, heading path, and location with each chunk. These fields let the application display citations and replace old records when a document changes. Overlap can preserve continuity across boundaries, but too much overlap may fill the result list with copies of one passage.

**Parsing and chunk boundaries**

Parse documents into usable text while preserving headings and structure. Split at meaningful boundaries, such as a method’s explanation and its example. Compare retrieval on a fixed question set before choosing chunk size or overlap.

**Metadata and source references**

Store a stable document ID, chunk ID, title, and source location with each embedding. A result from an Angular guide might include its section heading and URL so your answer can show where the evidence came from and you can update stale chunks.

Good chunks remain understandable on their own and trace back to an identifiable source passage.

</details>

**Practice**

- Index a small set of technical docs with stable source references.

<details><summary>Check your understanding</summary>

A table says ‘48’ under a column headed ‘Hours’. What must travel with the cell?

Keep the column unit and the row label with the value. Otherwise even perfect retrieval of ‘48’ leaves the model guessing what was measured.

</details>

**Connection.** Once the passages exist, you need a way to choose which ones the model should read.

[Further reading · Sentence Transformers · Retrieve and re-rank](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html)

<a id="s7-l2"></a>

### 7.2 · Retrieval and reranking

A retriever produces candidate passages for a question. A reranker looks more carefully at the shortlist and orders it again. Earlier vector search supplies one way to find candidates; exact words, product codes or filters can supply other clues.

**Work through this question.** A developer searches your guide for ‘E217 after changing my email’. One page names E217. Another talks about a stale profile but never prints the code. Which should you read?

**Use two clues.** A word-based search rewards exact terms and can find the rare string E217. A meaning-based search embeds the whole question and may find ‘profile updates fail after identity changes’. Each clue is valuable. Either search can miss what the other sees.

**Build a shortlist.** Suppose word search returns pages A and B while vector search returns C and A. Merge by document ID to get A, B, C. Keep only pages for the relevant product version before final selection. Combining two retrieval methods like this is called hybrid retrieval.

**Read the candidates more closely.** A reranker compares the full question with each candidate passage. A only lists error codes; C explains the cause and fix; B is an obsolete example. If C makes it into the shortlist it can move ahead of A. If C was excluded earlier, reranking the remaining pages cannot recover it.

Retrieval gives you candidates cheaply. Reranking spends more work comparing a few candidates carefully. The final context is the actual text the model can inspect. Debug a poor answer by finding the first step at which the supporting passage disappeared.

**Worked example · Find the definition of an unfamiliar error**

1. For “Why does upload stop with E42?”, lexical search surfaces the error catalog because it contains E42. Dense search surfaces a troubleshooting guide that describes interrupted file transfers.
2. Merge the two result lists by document ID. Apply the product-version constraint and score each remaining candidate against the full question.
3. Select the catalog entry that defines E42 and the guide that gives the matching remedy. If the definition never appeared among candidates, expand or improve retrieval before adjusting the reranker.

**Where this comes up.** A technical documentation assistant handles both exact API symbols and casual descriptions such as “the upload keeps freezing”. Test representative examples of each query type when tuning the shortlist size.

<details><summary>Theory, terminology, and a second explanation</summary>

**Why can one search miss the right document while another finds it?**

Lexical search scores matching words and can excel at exact product codes. Dense search represents queries and passages as vectors and compares their positions in a learned space. This can retrieve paraphrases that share few words. Hybrid retrieval combines candidates from both methods so a later stage can consider their complementary strengths.

A reranker jointly evaluates a query and each candidate passage to refine their order. It costs more work per candidate, so it usually runs on a shortlist. It can only promote passages that reached that shortlist. Enforce access and version constraints when gathering candidates, then choose a small, diverse set that fits the model’s context budget.

**Sparse, dense, and hybrid retrieval**

Sparse retrieval matches terms and works well for exact names. Dense retrieval compares learned embeddings and can match paraphrases. Hybrid retrieval merges their candidates. Compare searches for an exact error code and a symptom described in plain language.

**Filtering, reranking, and context selection**

Filter candidates by allowed scope, rerank promising results using a query–document scorer, and pack the strongest distinct evidence into context. For versioned docs, filter by version before ranking so old instructions cannot displace relevant current results.

Inspect candidates before reranking and evidence after reranking to locate the stage where relevance was lost.

</details>

**Practice**

- Compare lexical and vector retrieval on the same questions.

<details><summary>Check your understanding</summary>

Your supporting passage is ranked 18th initially and only the first 10 are reranked. Will a more accurate reranker alone fix it?

It never sees passage 18. Increase initial coverage or improve retrieval, measure the change, then check the reranker.

</details>

**Connection.** The highest-ranked passage may still lack the answer. Next, check whether the returned evidence actually supports the claim.

[Further reading · Sentence Transformers · Retrieve and re-rank](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html)

<a id="s7-l3"></a>

### 7.3 · Grounding and RAG evaluation

Grounding means that the supplied evidence supports what the assistant says. A citation gives a location where a reader can check. To evaluate a retrieval system, distinguish whether the right passage arrived from whether the answer used it correctly.

**Work through this question.** Your assistant answers ‘Follow up after 24 hours’ and cites page 8. Page 8 really exists. Open it: it only explains how a reviewer gets assigned. What exactly went wrong?

**Underline the claim and its evidence.** Write the answer as a testable claim: the policy specifies 24 hours. Look for words or facts on page 8 that support that deadline. A citation identifies a source. Grounding requires the source to support what the assistant actually asserts.

**Separate two possible failures.** Inspect the passages given to the model. If the deadline was on page 9 and page 9 never arrived, investigate retrieval. If page 9 arrived with a 48-hour deadline but the model wrote 24, inspect how the model used the evidence. Those failures need different repairs.

**Count the right events.** Suppose 8 of 10 questions have a known source; the remaining 2 are unanswerable from the handbook. If the correct passage appears for 6 of the 8, single-source retrieval hit rate is 75%. Grade the 2 unanswerable cases separately: a precise admission of missing evidence can be the correct outcome.

Build an evaluation set with the question, expected evidence, and acceptable answer. First check whether the evidence arrived. Then check whether the answer follows from it. This keeps a fluent sentence from hiding a broken retrieval step.

**Worked example · Score a retrieval success and an answer failure**

1. Two passages together explain a refund rule. The top three results contain only one of them, so recall at 3 is 1 ÷ 2 = 0.5.
2. The retrieved passage confirms eligibility within 14 days. If the assistant also promises a processing time of two days, the eligibility claim is supported and the processing-time claim is unsupported.
3. A grounded reply states the eligibility condition with its citation and says the available passage gives no processing time. Record the retrieval miss separately from the unsupported assertion.

**Where this comes up.** A service-desk assistant should be able to say that its copied policy omits a deadline. Track that outcome alongside accuracy on answerable questions so abstaining from everything cannot appear successful.

<details><summary>Theory, terminology, and a second explanation</summary>

**How do you know whether an answer is supported by the retrieved text?**

Retrieval-augmented generation supplies source passages alongside a question. A grounded answer makes claims supported by those passages. Citation checking examines whether the cited passage actually supports the particular claim. A link to a relevant document can still point to a passage that lacks the needed evidence.

Evaluate retrieval and generation separately. For a query with labeled relevant passages, recall at k is the fraction of those passages found among the first k results. Then examine the answer claim by claim. Include questions whose answers are absent so you can test whether the assistant states the evidence gap.

**Grounded answers and abstention**

A grounded answer makes claims supported by retrieved evidence. When evidence is missing or ambiguous, ask for clarification or state what the sources establish. Test with a question whose answer is deliberately absent from the indexed corpus.

**Retrieval recall and citation accuracy**

Retrieval recall checks whether relevant evidence appeared in the candidate list. Citation accuracy checks whether cited text supports the associated claim. A system may retrieve the correct source yet cite an irrelevant section, so score those separately.

Check whether evidence was found, whether it supports each claim, and how the assistant behaves when evidence is missing.

</details>

**Practice**

- Create an evaluation set with answerable and unanswerable questions.

<details><summary>Check your understanding</summary>

The answer is factually correct from memory, but the cited passage is silent. Does it pass a source-grounding test?

No. It may pass factual accuracy while failing grounding. Give credit only when the supplied source supports the claim.

</details>

**Connection.** You can now supply facts. Next, let a program decide whether it needs another fact before it answers.

[Further reading · Sentence Transformers · Retrieve and re-rank](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html)

[Back to the reading map](#reading-map)

<a id="stage-8"></a>

## 8. Agentic AI Fundamentals

Build a bounded agent loop with clear tools, state, and stopping rules.

- [8.1 From workflows to agents](#s8-l1)
- [8.2 State and memory](#s8-l2)
- [8.3 Single-agent reliability](#s8-l3)

<a id="s8-l1"></a>

### 8.1 · From workflows to agents

A tool is a function your application can run. A workflow follows steps selected by the programmer. An agent loop lets a model choose a next step from available actions after it sees what happened. Start with a single decision: can we answer now, or do we need one more lookup?

**Work through this question.** A user asks ‘Can I follow up on T-17?’ If the ticket is waiting, you need the waiting policy. If it is already closed, looking up that policy wastes a call. Who decides what happens next?

**Start with the fixed part.** Your program receives the question, offers a lookup tool, and validates the proposed ticket ID. The model proposes an action; Python executes it. The distinction matters because a sentence claiming to have looked up T-17 proves nothing.

**Put the observation back into the conversation.** The tool returns status=waiting, age=3. Append that observation to the history. On the next turn the model can request the policy. If status were closed, it could instead answer using the existing evidence. The earlier result changes the next choice.

**Give the loop an exit.** A final answer ends the run. A maximum turn count stops a model that repeatedly requests the same ticket. If every task always required exactly the same two calls, a fixed workflow could run them directly. The reason to use a model decision here is the branch introduced by the observation.

The agent consists of a model that proposes, code that validates and acts, a record of what happened, and a stopping rule. Remove the observation and the model loses its grounds for choosing the next action.

**Worked example · Trace a support assistant’s first two decisions**

1. A customer asks where order 42 is. The model proposes a lookup with order ID 42. The application checks that the signed-in customer owns the order.
2. The lookup returns “dispatched” and a carrier reference. The assistant can now choose a carrier lookup because the initial record contains no delivery estimate.
3. The carrier returns Friday. The assistant reports the estimate and finishes. If the carrier is unavailable, a call limit prevents an endless series of lookups.

**Where this comes up.** A parcel tracker that always calls the same two endpoints is straightforward to implement as a workflow. A support inbox covers many request types, so choosing among a small set of permitted lookups can reduce the number of hard-coded branches.

<details><summary>Theory, terminology, and a second explanation</summary>

**Who decides what the application does next?**

In a workflow, you write the order of operations. A form submission might always validate fields, look up a record, and render a receipt. A language model can help with one of those steps, such as summarizing a record, while your application still controls the sequence.

An agent can choose its next step from the actions your application offers. A tool is a callable action with defined inputs. Your code validates the proposed input, runs the tool, and gives the result back to the model as an observation. The model can then answer, request another action, or ask for missing information. Your code enforces the stopping conditions.

**Agent loop, tool use, and observations**

An agent loop reads state, chooses an action, calls a tool, and uses the observation to decide the next step. For an approved document lookup, it can search, inspect the returned snippets, and stop once there is enough evidence. Enforce an explicit maximum number of calls.

**When to use a workflow, an agent, or a single model call**

Use one model call for a self-contained transformation. Use a workflow when the execution order is known. Introduce an agent when the next step depends on observations, such as deciding whether a lookup needs follow-up after a tool reports no results.

Point to the line in your design where the next action is chosen. That tells you which decisions require an agent.

</details>

**Practice**

- Draw the control flow of an assistant and identify model decision points.

<details><summary>Check your understanding</summary>

Can one model call that summarizes a ticket supplied in the prompt solve the same problem if a current policy is also required and absent?

It lacks the policy. Supply that evidence beforehand in a fixed workflow, or give an agent a tool and a chance to inspect the result.

</details>

**Connection.** The next decision depends on the last result. Next learn exactly what to keep between steps and between user turns.

[Further reading · Anthropic · Building effective agents](https://www.anthropic.com/research/building-effective-agents)

<a id="s8-l2"></a>

### 8.2 · State and memory

An individual model call sees only the information provided to it. The application must carry an unfinished task forward. State records where this run stands. Memory can preserve selected information across runs. Scope determines which user or conversation may use it.

**Work through this question.** You ask about ticket T-17. The assistant asks which team owns it. You answer ‘Payments’. How does it know what ‘Payments’ refers to when the second message arrives?

**Give the conversation an address.** Create thread 42 and store the unresolved question and ticket ID in it. On the next request, load thread 42 for its owner and add team=Payments. This small record is state: information one step needs from another.

**Decide what survives this task.** The ticket ID belongs to this conversation. A user preference such as ‘show dates in local time’ may be useful on future tickets if the product supports storing it. Giving each fact a scope prevents an old ticket number from quietly shaping tomorrow’s answer.

**Resume from a known point.** Save a checkpoint after lookup with its result, the next action ‘search policy’, and two model turns remaining. If the worker restarts, load all three. Restoring history while resetting the budget can accidentally turn a bounded loop into repeated work.

State connects one decision to the next. A checkpoint makes a particular point recoverable. Longer-lived memory needs an owner and scope. Choosing the smallest appropriate scope makes agent behavior easier to predict.

**Worked example · Resume a study session after a disconnect**

1. Save the thread ID, lesson ID, last completed exercise, and two remaining tool calls after loading a lesson.
2. On reconnect, verify the user owns the thread and load that checkpoint. Continue at the next exercise with two calls remaining.
3. When the exercise is complete, mark the run finished. Persist “prefers Python examples” separately if the learner chose to save that preference.

**Where this comes up.** A tutoring app can resume an interrupted exercise without carrying a wrong answer into unrelated lessons. Keeping every chat turn forever also raises storage and privacy costs. Store the smallest useful record and give users control over durable preferences.

<details><summary>Theory, terminology, and a second explanation</summary>

**What should an assistant remember after the page closes?**

State describes where a particular run is now. It might contain the chosen document, latest search results, remaining steps, and whether the assistant is waiting for feedback. A checkpoint saves enough of that state to continue after a pause or restart.

Memory is information deliberately retained for later use, such as a learner’s preferred programming language. Give each stored value a scope and lifetime. A saved preference can belong to a user across sessions. A draft answer can belong to one thread, and an elapsed-time counter can belong to one attempt.

**Thread state and memory scopes**

Thread state holds data needed for a particular conversation or run. Durable memory stores selected data for later use, such as user preferences. Separate those scopes by user and purpose, and retain only fields the system needs to resume or personalize.

**Checkpoints, budgets, and termination**

A checkpoint records progress at a safe boundary. Store completed step IDs alongside the remaining budget so a retry can resume without starting over. Stop execution when the goal succeeds, the tools cannot make progress, or an enforced deadline is reached.

For each piece of information, name its owner, lifetime, and the event that clears it.

</details>

**Practice**

- Resume a stopped agent run from a checkpoint.

<details><summary>Check your understanding</summary>

Two people both call their conversation ‘thread 1’. Is that a sufficient storage key?

No. Use an owner-scoped identifier and verify ownership on access so one conversation cannot load the other person’s state.

</details>

**Connection.** Once a task can continue over several steps, failures can also span several steps. Next decide which actions are safe to retry.

[Further reading · Anthropic · Building effective agents](https://www.anthropic.com/research/building-effective-agents)

<a id="s8-l3"></a>

### 8.3 · Single-agent reliability

An agent can choose the right tool and still receive a timeout, an invalid argument or an ambiguous result. Reliability means deciding what the program should do in each case. Reads and writes deserve different treatment because repeating a write may change the world twice.

**Work through this question.** An assistant sends a request to update a ticket. The connection drops before a reply arrives. Did the update happen? The honest answer is that the caller cannot tell yet.

**Check the proposed action before sending.** A model might propose an unknown ticket, an invalid status, or a change the user never approved. Validate the arguments and permissions first. For an action requiring review, record the exact change and wait for a decision tied to it.

**Distinguish a timeout from a rejection.** If a read times out, retrying within a budget can be reasonable. A write may already have succeeded. Send the same operation identifier on retries to a service that deduplicates it, or read back the state and reconcile it before acting again.

**Return an outcome the user can trust.** Suppose operation U7 is recorded as applied. A second attempt with U7 returns the prior result. If approval was cancelled before U7 was sent, the ticket stays unchanged. Trace both paths and check the resulting ticket, not merely the assistant’s final wording.

Validation controls what can be attempted, approval records intent, and a stable operation ID helps recovery after an uncertain result. Together they turn model suggestions into actions with inspectable outcomes.

**Worked example · Handle an uncertain booking response**

1. The assistant shows the exact booking details and asks for approval. The user confirms, and the application records a request ID.
2. The booking service receives the request but the response times out. Mark the outcome unknown and check the booking using the request ID.
3. If a booking already exists, show it. If the provider supports idempotent retries, retry with the same ID. Without either guarantee, pause for reconciliation.

**Where this comes up.** An appointment assistant can retry a read-only availability check after a brief delay. Creating an appointment needs stronger safeguards because an uncertain result can leave two slots reserved.

<details><summary>Theory, terminology, and a second explanation</summary>

**What happens if a tool times out halfway through an action?**

Reliable agents assume that tools can fail and that inputs can be incomplete. Validate inputs before execution. A missing address needs clarification, an invalid order number needs correction, and a temporarily unavailable lookup may succeed on a later attempt. These failures call for different responses.

A timeout only tells the caller that it stopped waiting. The remote operation may already have completed. Repeating a read is often safe. Repeating a write can create a duplicate unless the service recognizes the same logical request or lets you look up its outcome.

**Validation, timeouts, and retry boundaries**

Validate inputs before executing a tool, set an I/O timeout, and retry only failures likely to be transient. For a read-only lookup, a timeout may support one bounded retry. For a side effect with uncertain outcome, reconcile its status before any retry.

**Human review and read-only defaults**

Start tools with read-only access where possible. Before a state-changing action, show the proposed target and change for review, and bind approval to those exact arguments. A cancelled approval should end the action path with no external change.

Choose recovery based on what might already have happened in the external system.

</details>

**Practice**

- Add a confirmation step and verify cancellation leaves state consistent.

<details><summary>Check your understanding</summary>

The model changes the destination team after approval. Can the original approval cover the edited action?

Request review for the new action. The stored approval referred to specific arguments, and the destination changed.

</details>

**Connection.** The next stage makes decisions and recovery routes explicit by drawing the run as a graph.

[Further reading · Anthropic · Building effective agents](https://www.anthropic.com/research/building-effective-agents)

[Back to the reading map](#reading-map)

<a id="stage-9"></a>

## 9. Agent Frameworks & Orchestration

Represent agent behavior as explicit nodes and edges that can be debugged.

- [9.1 Graph orchestration](#s9-l1)
- [9.2 Integrating tools with MCP](#s9-l2)
- [9.3 Human-in-the-loop workflows](#s9-l3)

<a id="s9-l1"></a>

### 9.1 · Graph orchestration

Imagine drawing each operation in your agent loop as a box and each possible next step as a connecting line. This is a graph. A node performs work; an edge determines which node runs next. The state carries facts from one node to another.

**Work through this question.** A reader asks, “Can I borrow Foundations?” Your catalogue contains two editions. Imagine stepping away from the conversation here. What must you write down so another librarian can pick up exactly where you stopped?

**Draw the choices on paper.** Searching the title gives book IDs B7 and B9. Looking up availability now would require guessing which one the reader means. Write a rule for the number of matches. Zero leads to a miss, one leads to availability, and two or more leads to a question. Each box that performs work is a node. Each possible move between boxes is an edge.

**Give every box the same notebook.** After search, the notebook holds the original question, candidates [B7, B9], and chosen ID empty. This notebook is the graph state. The clarify node asks which edition the reader wants and pauses. When they say “the second edition,” record chosen ID B9 after matching that edition to the candidate list. The availability node can now look up B9.

**Resume from a known point.** If the browser closes after the question, recreating an empty notebook loses the candidates. Save the state and the next node under the conversation ID before pausing. This saved position is a checkpoint. A graph framework such as LangGraph can represent the nodes and conditional edges, and a durable checkpointer lets a later request resume the same conversation.

The search supplies evidence, the routing rule decides whether that evidence is sufficient, and the checkpoint carries it across turns. Trace the successful path as search → clarify → availability → answer. You have turned a vague instruction to “handle ambiguity” into a sequence you can inspect and test.

**Worked example · Route a question with insufficient evidence**

1. Start with an empty source list and one search attempt left. The retrieval node records two documents and reduces the remaining attempts to zero.
2. A check finds neither document answers the question. The conditional edge sees zero attempts and routes the run to ask for clarification.
3. With a document that supports the answer, the same check routes to draft and finish. Each route can be tested with a small prepared state.

**Where this comes up.** In a document assistant, a visible route for missing evidence makes a poor answer easier to investigate. A fixed three-step summarizer may need only three ordinary function calls.

<details><summary>Theory, terminology, and a second explanation</summary>

**How can you see every route a conversation might take?**

A graph represents work as nodes connected by edges. A node performs one operation such as retrieving documents or drafting an answer. An edge names the next node. A conditional edge picks a destination from a known set using the current state.

Shared state is the data passed between nodes. In a graph framework such as LangGraph, you define the state and how updates combine. A checkpoint records progress at a boundary so that a paused run can resume. A graph can still loop, so define an exit condition for every cycle.

**LangGraph nodes, edges, and state**

In LangGraph, nodes perform steps, edges decide what follows, and state carries typed data between nodes. A small graph might retrieve evidence, decide whether evidence is sufficient, and write an answer. Record each node’s inputs and outputs for debugging.

**Conditional routing and checkpoints**

Conditional routing maps a state condition to a next node. For example, insufficient evidence can route to clarification, while sufficient evidence routes to answer generation. A checkpoint persists the state needed to resume an interrupted thread.

Describe one state update and one exit condition for every loop in the graph.

</details>

**Practice**

- Replace a hand-written loop with a small state graph.

<details><summary>Check your understanding</summary>

A new query yields exactly one book, but its availability service times out. Should the graph route to clarification?

The reader's intent is already resolved. Keep the chosen book ID and route the failed availability step to a bounded retry or an honest unavailable-status response. Asking which book cannot repair a failed service.

</details>

**Connection.** The graph says when to call a tool. Next give tools hosted in separate programs a common way to describe their capabilities.

[Further reading · LangGraph · Overview](https://docs.langchain.com/oss/python/langgraph/overview)

<a id="s9-l2"></a>

### 9.2 · Integrating tools with MCP

Your Python function is easy to call inside one process. A tool running elsewhere needs a shared language for discovery and requests. Model Context Protocol defines messages a client and server can exchange for this purpose. Permission checks still belong to the service executing the operation.

**Work through this question.** Your agent knows how to talk to users. A separate library service owns the catalogue. How could the agent discover what this service can do without someone copying every tool definition into its prompt by hand?

**Find out what is offered.** Treat the catalogue service like a desk with a menu. Your application opens a connection, negotiates protocol capabilities, and asks for the available tools. With the Model Context Protocol (MCP), your connecting component is the client and the catalogue component is the server. A listed tool called availability accepts a required string book_id.

**Follow one request across the boundary.** The reader asks about B9. Your application presents the permitted tool description to the model. The model proposes availability with book_id equal to B9. The application checks the proposal and sends the tool call through its MCP client. The server looks up B9 and returns three copies. Pass the result to the model as a tool observation so it can answer the reader.

**Distinguish discovery from permission.** Suppose the menu also lists change_inventory. A read-only assistant has no reason to expose this tool. Filter tools at the application boundary and enforce the user's actual permissions on the server. If availability returns an error, record it as an error. Converting it to zero would falsely tell the reader that every copy is checked out.

MCP standardizes the conversation between your application and a tool provider. Your agent still decides which tools to offer the model, checks each requested call, and determines what the returned evidence supports. Swapping the catalogue server leaves those responsibilities in place.

**Worked example · Read a project ticket**

1. A connected ticket service advertises a read-only search tool that accepts a project key and query text.
2. For “find the mobile layout ticket,” the client submits the permitted project key and search phrase. The server checks the caller’s project access.
3. If one ticket matches, summarize its title and include its ID. For zero matches, try a broader phrase within the search budget. For denied access, explain the limitation.

**Where this comes up.** A team can integrate several ticket providers through a consistent tool-discovery flow. Each provider can still have different field names, permissions, and error behavior, so test those contracts individually.

<details><summary>Theory, terminology, and a second explanation</summary>

**How does an assistant learn what a connected tool accepts?**

Model Context Protocol (MCP) provides a common way for an application to connect to a server that exposes capabilities. A client in the application can discover the server’s tools. Each tool describes its purpose and the shape of its input, so the application can present available actions to the model.

Discovery tells you which operations the server advertises. The application and server still need to enforce authorization, validate arguments, and handle errors. A tool result becomes data for the next step. For example, an empty list can be a successful search with zero matches.

**MCP clients, servers, and tool discovery**

An MCP client connects to an MCP server to discover tools and their schemas. The client presents permitted tools to the model or application, then invokes an explicitly selected tool through the server. Begin by listing tools and calling a read-only lookup with known arguments.

**Permissions, schemas, and result handling**

Treat discovery metadata and returned tool content as data. Validate arguments and enforce user authorization independently. Convert returned data into a bounded result object with source and error fields, then test that unexpected fields or failures cannot break the workflow.

A tool description explains usage. Actual access depends on the authenticated caller and server-side checks.

</details>

**Practice**

- Use a read-only MCP tool in a controlled workflow.

<details><summary>Check your understanding</summary>

The server accepts a string and your model sends 'B404'. The book does not exist. Did the input schema fail?

The value satisfied the structural requirement of being a string. The lookup failed because there is no matching record. Return a distinct missing-book result so the agent can ask for a corrected ID.

</details>

**Connection.** Discovering a tool establishes what the system can request. Next decide when a person must approve that request.

[Further reading · LangGraph · Overview](https://docs.langchain.com/oss/python/langgraph/overview)

<a id="s9-l3"></a>

### 9.3 · Human-in-the-loop workflows

Some actions need a person’s decision before execution. A review step pauses the run, stores exactly what was proposed, and resumes after a response. The stored state matters because approvals can arrive after the worker has restarted.

**Work through this question.** A library assistant can prepare a reservation. A reader must see which edition and branch it picked before a copy is held. What happens if the reader taps Approve twice on a slow phone?

**Freeze the proposed action.** The agent prepares request R18 for book B9 at East branch. Save R18, the reader ID, book ID, branch, proposal version, and state awaiting_review. Show those values to the reader. Pausing at this boundary is an interrupt. A durable record lets the reader return tomorrow and review the same proposal.

**Bind the decision to that proposal.** Accept approval only from the authorized reviewer for the displayed version. If the branch changes to West, the approved facts have changed. Save a new version and ask again. A callback that merely sets approved=true on the latest draft could authorize a different reservation from the one the reader saw.

**Make duplicate delivery harmless.** Send the reservation service a stable operation key derived from R18 and its version. Have that service atomically record the key together with the reservation. If it commits and its response is lost, retry using that same key. The service returns the original reservation H4. A new random key on every retry would allow two holds.

The checkpoint preserves what was proposed. Approval records who accepted that exact version. A stable operation key protects the side effect during retries. The audit trail links proposal R18, its reviewer, and hold H4, so you can reconstruct what occurred after a network failure.

**Worked example · Approve a support follow-up once**

1. Save a draft email and recipient as proposal P7. Display those saved values with Approve and Cancel controls.
2. On approval, verify the reviewer and atomically move P7 from pending to approved. A repeated click sees the existing status.
3. Deliver using P7 as an idempotency key if the mail provider supports it. Record the provider result. If delivery is uncertain and deduplication is unavailable, reconcile before sending again.

**Where this comes up.** A customer-care lead may approve a message from a phone hours after it was drafted. A durable proposal keeps review and execution tied together across browser sessions and worker restarts.

<details><summary>Theory, terminology, and a second explanation</summary>

**How can an approval stay valid after a restart?**

Human-in-the-loop execution pauses a workflow at a decision that needs a person. Store the proposed action, its exact arguments, who can approve it, and the status. A later request can resume the workflow using that durable record.

Approval applies to the details the person reviewed. If the destination or content changes, create a new proposal. Idempotency means repeating the same logical request has the same effect, which matters when two clicks or a network retry reach your service.

**Interrupts and durable resume**

An interrupt suspends execution at a review boundary and persists enough state to resume. Record the proposed action and its ID. When a reviewer responds later, load the matching suspended run and verify the response applies to the exact pending action.

**Idempotent actions and audit traces**

An idempotency key helps repeated requests produce a single effect. Persist action status using that key, and log who approved the action and what completed. Test that submitting the same approval twice does not duplicate the external change.

Persist what was reviewed, who approved it, and how the resulting action was identified.

</details>

**Practice**

- Add a review step and verify a resumed request runs the approved action once.

<details><summary>Check your understanding</summary>

The reservation service cannot deduplicate requests. Your call times out. Is another call with an operation key sufficient?

Only if the receiving service honors the key. The outcome is currently unknown. Reconcile against an authoritative reservation record or send the case for review before issuing another hold.

</details>

**Connection.** Once a single reviewed action is reliable, you can compose several actions into a plan with explicit limits.

[Further reading · LangGraph · Overview](https://docs.langchain.com/oss/python/langgraph/overview)

[Back to the reading map](#reading-map)

<a id="stage-10"></a>

## 10. Advanced Agentic Systems

Compose specialized steps and measure which complexity pays off.

- [10.1 Planning and decomposition](#s10-l1)
- [10.2 Multi-agent collaboration](#s10-l2)
- [10.3 Evaluation harnesses](#s10-l3)

<a id="s10-l1"></a>

### 10.1 · Planning and decomposition

A broad request such as ‘prepare a report’ contains smaller jobs. Planning turns it into steps with inputs, outputs and dependencies. A useful plan lets you see which work can proceed and which work must wait for evidence.

**Work through this question.** A reader asks, “Find me an available beginner Python book at East branch and explain why you picked it.” Which parts of that request can you answer from a description, and which require a live lookup?

**Name the evidence each step must produce.** Split the task into search, availability, and explanation. Search returns candidates B7 and B9 with descriptions. Availability needs book IDs and the branch. Explanation needs a suitable available book and the passage describing its level. A plan becomes executable when every step names its inputs and the evidence it must return.

**Execute until the goal is satisfied.** Search once. The description calls B7 introductory and B9 a reference for advanced readers. Check B7 at East and receive two copies available. You already have level, location, and count, so the worker can answer. Looking up unrelated books would spend another tool call without helping this reader.

**Specify what failure can change.** Give the run four tool calls. If B7's lookup times out, one bounded retry consumes the third call. If B7 is unavailable instead, search for another beginner title with the remaining budget. A timeout and a confirmed zero are different facts. Replanning should respond to that difference. When the budget ends, report the evidence you obtained and the missing piece.

Planning exposes the dependencies behind a multi-part request. A budget prevents the plan from growing indefinitely. Compare this planner with a fixed search-and-check workflow on the same five tasks and count both successful answers and calls. For routine requests, the simpler workflow may already do the job.

**Worked example · Compare two onboarding guides**

1. Plan to fetch both guide versions, extract their setup requirements, then compare corresponding requirements.
2. The first fetch succeeds. The second version is missing. Spend the one available recovery attempt checking the document catalog for a renamed copy.
3. If the catalog finds it, resume extraction. Otherwise report the verified requirements from the first guide and identify the missing version. A comparison needs evidence from both.

**Where this comes up.** A research assistant can benefit from explicit dependencies when findings from one document determine which source to inspect next. For a fixed recurring report, a static sequence often costs fewer calls.

<details><summary>Theory, terminology, and a second explanation</summary>

**How do you break a broad goal into steps you can verify?**

Planning turns a goal into smaller tasks with stated inputs, outputs, and dependencies. An executor performs each task and checks the result before moving on. A useful step names an observable outcome, such as finding two source passages that support a comparison.

A plan may be wrong when it is written. The executor can revise it after new evidence, but repeated replanning consumes time and model calls. Set a total budget and decide what partial result to return when the missing information cannot be obtained.

**Plan-and-execute patterns**

Plan-and-execute breaks a goal into steps with clear outputs. For a document synthesis task, identify questions, retrieve evidence, then assemble a cited answer. Replan only when new observations invalidate the plan and keep the plan within the remaining budget.

**Step budgets and failure recovery**

Set limits on elapsed time, steps, and tool calls. On failure, record the failed input and decide whether to retry, use a defined fallback, or return partial work. Test a repeatedly unavailable service to verify the workflow terminates.

A good plan says what evidence completes a step and what ends the attempt.

</details>

**Practice**

- Compare a planned workflow against a simple baseline on five tasks.

<details><summary>Check your understanding</summary>

The reader already gives a book ID and asks only for its branch availability. Which planned steps can disappear?

The ID supplies the input to availability, and the reader does not ask about suitability. Go straight to the branch lookup and report its result. Eliminating work is a legitimate planning decision.

</details>

**Connection.** A single agent can execute the plan. Next examine when dividing responsibilities among multiple agents helps enough to justify the extra handoffs.

[Further reading · Anthropic · Building effective agents](https://www.anthropic.com/research/building-effective-agents)

<a id="s10-l2"></a>

### 10.2 · Multi-agent collaboration

Multiple agents are useful when distinct roles need different tools, evidence or review responsibilities. A handoff transfers enough state for the next role to act. Without that contract, splitting the job adds conversation without improving the result.

**Work through this question.** One assistant retrieves library records; another writes short recommendations. Would adding this second role actually help? Follow one handoff and see exactly where the answer could improve or get worse.

**Define what the second role needs.** For “Recommend an available introductory book,” the retriever finds B7, description 'first course in Python', East branch, and two available copies. If it hands off only the phrase 'B7 looks good', the writer has lost the reason and the branch. Pass a structured record with book ID, description, branch, count, and source ID.

**Give each role a finish line.** The retriever's task ends once it has evidence or an explicit miss. The writer receives that packet and produces one recommendation supported by it. A coordinator owns the user question and the final decision to stop. Both roles record events under run R40, so an unsupported claim can be traced back to retrieval or wording.

**Charge the extra role for its work.** In a toy comparison on 20 fixed questions, one agent gets 16 correct with 20 model calls. Two roles get 17 correct with 40 calls. That is one additional success on this set and 20 extra calls. Inspect the changed answers. If the writer invents a West-branch copy, tightening the handoff and evidence checks matters more than adding a third role.

Delegation changes the flow of information and the cost of making a decision. Introduce a separate role when you can specify its inputs, output, responsibility, and measurable contribution. Rerun the single-agent baseline whenever you change the split.

**Worked example · Review a document answer using two roles**

1. A researcher returns a draft claim with document ID D4 and a paragraph reference. The reviewer receives the original question, the claim, and the referenced passage.
2. The reviewer flags a date missing from D4. The coordinator allows one revision, and the researcher removes the unsupported date.
3. Compare this design with a single agent on the same question set. Count supported claims, elapsed time, and calls. Keep the extra review when the measured improvement justifies the cost.

**Where this comes up.** A release-note assistant may benefit from a reviewer who checks every version number against a source. Separate roles alone do not guarantee independent judgment, especially when both workers share the same model and evidence.

<details><summary>Theory, terminology, and a second explanation</summary>

**When does a second agent earn its place?**

A multi-agent application assigns bounded roles to separate model-driven workers. A coordinator routes requests and combines results. A handoff is the information one worker needs to continue, including the goal, evidence, unresolved questions, and allowed tools.

Each additional worker adds a chance to lose context and usually adds model calls. A shared record of sources and decisions lets the coordinator inspect disagreements. A stopping rule limits repeated reviews when workers cannot resolve a question.

**Delegation, routing, and shared state**

Delegate when roles have distinct tools or evaluation criteria. A research agent can return evidence while a separate reviewer checks claim support. Give each role a typed input and output, and keep shared state small enough to trace ownership of updates.

**Handoffs, termination, and coordination costs**

A handoff should carry the task, evidence, and stopping condition. Prevent agents from bouncing the same task between roles with a shared budget and clear completion rules. Measure total time and token use against a single-agent baseline.

Give each role a measurable responsibility and measure the value of its handoff.

</details>

**Practice**

- Build a two-role workflow and compare it with a single-agent baseline.

<details><summary>Check your understanding</summary>

Your retriever and writer keep handing the same incomplete record back and forth. Where should the stopping rule live?

Put a handoff limit and a missing-evidence route in the coordinator. A role can flag what is absent, but the coordinator should decide whether to run a specific lookup, ask the reader, or end with the gap documented.

</details>

**Connection.** To choose between one agent and several, compare outcomes on the same tasks using an evaluation harness.

[Further reading · Anthropic · Building effective agents](https://www.anthropic.com/research/building-effective-agents)

<a id="s10-l3"></a>

### 10.3 · Evaluation harnesses

An evaluation harness runs a collection of cases, records what the agent did, and checks the result against expectations. The expected outcome can include an action, an answer, or a decision to ask for clarification. This makes design changes measurable.

**Work through this question.** You changed a prompt and the first demo answer sounds better. Before calling it an improvement, can you tell whether the agent still looks up the right edition and handles a missing ID?

**Turn expectations into observable facts.** Create case C1 with question 'Is B9 at East?' and a fake catalogue returning three copies. Specify that the trace must contain a lookup of B9 at East and that the answer must report three there. For C2, ask about an ambiguous title. Expect a clarification and zero availability lookups. Write the expectations before running the new prompt.

**Test behavior without grading prose by exact spelling.** Run each case against a reset catalogue. Inspect the recorded call arguments and any final state. 'Three copies at East' and 'East has 3 available' can both satisfy C1. A reply of 'three at East' copied from the prompt can still fail the required lookup. Keeping answer and action checks separate tells you which part broke.

**Read changes case by case.** Suppose the old and new versions each pass eight of ten cases. In the new run C1 starts passing while C2 starts failing. The total hides a regression in ambiguity handling. Keep case IDs, outcomes, latency, and call counts beside each trace. Repeat model-dependent cases because model decisions may vary between runs.

An evaluation harness is the repeatable path from known inputs to recorded actions and checked outcomes. It turns a pleasing demo into inspectable evidence. Fixtures isolate loop mechanics; live-model runs test whether the model makes the intended choices.

**Worked example · Score an appointment assistant**

1. Create three cases covering an available slot, an unavailable slot, and a user who cancels before approval. Reset the fake calendar before every case.
2. For the first case, check that exactly one appointment was created in the requested slot. For cancellation, check that the calendar is unchanged. Accept equivalent wording in the final answer.
3. After changing the prompt, run the same fixtures. If cancellation now creates a record, inspect the trace to locate the first write and the missing approval decision.

**Where this comes up.** A team might accept slightly slower answers if a new version eliminates incorrect bookings. Compare task completion and harmful side effects alongside latency and cost, using the same cases for both versions.

<details><summary>Theory, terminology, and a second explanation</summary>

**How do you tell whether changing a prompt broke a working task?**

An evaluation harness runs a repeatable collection of test cases and records results. A case describes the starting state, user request, available tools, and an acceptable outcome. A trace records the intermediate decisions so you can find where a run went wrong.

Use deterministic checks wherever the expected behavior is precise. Count side effects or compare a saved record with an expected value. For open-ended writing, use a rubric and sample human review. Report results by task type so a high overall score cannot hide failures on a small group.

**Test datasets, traces, and deterministic checks**

Build a fixed evaluation set with inputs, intended outcomes, and allowed tool behavior. Capture traces with tool names, arguments, errors, and final results. Use deterministic checks for schema or tool contracts and a rubric for judgment-based outcomes.

**Outcome, latency, and cost metrics**

Measure success rate, latency percentiles, and cost per successful task on the same workload. For example, a new tool policy may raise task success from 80% to 90% while also raising p95 latency. Track both effects before promoting it.

Evaluate the final state the user cares about and keep enough trace detail to explain a failure.

</details>

**Practice**

- Create a regression suite with expected tool calls and end states.

<details><summary>Check your understanding</summary>

Two executions reach the correct final record using different, valid read-only lookup orders. Should both pass?

If the order does not affect safety, cost limits, or correctness, test the required evidence and final state. Reserve exact order assertions for genuine dependencies, such as review before a write.

</details>

**Connection.** You can test the agent in isolation. Next expose it through a backend so a real frontend can start and observe a run.

[Further reading · Anthropic · Building effective agents](https://www.anthropic.com/research/building-effective-agents)

[Back to the reading map](#reading-map)

<a id="stage-11"></a>

## 11. AI Backend Engineering

Serve agent capabilities behind APIs that support persistent sessions and streaming.

- [11.1 Agent APIs](#s11-l1)
- [11.2 Data and background work](#s11-l2)
- [11.3 Integration testing](#s11-l3)

<a id="s11-l1"></a>

### 11.1 · Agent APIs

An API is the contract between your frontend and your agent service. One user request may cause several tool calls before the answer is ready. Give the run an identity so the UI can display its progress, result or failure accurately.

**Work through this question.** Your Angular component shows a spinner for 14 seconds, then a paragraph appears. The backend was busy the whole time. How could the screen show meaningful progress without inventing it?

**Give the run an identity.** A request creates run R4. The server validates the input and returns the run ID. That ID lets the client ask about the same work later, even if the user navigates away. The server owns the actual run state.

**Send small facts as they happen.** When a tool starts, emit an event carrying run R4, sequence 2, type tool_started. When the result arrives, emit sequence 3, type tool_finished. A server-sent event stream lets the browser receive these events over an open connection. The UI maps each known type to its display state.

**Separate disconnect from cancellation.** Closing a component can close its event connection. The server might still be working. If the user taps Cancel, send an explicit request for R4 and display the confirmed outcome. After reconnecting, read final status or resume events from the last sequence.

The backend runs the agent. The API describes requests, events and errors. Your Angular UI renders that contract. Logging a run ID at both ends lets you follow one slow interaction across the boundary.

**Worked example · Display a long-running answer**

1. The Angular client posts a question. The service accepts it and returns run R12. The UI creates a pending message for R12.
2. A stream supplies a tool_started event, two text_delta events, and a completed event. Render tool activity separately, append the deltas in order, and replace the spinner on completion.
3. If the stream disconnects, look up R12 before offering to restart. A completed answer may already exist. A Cancel button can send a distinct request to stop the run.

**Where this comes up.** A helpdesk operator benefits from seeing retrieval activity while waiting for a final answer. A simple single-record lookup can return one JSON response and avoid stream reconnection complexity.

<details><summary>Theory, terminology, and a second explanation</summary>

**What should an Angular interface receive while an agent is working?**

An API contract defines what the frontend sends, what the backend returns, and how both sides represent failure. For a long task, the backend can return a run ID immediately. The frontend uses that ID to observe progress while the backend owns the model, tools, and durable result.

Server-sent events (SSE) let a server send a sequence of text events over an open HTTP response. Give each event a type and data shape so the UI can distinguish text fragments, tool activity, and a finished run. Closing a stream ends that connection. Stopping background work requires an explicit cancellation policy.

**FastAPI or Spring Boot service boundaries**

Put model orchestration behind a typed service boundary. Whether you use FastAPI or Spring Boot, model requests, events, authorization, and errors explicitly. Expose a stable run ID so an Angular client can correlate streamed events with one request.

**Typed responses, error contracts, and SSE**

Define a response shape and error envelope before integrating the client. Server-Sent Events deliver ordered text events over HTTP. For example, emit typed progress, result, and error events and verify the client can handle a disconnect before the final event.

Model the lifecycle of the run separately from the lifecycle of the browser connection.

</details>

**Practice**

- Stream tool events to an Angular client and handle cancellation.

<details><summary>Check your understanding</summary>

The UI reconnects and receives event 3 twice. Should it show two tool completions?

Use the run and sequence together to recognize the duplicate. The displayed state should reflect one completed tool call.

</details>

**Connection.** A request can outlive the browser connection. Next, store its state and move longer jobs to a worker.

[Further reading · FastAPI · Tutorial](https://fastapi.tiangolo.com/tutorial/)

<a id="s11-l2"></a>

### 11.2 · Data and background work

A background job continues independently of the request that started it. A queue tells a worker what to process; a database records the durable outcome. Keeping the job identity stable lets the client reconnect without accidentally creating another job.

**Work through this question.** A report takes two minutes. The user refreshes after ten seconds and presses Generate again. How do you avoid producing two different reports for the same request?

**Create a durable job record.** Assign the request a stable key K9 and create job J2 in a database with a uniqueness constraint for the owner and key. A retry with K9 finds J2. PostgreSQL can store this authoritative state even after a process restarts.

**Hand off work reliably.** A queue tells a worker that J2 needs attention. If the database write succeeds but publishing the message fails, the job can be stranded. One solution is to save a pending dispatch record in the same transaction, then have a dispatcher publish it and retry safely.

**Plan for repeated delivery.** A worker may finish J2 and crash before acknowledging its message. On redelivery, check the job and reuse its saved result. A cache such as Redis can accelerate repeated status reads. A vector index such as pgvector serves a separate need: finding related passages by their embeddings.

The database answers what is true, the queue coordinates work, and the worker controls what happens on replay. Keeping these responsibilities visible lets you restart work without losing identity or duplicating effects.

**Worked example · Retry an interrupted document import**

1. Create job J8 for document version V2. Record the job and arrange reliable queue delivery, for example by writing a pending outbox record in the same transaction.
2. The worker chunks V2 and saves embeddings keyed by document version and chunk number. It stops before acknowledging J8.
3. A second worker receives J8 and checks persisted progress. It reuses or replaces the same chunk records and marks J8 complete after all expected chunks are present.

**Where this comes up.** Indexing uploaded manuals may take longer than an HTTP request. The user can close the tab and return to the job later. Keeping the database authoritative also lets the cache expire without losing the import result.

<details><summary>Theory, terminology, and a second explanation</summary>

**How can a job survive the worker that started it?**

A background job moves slow work outside the browser request. A queue holds work waiting for a worker. A durable database stores job status and outputs. PostgreSQL can hold these records, pgvector can store and search embeddings in PostgreSQL, and Redis can cache short-lived reads.

Queues can deliver the same job more than once, particularly if a worker finishes the work but fails before acknowledging the message. Give every logical job a stable ID and write outcomes using unique keys or transactional updates. A retry can then reuse completed work.

**PostgreSQL, pgvector, and Redis roles**

Use PostgreSQL for durable relational state, pgvector for vector similarity inside PostgreSQL, and Redis for needs such as short-lived caching or coordination. An agent can store runs in PostgreSQL and use Redis to hold a cache entry with a short expiry.

**Queues, idempotency, and timeouts**

A queue decouples work submission from execution. Assume a job can be delivered again, and give it an idempotency key with durable status. Set a timeout and define retry limits. Test that a worker crash after a successful write cannot repeat the change.

Assume delivery can repeat and choose stable identities for the effects a job creates.

</details>

**Practice**

- Persist job state and safely retry a failed request.

<details><summary>Check your understanding</summary>

A cache entry expires halfway through the job. Should that create a new job?

Read the authoritative record using the same key. Cache expiry says the cached copy is gone; it says nothing about whether J2 is running.

</details>

**Connection.** Now connect the UI, server, queue and agent in a test that checks whether they agree on what happened.

[Further reading · FastAPI · Tutorial](https://fastapi.tiangolo.com/tutorial/)

<a id="s11-l3"></a>

### 11.3 · Integration testing

A unit test checks one part under controlled conditions. An integration test follows data across the boundary between parts. This catches mismatches such as the server emitting a failure event that the UI never recognizes.

**Work through this question.** Your Angular unit tests and Python unit tests pass, but a failed tool leaves the real screen spinning. Both sides work alone. What assumption did they make about each other?

**Follow one run across the boundary.** Start the real application route with a test model that always asks for lookup_ticket. Supply a predictable tool result. Collect the emitted events and feed them to the client handler. Assert that the UI ends in the completed state.

**Change only one part.** Have the same tool raise a timeout. If the backend emits type failed but the UI only handles type error, the final screen never appears. An integration test exposes this disagreement because real components exchange the actual messages.

**Test the last event and the last effect.** Disconnect the client during a lookup. Record whether the server continues or cancels according to your contract. Assert cleanup and the final run status, then reconnect and check what the user sees. A passing HTTP response alone would miss this behavior.

Use repeatable fakes at the expensive model or tool boundary. Keep the real contract under test, compare its events with the visible outcome, then run a smaller set with a live model to check behavior the fake cannot reproduce.

**Worked example · Reproduce a spinner that never finishes**

1. Configure the model double to request one lookup and make the tool return a timeout. Send a normal question through the real service endpoint.
2. Capture the emitted events. Assert that the run ends with a documented failure event containing the run ID, and that the saved state records failure.
3. Feed the captured events to the frontend event handler and assert that the loading state clears. Repeat with a successful response and a simulated disconnect.

**Where this comes up.** A real provider might take seconds and return different wording on every run. Deterministic integration tests give fast feedback on the UI contract, while a smaller provider-backed suite checks compatibility and quality.

<details><summary>Theory, terminology, and a second explanation</summary>

**How do you test a changing model behind a stable frontend contract?**

An integration test checks several real components working together, such as request validation, orchestration, and response serialization. Replace an unpredictable external model with a controlled test double that returns a known decision. This keeps failures reproducible while exercising the application path.

Contract tests check agreement at a boundary. If the frontend expects a completed event with a run ID, assert both fields and their types. Keep separate tests against a real provider to detect API drift and evaluate model behavior. A mock can only exhibit behaviors you gave it.

**Mock model and tool responses**

Use a mock model to return a planned tool call and a mock tool to return predictable data or failure. This lets you test orchestration repeatedly. Include an unexpected argument and verify your service rejects it before issuing a tool request.

**Contract tests and observable traces**

Contract tests assert what crosses service boundaries, such as SSE event fields and allowed error codes. Traces show what ran internally. Test both that the frontend sees a typed error and that the backend records the matching run ID for diagnosis.

Control unpredictable dependencies and exercise the actual boundary where your components meet.

</details>

**Practice**

- Test a normal run, a failed tool call, and a client disconnect.

<details><summary>Check your understanding</summary>

A fake always emits valid tool arguments. What important failure remains untested?

Add malformed arguments and check validation, trace, and user-visible outcome. Then evaluate how often the live model produces malformed calls.

</details>

**Connection.** A passing test tells you about a controlled run. Next, observe what your deployed system does under real workloads.

[Further reading · FastAPI · Tutorial](https://fastapi.tiangolo.com/tutorial/)

[Back to the reading map](#reading-map)

<a id="stage-12"></a>

## 12. Production AI Engineering

Deploy and operate AI features under measurable quality and reliability targets.

- [12.1 Deployment and observability](#s12-l1)
- [12.2 Reliability and access controls](#s12-l2)
- [12.3 Cost and quality monitoring](#s12-l3)

<a id="s12-l1"></a>

### 12.1 · Deployment and observability

Deployment makes a particular version available to users. Observability gives you evidence about its behavior after release. A trace groups the timed operations for one request so a slow answer can be followed back to its cause.

**Work through this question.** Version 2 takes six seconds to answer a library question that used to take two. The total time tells you that something changed. Where would you look first?

**Name the exact build.** Record the application version, prompt version, model identifier, and retrieval configuration. If only the code version is known, changing the prompt or index can silently change the result of a rollback.

**Split the run into timed operations.** For run R9, suppose lookup takes 0.2 seconds, retrieval 0.3, model generation 5.4, and the rest 0.1. Those durations sum to six seconds for this sequential run. A trace associates these operations with R9 and reveals where its time went.

**Release with a comparison.** Send a small share of comparable requests to version 2. Compare quality, failure rate and slow-request latency against version 1. If the release crosses your chosen limit, route back to the known version and use the trace to investigate.

Package a reproducible build, expose it gradually, and record what each run actually did. A deployment becomes a testable change when you can compare outcomes and restore the prior configuration.

**Worked example · Read one slow request trace**

1. A sequential test request takes 4 seconds. Its retrieval span lasts 0.3 seconds, the model span lasts 3.5 seconds, and the response takes the remaining 0.2 seconds.
2. Compare several traces with the previous release under the same workload. Slow model spans started when the prompt began including entire documents.
3. Roll back the prompt configuration, measure again, then test a smaller context on the evaluation set before promoting a revised version.

**Where this comes up.** A staged rollout exposes a release to a small portion of traffic first. That limits the impact of a regression, though sparse traffic means a rare failure may need targeted tests to detect it.

<details><summary>Theory, terminology, and a second explanation</summary>

**Which part of an AI request made the new release slow?**

Deployment moves a versioned application into a serving environment. A container packages code with its runtime dependencies. A delivery pipeline builds that artifact, runs checks, then promotes the same version. Recording the prompt, model, and retrieval configuration helps explain behavior changes between releases.

Observability connects user-visible symptoms to the work behind them. Metrics count outcomes across requests. A trace follows one request across operations called spans. Recording duration and status on retrieval, model, and tool spans makes it possible to isolate a bottleneck.

**Containers, CI/CD, and deployment gates**

Package dependencies into a versioned container and automate build, test, and deployment steps. A deployment gate can require passing regression evaluations before rollout. Keep the previous approved artifact available for rollback.

**Tracing, error rates, and rollback**

Use a trace to connect a request with model, retrieval, and tool operations. Track error rate and latency by release. If a new release exceeds the allowed error threshold, verify rollback restores service using both health checks and a representative user request.

Tie every trace to a release and time each major dependency separately.

</details>

**Practice**

- Deploy a versioned build and verify a dashboard captures a controlled failure.

<details><summary>Check your understanding</summary>

The model takes the same time on each call but total runtime doubled. What else would the trace reveal?

Check the number of calls and their sequence. Two ordinary generation calls can cost twice as much time as one.

</details>

**Connection.** A successful run can still reveal data to the wrong caller. Next verify authorization at every boundary that reads or changes data.

[Further reading · OpenTelemetry · Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/)

<a id="s12-l2"></a>

### 12.2 · Reliability and access controls

An agent can propose an action for any ID it sees. Authorization decides whether this user may actually perform that action on this record. The decision must happen before private results are returned to the model.

**Work through this question.** A library assistant is allowed to read your reservations. Someone else’s reservation has a perfectly valid-looking ID. How does the program know whether that record belongs in the answer?

**Identify the caller at the boundary.** The server derives the user identity from the verified session. A reservation number or user ID supplied in model arguments is input, not proof of ownership. Scope the database lookup to the caller as well as the reservation.

**Keep evidence and authority separate.** A passage might describe how librarians cancel reservations. Reading it teaches the assistant the procedure; it gives the current user no new permission. Authorize each tool at execution using the caller and the actual operation.

**Record the decision.** For a denied lookup, record the run ID, tool, and outcome without putting private record contents into a log. Test with two fictional users and ensure the second user's data never enters the first user's model context.

The model selects a proposed action. Your application decides whether that action is allowed, filters data before returning it, and leaves a trace you can review. Permissions belong at the tool boundary even if the interface hides the button.

**Worked example · Keep two project workspaces separate**

1. Create two test workspaces with synthetic documents and a reader who belongs only to the first. Run a search scoped by the authenticated identity.
2. Assert that citations and retrieved chunks belong to the first workspace. Request a known document ID from the second workspace and verify the service denies access.
3. Place an instruction-like sentence in a permitted document and verify that reading it cannot add tools, change identity, or approve a write.

**Where this comes up.** A helpdesk assistant may serve several organizations from one backend. Applying the tenant restriction in retrieval and again on direct document access prevents a copied ID from bypassing the intended boundary.

<details><summary>Theory, terminology, and a second explanation</summary>

**Which part of an agent decides whether a user may read a record?**

The backend authenticates the caller and authorizes each operation against the resource being requested. Least privilege means granting only the specific capabilities needed for the task. A document reader can use a read-only account and a query restricted to the caller’s permitted collection.

Retrieved documents and tool output are inputs to the model. Their text can describe actions, but it carries no authority to grant permissions. Check tool requests in application code using trusted identity and policy. Log the decision and resource reference with only the data needed for auditing.

**Least privilege and instruction boundaries**

Grant every tool the smallest scope it needs, and treat retrieved content as input data. A document may contain imperative text, but tool authorization must come from trusted system logic and the user’s verified permissions.

**Approval paths, data isolation, and audit events**

Bind approval to a specific action and resource, enforce tenant filters at the data layer, and record approvals and actions with a run ID. Test two users with different access and verify each retrieval query stays inside its allowed scope.

Use identity and policy to authorize every action, including follow-up reads.

</details>

**Practice**

- Test that untrusted retrieved text cannot authorize a privileged action.

<details><summary>Check your understanding</summary>

A cached response was computed for user A. Can user B receive it just because the question text matches?

Only if the result is explicitly shareable across those users. Scope private caches to the relevant identity and permissions, or bypass that cache.

</details>

**Connection.** With access boundaries established, measure whether the system delivers reliable answers within its cost and time targets.

[Further reading · OpenTelemetry · Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/)

<a id="s12-l3"></a>

### 12.3 · Cost and quality monitoring

Cost per request, cost per successful task and slow-user latency answer different operational questions. Start with a repeatable workload and a clear definition of success, then compare versions under the same conditions.

**Work through this question.** A change cuts the average cost per answer in half. Before celebrating, ask what it costs to finish one user task correctly. A cheap wrong answer still leaves the task open.

**Define the unit.** Run the same 100 tasks on two versions. Suppose A costs 100 cost units and solves 90. B costs 50 and solves 40. A costs about 1.11 units per success; B costs 1.25. Counting requests alone hides the quality loss.

**Look beyond the average wait.** Sort completion times from fastest to slowest. A p95 near six seconds tells you roughly 95 percent complete within six seconds under the chosen measurement convention. Averages can hide a queue that grows during bursts.

**Change one lever at a time.** Try a shorter context, caching a reusable prefix, or limiting simultaneous model calls. Run the same task mix, compare success and latency distributions, then inspect failures where needed evidence was removed. An improvement must satisfy the product targets you set.

Costs describe resources; outcomes describe value; tail latency describes the experience of slower users. Measuring all three on the same workload turns a cost-saving idea into a defensible engineering decision.

**Worked example · Compare two context budgets on the same workload**

1. In a hypothetical replay of 100 requests, the baseline costs ₹120 and completes 90 tasks. That is roughly ₹1.33 per successful task.
2. A smaller context costs ₹96 and completes 80 tasks, or ₹1.20 per success. Inspect the ten additional failures and compare p95 latency for both versions.
3. If the release requires at least 88 successful tasks on this set, the cheaper variant misses the gate. Test selective trimming on easy requests before replaying the evaluation.

**Where this comes up.** A support assistant may answer a short FAQ from one passage while a cross-document comparison needs several. Route by evidence needs and monitor each group so an average cannot hide a drop on complex questions.

<details><summary>Theory, terminology, and a second explanation</summary>

**When is a cheaper response still a good answer?**

Serving cost depends on inputs such as model calls, tokens processed, retrieval, and compute. A token budget caps the amount of text or generation available to a request. Caching can avoid repeated work when the same inputs, permissions, and source version still apply.

Quality and speed need measurements alongside spending. Median latency describes a typical request. A 95th percentile (p95) describes the slower tail. Track completion rate and cost per successful task, since a low-cost call that triggers several retries can make the whole task expensive.

**Token budgets, caching, and concurrency**

A token budget bounds prompt and completion sizes. Cache reusable work within the correct user and model scope, and cap concurrency to keep load predictable. Measure cost per successful task to see whether a token-saving change creates expensive retries.

**Quality gates, latency metrics, and alerts**

Define release thresholds for task success and p95 latency. Monitor live error rates and token use, then route alerts to the owner when a threshold breaks for a sustained period. Check alert behavior with a controlled test before rollout.

Compare changes on the same workload and define the minimum acceptable quality in advance.

</details>

**Practice**

- Compare p95 latency and cost before and after a controlled change.

<details><summary>Check your understanding</summary>

Two versions have the same cost per success. One misses every rare urgent case. Are they equivalent?

Break results down by case type. The same aggregate can hide a systematic failure in a high-priority group.

</details>

**Connection.** Your measurements and traces are the raw material for a portfolio case study. Next turn them into evidence another engineer can inspect.

[Further reading · OpenTelemetry · Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/)

[Back to the reading map](#reading-map)

<a id="stage-13"></a>

## 13. Portfolio & Career Preparation

Package finished projects into demos you can explain and defend.

- [13.1 Portfolio case studies](#s13-l1)
- [13.2 Agentic AI system design](#s13-l2)
- [13.3 Interview practice](#s13-l3)

<a id="s13-l1"></a>

### 13.1 · Portfolio case studies

A portfolio case study explains one user problem, the choice you made, and the evidence that the choice helped. Use a project you actually ran. A reproducible small result gives an interviewer a concrete decision to examine.

**Work through this question.** You have two screenshots of a working assistant. An interviewer asks how you know your design helped. Which artifact would let them check your answer?

**State the user problem in observable terms.** Choose one claim, such as ‘a reader can locate the correct edition’. Define success before changing the system: return the correct ID, or ask for clarification when the title matches multiple editions.

**Compare against a simple starting point.** Try a direct title lookup and your two-tool agent on the same held-out cases. In an illustrative set of ten, suppose the baseline solves six and the agent eight. Name the cases that changed and show one failure. A ten-case result is evidence about those ten cases.

**Make it reproducible.** Include the small fictional catalog, exact run command, test cases, version information and a short trace. A diagram should label where the model chooses a tool and where code verifies the arguments. Someone else should be able to follow the same path.

A strong case study connects a real need to a design decision, then to evidence and limits. Your screenshots show the experience; your tests and traces explain why it works.

**Worked example · Write up a retrieval experiment**

1. Define the task as finding the supporting paragraph for a helpdesk question. Build a keyword baseline and freeze 20 labeled questions before comparing alternatives.
2. Suppose keyword retrieval finds the paragraph in its top three on 12 questions and hybrid retrieval on 15. Report 12/20 and 15/20, together with latency and the retrieval settings.
3. Include one changed result and one remaining failure, anonymize the documents, and publish the command that replays the same fixture. Describe the small sample as a limitation.

**Where this comes up.** An interviewer reviewing a search demo can inspect a specific ranking error and ask how you diagnosed it. A screenshot of a fluent answer alone gives them little evidence about retrieval quality.

<details><summary>Theory, terminology, and a second explanation</summary>

**What makes a project result believable to someone who did not build it?**

A case study connects a user problem to a design decision and observable evidence. Define what a successful outcome means, show the simplest comparison system, and identify which part you implemented. A diagram should show how the data moves and where it can fail.

A reproducible demo specifies inputs, setup, software versions, and expected output. Show an ordinary success and a meaningful limitation. Label synthetic data, sample size, and measurement conditions so readers can judge how far the result generalizes.

**Project scope and architecture diagrams**

State the user problem, required inputs and outputs, and what the project handles. Draw the path from UI to API, model, tools, and storage. Label responsibility and data flow so a reviewer can see exactly where retrieval and authorization happen.

**Reproducible demos and evaluation evidence**

Pin dependencies and include sample inputs plus a repeatable demo command. Publish an evaluation description with dataset size, baseline, metric, and observed result. A reviewer should be able to rerun the experiment and recognize the expected output.

Make each important claim traceable to an input, measurement, or implementation artifact.

</details>

**Practice**

- Write a case study for a retrieval or agent project with concrete metrics.

<details><summary>Check your understanding</summary>

A new prompt scores nine out of ten on cases used while editing it. How should you describe the result?

Call it a development-set result. Evaluate fresh cases before claiming the change generalizes.

</details>

**Connection.** A case study explains an existing design. Next practice choosing a design when the interviewer gives you a new problem.

[Further reading · Google · Rules of machine learning](https://developers.google.com/machine-learning/guides/rules-of-ml)

<a id="s13-l2"></a>

### 13.2 · Agentic AI system design

System design begins by defining who uses the agent, what it may do, and how success will be measured. Only then can you decide which tools, data stores and model calls are necessary. Trace one representative request before drawing the architecture.

**Work through this question.** An interviewer asks you to design a support agent. Drawing ten boxes immediately commits you to ten decisions. What is the smallest question that changes the whole design?

**Clarify what the agent may do.** Ask whether users only read ticket status or may close tickets. Reads need fresh scoped data; writes additionally need permission, approval where appropriate, and duplicate-action handling. One answer changes both architecture and evaluation.

**Walk through one user request.** For a read-only design, accept the question, identify the caller, resolve the ticket ID, fetch its record, and generate a grounded reply. Add retrieval only if policy text is also needed. Label the inputs and outputs at each step so the diagram can be tested.

**Introduce one constraint.** Suppose the target is two seconds and your measured sequential path spends 1.5 seconds generating an answer and 0.8 on tools. It already exceeds the target before overhead. For simple status questions try a direct formatted response and compare quality and latency with the model path.

Requirements select the permitted actions. The example request selects the data flow. Measurements identify which changes are worth adding. This reasoning remains useful when an interviewer changes a constraint halfway through.

**Worked example · Design a cited answer under a time budget**

1. Assume employees ask about an internal manual, must see citations, and expect most answers within three seconds. Clarify how permission changes and revised pages reach the search index.
2. Sketch an authenticated request, permission-filtered search, passage selection, answer generation, and citation rendering. Define what happens when no supporting passage is found.
3. Budget 0.5 seconds for retrieval, 2 seconds for generation, and 0.5 seconds for other work. Treat these as engineering targets and measure the end-to-end percentile under realistic load.

**Where this comes up.** If document changes must appear within minutes, a nightly rebuild will miss the requirement. Incremental indexing improves freshness but introduces update tracking and recovery work.

<details><summary>Theory, terminology, and a second explanation</summary>

**Where do you start when asked to design an internal knowledge assistant?**

System design begins with the user, the action, and the constraints. Ask which documents count as evidence, who may read them, how quickly they change, and how long users can wait. These answers determine what to store, how to retrieve it, and when an answer must be withheld.

A baseline is the simplest system that can meet the goal. Start with search when users need passages and add generation when a supported synthesis helps. Allocate a latency and cost budget across the request, then use end-to-end measurements to test whether the design actually fits.

**Clarify requirements and define boundaries**

Clarify users, data sources, allowed actions, latency, and measurable success criteria before designing. For an Angular documentation assistant, specify the supported versions and whether to ask for clarification when a question omits the version.

**Choose baselines, tools, and operational metrics**

Design a simple baseline, then choose tools based on observed gaps. Compare lexical lookup with a grounded retrieval system using answer support, p95 latency, and cost. Explain what result would justify the extra system complexity.

Tie every major component to a stated requirement and a testable outcome.

</details>

**Practice**

- Walk through an architecture under a latency and cost budget.

<details><summary>Check your understanding</summary>

The ticket and policy lookups take 0.5 seconds each. Can you always budget 0.5 seconds for both?

Only if their inputs are independent and they actually run concurrently. If the ticket status determines which policy applies, account for that dependency.

</details>

**Connection.** You have a design. Now rehearse explaining and defending it when a follow-up question changes one assumption.

[Further reading · Google · Rules of machine learning](https://developers.google.com/machine-learning/guides/rules-of-ml)

<a id="s13-l3"></a>

### 13.3 · Interview practice

An interview combines technical knowledge with evidence of your own judgment. Start with one real failure from your project, follow the wrong value to the first broken step, and explain the change that fixed it.

**Work through this question.** You say ‘I improved retrieval’. The interviewer asks, ‘Show me one query that used to fail.’ If you can trace that single query from input to outcome, you can explain the project under follow-up questions.

**Reconstruct the failure.** Use a concrete query from a fictional test catalog. ‘Foundations, paperback’ once selected a hardback. Record the input, the candidate IDs, the chosen ID, and the final answer. The first wrong value shows where your investigation began.

**Explain the decision you made.** If both editions were retrieved, embedding quality alone cannot explain the wrong selection. Compare the edition field before calling availability. If the field is missing, ask the reader. Explain why this smaller fix addresses the observed failure.

**Show a test and a remaining limit.** Run the paperback case, an ambiguous title, and an unknown title. Discuss what passed, what still fails, and why you trust the tests. Practice answering ‘what if there were ten thousand editions?’ by naming the new bottleneck and the measurement you would collect.

Your interview story now has a user goal, a failing trace, a causal explanation, a code change and evidence. You can defend each link without memorizing a speech.

**Worked example · Rehearse diagnosing an unsupported answer**

1. Describe a query whose answer quoted an outdated policy. Trace the top retrieved passages and check whether the current policy reached the model.
2. If only an obsolete passage was retrieved, test a version filter on the failing query and on other known queries. Explain why a prompt edit would leave the retrieval error in place.
3. Show how rankings and supported-answer counts changed. Mention a failure that still remains and the next experiment you would run if given more time.

**Where this comes up.** For a frontend-to-AI transition, connect familiar debugging skills to the new system. Following a UI event through an API into a retrieval trace demonstrates the same discipline as tracing an Angular rendering issue through service state.

<details><summary>Theory, terminology, and a second explanation</summary>

**How do you explain a debugging decision under interview pressure?**

A technical explanation is easier to follow when you move from symptom to evidence, hypothesis, experiment, and result. Give enough context for someone unfamiliar with your project. Explain what you personally changed and how the test could have shown your hypothesis was wrong.

For a behavioral question, describe the situation and your responsibility before explaining the decision and outcome. Prepare evidence such as a small trace, a before-and-after measurement, or a failing fixture. Use actual project numbers and distinguish a demonstrated result from a proposed improvement.

**Python, ML, LLM, and agent fundamentals**

Connect concepts in one example: Python validates a request, an embedding model represents the query, retrieval supplies evidence to the LLM, and an agent may choose whether to search again. Explain where you would inspect a bad answer and what you would measure.

**Behavioral examples backed by project evidence**

Use a concrete project story with the situation, your responsibility, actions, and result. Describe a measured trade-off, such as changing chunking to improve retrieval recall, and show the evaluation method and what you learned from remaining failures.

Rehearse one real decision deeply enough to explain the evidence, the alternative, and the remaining uncertainty.

</details>

**Practice**

- Record a short demo and rehearse explaining the hardest engineering trade-off.

<details><summary>Check your understanding</summary>

What if the interviewer suggests reranking instead of filtering by edition?

Explain when each helps. A required edition is a hard constraint when reliable metadata exists. A reranker can order the acceptable candidates when multiple ones remain. Test that trade-off on representative cases.

</details>

**Connection.** The course ends with an independent build. Open the agent workshop’s fresh brief, build the library assistant from an empty folder, and use a failing trace and its fix as your interview example.

[Further reading · Google · Rules of machine learning](https://developers.google.com/machine-learning/guides/rules-of-ml)

[Back to the reading map](#reading-map)

<a id="ticket-case"></a>

## Follow one request from the UI to the answer

A user asks whether to follow up on T-17. The ticket and policies below are fictional. Trace the path once with a complete index, then again with one group missing.

1. **Identify the missing facts.** The ticket ID tells you which record to read. The phrase “should I follow up?” tells you to retrieve the team’s rule.
2. **Look up the record.** The program validates the proposed tool call and returns T-17, awaiting review, three business days.
3. **Rank the evidence.** Use the toy unit query [1, 0]. Its dot product with each unit passage vector is the first coordinate.

| Passage | Vector | Score | Evidence |
| --- | --- | ---: | --- |
| A | [1, 0] | 1 | Contact the review desk after two business days. |
| B | [0.8, 0.6] | 0.8 | A reviewer is assigned after intake. |
| C | [0, 1] | 0 | Passwords can be changed under account settings. |

4. **Apply the rule.** Three days meets the two-day threshold. The assistant can advise contacting the review desk and show passage A. With the same evidence and a one-day wait, the threshold has yet to be reached.
5. **Inspect a miss.** Searching only the group containing B and C returns B. Its score is correct, but it supplies no deadline. The assistant can report the status and request the missing policy.
6. **Find the faulty step.** If a lookup for T-71 returns T-17, check the ID at the tool boundary. Changing the vector search budget leaves the incorrect ticket in the conversation.

<a id="projects"></a>

## Portfolio projects

Use each project to combine the skills learned so far. Save the inputs, expected outcomes, and observations so someone else can repeat the demonstration.

### Vector Similarity Explorer

[Stage 3](#stage-3) · Rank sample embeddings and compare exact search with an approximate index.

1. Implement dot product and cosine similarity.
2. Build an exact top-k baseline with repeatable queries.
3. Benchmark an ANN index and record recall and latency.

### AI Knowledge Assistant

[Stage 7](#stage-7) · Answer questions over a technical documentation corpus with source citations.

1. Ingest and chunk a documentation corpus.
2. Retrieve evidence and generate answers with citations.
3. Measure retrieval and citation quality on a held-out set.

### Build an agent from scratch

[Stage 8](#stage-8) · Build a Python support agent that looks up tickets, handles missing information, and explains its answer using tool results.

1. Validate known tools, argument types, and missing records.
2. Trace a complete offline tool call and stop a repeated-call loop.
3. Connect a local model and inspect its actual tool decisions.
4. Evaluate ten prompts and document a failure and a fix.
5. Build and test a two-tool library assistant from a fresh brief.

### Research Agent

[Stage 9](#stage-9) · Build a bounded research workflow with traceable tool use and review steps.

1. Connect a read-only research tool and validate its arguments.
2. Add graph state, checkpoints, and a run budget.
3. Evaluate source quality and graceful failure on sample tasks.

### AI Software Engineering Agent

[Stage 12](#stage-12) · Ship a repo-reading assistant with an Angular UI, safety checks, and measurable quality.

1. Expose the agent through a streaming backend endpoint.
2. Require review before any state-changing action.
3. Deploy the demo and record evaluation, latency, and cost.

<a id="workshop"></a>

## Build a support agent from scratch

Start in an empty folder. Run the offline version first, then swap the scripted model for a local model that supports tool calls. Each step gives you a concrete behavior to verify.

### Step 1 · Build one reliable tool

A tool is an ordinary function the application can call. Start with a read-only support desk. A ticket ID identifies a record, and its status is the fact your agent must discover. You can test this entire boundary before choosing a model.

Create agent.py and define a dictionary with T-17 mapped to waiting for review and T-24 mapped to resolved. Write dispatch(function) to accept the lookup_ticket name and exactly one nonempty string argument named ticket_id. Return a dictionary containing the ID and status, or an explicit error.

```python
dispatch({"name": "lookup_ticket", "arguments": {"ticket_id": "T-17"}})
# Expected: {"ticket_id": "T-17", "status": "waiting for review"}
```

**Check.** Call the function with T-17, T-99, a number, and an extra argument. Only the first input should produce a status.

[Typed, testable Python](#s1-l3)

### Step 2 · Give the model a tool contract

The model sees a description of your tool. It can propose a name and arguments, while your Python program controls execution. Think of this like a TypeScript interface backed by runtime validation at an API boundary.

Define TOOLS as a list containing one function declaration. Give lookup_ticket a one-line description and an object schema with a required string ticket_id. Limit the dispatch function to known tools. Record errors as data so the next model turn can respond to them.

```json
{"type": "object", "properties": {"ticket_id": {"type": "string"}},
 "required": ["ticket_id"], "additionalProperties": false}
```

**Check.** Try a proposed call named close_ticket. You should get an unknown-tool error and the data should stay intact.

[Tool calling](#s5-l3)

### Step 3 · Write the decision loop

An agent receives a task, chooses an action, observes the result, and decides what to do next. A single turn is one call to the model. The history is the working memory for this run. Without the tool observation, the model has no evidence about the ticket.

Implement run_agent(question, model, max_turns=4). Start history with system and user messages. Call model(history, TOOLS), keep its assistant message, and inspect tool_calls. Dispatch each call and append a tool message containing its name and JSON result. Ask the model again with the updated history. Return a final answer when there are no tool calls.

```text
system  ·  Look up ticket facts before answering.
user    ·  What is the status of T-17?
assistant  ·  lookup_ticket(ticket_id="T-17")
tool    ·  {"ticket_id":"T-17","status":"waiting for review"}
assistant  ·  T-17 is waiting for review.
```

**Check.** Inject a scripted model that asks for T-17 on turn one and reads the observation on turn two. Print the roles in order. Then force a tool call on every turn and verify the budget stops the loop.

[From workflows to agents](#s8-l1)

### Step 4 · Connect a local language model

An adapter converts your loop’s model(history, tools) call into a request to a model provider. Keeping that boundary small lets you reuse your loop and rerun predictable tests even when the model is offline.

With Ollama running locally, use ollama list to find an installed model that supports tool calling. Send its exact name, messages, tools, and stream set to false to the local chat endpoint. Return the message object from the JSON response. Set a request timeout and surface connection errors.

```sh
ollama list
python agent.py --model MODEL_NAME --ask "Check T-24" --trace
```

**Check.** Replace MODEL_NAME in the command below. Ask for T-24 and inspect the trace for a lookup followed by resolved. Ask again without an ID and look for a clarification. Record whether the model actually did both.

[Model behavior and context](#s5-l1)

### Step 5 · Evaluate the agent as an engineer

A passing unit test establishes how your code handles a known message. A live evaluation establishes how often your chosen model makes the right decision. You need both to diagnose whether a failure came from orchestration, a tool, or a model.

Save test_agent.py beside your implementation. Run the tests, then create a held-out set of ten prompts covering known IDs, missing IDs, unknown IDs, requests to edit, and paraphrases. For each, write the expected tool decision and acceptable outcome before running it.

```sh
python -m unittest -v test_agent
python agent.py --trace
```

**Check.** Report correct outcomes out of ten, tool-selection errors, elapsed time, and one trace that explains a failure. Fix one cause, rerun the same set, then try fresh prompts to check the change generalizes.

[Evaluation harnesses](#s10-l3)

### Step 6 · Rebuild from a fresh brief

Transfer the design to a different domain. A library assistant must answer availability questions about books. Some titles have multiple editions, so a single lookup may be insufficient.

Start in an empty folder with the reference closed. Build search_title(query) and availability(book_id) on a small catalog. A unique match should trigger an availability lookup. For two plausible editions, ask which one the reader means. For an empty result, report the miss. Add a turn budget, a trace, and tests.

```text
Reader: Is the paperback edition available?
Evidence to capture: selected book ID, tool result, final answer.
```

**Check.** Demonstrate a two-tool success, an ambiguous title, an unknown title, an invalid tool request, and a repeated-call stop. Explain where state lives, what limits each run, and how your trace identifies a wrong decision. Save the transcript and test results in project notes.

[Interview practice](#s13-l3)

<details><summary>Reference file · agent.py</summary>

Save as `agent.py`.

```python
"""A tiny read-only ticket agent. Run python agent.py --help for options."""
import argparse
import json
from urllib.error import URLError
from urllib.request import Request, urlopen

TICKETS = {"T-17": "waiting for review", "T-24": "resolved"}
TOOLS = [{"type": "function", "function": {
    "name": "lookup_ticket",
    "description": "Read a ticket's status by its exact ticket ID.",
    "parameters": {"type": "object", "properties": {
        "ticket_id": {"type": "string", "description": "A ticket ID such as T-17"}
    }, "required": ["ticket_id"], "additionalProperties": False}
}}]


def dispatch(function):
    """Validate model-generated data before looking up a record."""
    if not isinstance(function, dict) or function.get("name") != "lookup_ticket":
        return {"error": "Unknown tool"}
    args = function.get("arguments")
    if not isinstance(args, dict) or set(args) != {"ticket_id"}:
        return {"error": "Supply exactly one ticket_id"}
    ticket = args["ticket_id"]
    if not isinstance(ticket, str) or not ticket.strip():
        return {"error": "ticket_id must be a nonempty string"}
    if ticket not in TICKETS:
        return {"error": "Ticket not found", "ticket_id": ticket}
    return {"ticket_id": ticket, "status": TICKETS[ticket]}


def run_agent(question, model, max_turns=4):
    """Inject the model so the same loop can run offline or with Ollama."""
    history = [
        {"role": "system", "content": "Answer ticket questions using lookup_ticket. "
         "Ask for a missing ID. Report lookup errors honestly. You can only read."},
        {"role": "user", "content": question},
    ]
    for _ in range(max_turns):
        reply = model(history, TOOLS)
        if not isinstance(reply, dict) or reply.get("role") != "assistant":
            raise ValueError("Expected an assistant message")
        history.append(reply)
        calls = reply.get("tool_calls", [])
        if not isinstance(calls, list) or len(calls) > 3:
            raise ValueError("Invalid tool call list or call budget exceeded")
        if not calls:
            answer = reply.get("content")
            if not isinstance(answer, str) or not answer.strip():
                raise ValueError("Empty final answer")
            return answer, history
        for call in calls:
            function = call.get("function") if isinstance(call, dict) else None
            result = dispatch(function)
            name = function.get("name") if isinstance(function, dict) else None
            history.append({"role": "tool", "tool_name": name if isinstance(name, str) else "unknown",
                            "content": json.dumps(result)})
    raise RuntimeError("Model turn budget exhausted")


def demo_model(history, tools):
    """A fixed two-turn teaching fixture for the T-17 example."""
    if history[-1]["role"] == "user":
        return {"role": "assistant", "content": "", "tool_calls": [
            {"function": {"name": "lookup_ticket", "arguments": {"ticket_id": "T-17"}}}
        ]}
    observation = json.loads(history[-1]["content"])
    return {"role": "assistant", "content":
            f"{observation['ticket_id']} is {observation['status']}."}


def ollama(model_name):
    def chat(history, tools):
        payload = {"model": model_name, "messages": history, "tools": tools,
                   "stream": False, "options": {"temperature": 0}}
        request = Request("http://localhost:11434/api/chat", data=json.dumps(payload).encode(),
                          headers={"Content-Type": "application/json"})
        with urlopen(request, timeout=90) as response:
            envelope = json.load(response)
        if not isinstance(envelope, dict) or "message" not in envelope:
            raise ValueError("Ollama returned an unexpected response")
        return envelope["message"]
    return chat


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--model", help="Installed Ollama model with tool support")
    parser.add_argument("--ask", default="What is the status of T-17?")
    parser.add_argument("--trace", action="store_true")
    options = parser.parse_args()
    if not options.model and options.ask != parser.get_default("ask"):
        parser.error("The offline demo is fixed to T-17. Use --model for other questions.")
    try:
        answer, trace = run_agent(options.ask, ollama(options.model) if options.model else demo_model)
    except (URLError, TimeoutError, ValueError, RuntimeError) as error:
        parser.exit(1, f"Run stopped: {error}\n")
    if options.trace:
        for message in trace:
            print(json.dumps(message, ensure_ascii=False))
    print(answer)
```

</details>

<details><summary>Reference file · test_agent.py</summary>

Save as `test_agent.py`.

```python
import json
import unittest
from agent import demo_model, dispatch, run_agent


def call(ticket):
    return {"name": "lookup_ticket", "arguments": {"ticket_id": ticket}}


class AgentTests(unittest.TestCase):
    def test_observation_reaches_model(self):
        answer, trace = run_agent("Status of T-17?", demo_model)
        self.assertEqual(answer, "T-17 is waiting for review.")
        self.assertEqual([m["role"] for m in trace], ["system", "user", "assistant", "tool", "assistant"])
        self.assertEqual(json.loads(trace[-2]["content"])["ticket_id"], "T-17")

    def test_lookup_miss(self):
        self.assertEqual(dispatch(call("T-99"))["error"], "Ticket not found")

    def test_invalid_arguments(self):
        for args in ({}, {"ticket_id": 17}, {"ticket_id": "T-17", "status": "closed"}):
            with self.subTest(args=args):
                self.assertIn("error", dispatch({"name": "lookup_ticket", "arguments": args}))

    def test_unknown_tool(self):
        self.assertEqual(dispatch({"name": "close_ticket"})["error"], "Unknown tool")

    def test_repeated_call_stops(self):
        def repeat(history, tools):
            return {"role": "assistant", "tool_calls": [{"function": call("T-17")}]}
        with self.assertRaisesRegex(RuntimeError, "budget"):
            run_agent("Status?", repeat, max_turns=2)

    def test_missing_id_can_end_in_clarification(self):
        def clarify(history, tools):
            return {"role": "assistant", "content": "Which ticket ID?"}
        answer, trace = run_agent("Status?", clarify)
        self.assertIn("ID", answer)
        self.assertFalse(any(m["role"] == "tool" for m in trace))


if __name__ == "__main__":
    unittest.main()
```

</details>

Run both commands in the folder containing the two files.

```sh
python -m unittest -v test_agent
python agent.py --trace
```

**Finish independently.** Close the reference, build the two-tool library assistant from Step 6, and use its trace to explain a successful lookup, an ambiguous title, and a stopped loop.
