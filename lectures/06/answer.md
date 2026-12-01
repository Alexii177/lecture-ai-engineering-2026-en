# Lecture 06 Answers

## Exercise

Model: gemini-3.5-flash-lite.

The directly registered agent exposed search_materials. The initial MCP agent exposed glossary_search_glossary, with its description and a string query argument.

For the homework-level question, the trace showed:
glossary_search_glossary({'query': 'homework levels'})

The returned glossary information reached the model, which explained Basic, Implementation and Advanced. This run used 621 input tokens, 149 output tokens and two model responses.

I attempted to add the published fetch server using uvx and the pinned package mcp-server-fetch==2026.11.11. Its download from PyPI timed out after retries, preventing MCP startup. I removed this entry from the active configuration so the other servers could run. The fetch exercise was attempted but not completed; its error is saved in results/external_tools.txt.

I configured AWS Knowledge using https://knowledge-mcp.global.api.aws. Tool discovery succeeded. The final tool listing contained three glossary tools and five AWS tools. AWS question execution is recorded separately in results/aws_trace.txt.

The glossary server runs locally as a subprocess launched by command. The AWS server runs externally and is connected by URL. Tool inputs sent to the AWS tools leave the local environment.

## Homework

Level: Implementation.

I published get_lecture_summary and added a glossary-based make_quiz tool in app/mcp_server.py. The quiz tool accepts an integer lecture number, selects a glossary entry for that lecture and returns its question, answer and lecture number as JSON.

For a lecture without glossary entries, it returns a clear message listing the available lecture numbers. Availability is determined from the glossary rather than an assumed continuous range.

The agent implementation was unchanged. Once restarted, it discovered the newly published tools through MCP.

### Valid input

Trace:
glossary_make_quiz({'lecture': 2})

The tool returned a question about Pretraining and its glossary definition. The model presented the question and answer.

Usage: 4,948 input tokens, 130 output tokens, two model responses.

### Out-of-range input

Trace:
glossary_make_quiz({'lecture': 99})

Tool response:
No quiz is available for Lecture 99. Available lecture numbers: 1, 2, 3, 4, 6. Please choose one of these.

The model correctly explained that Lecture 99 was unavailable and offered the returned lecture numbers. It did not invent a quiz.

Usage: 4,953 input tokens, 82 output tokens, two model responses.

### Verification and observations

The tool listing confirmed glossary_get_lecture_summary and glossary_make_quiz were available. The valid and invalid quiz requests both invoked the tool and returned results to the model.

The test suite passed: 21 tests in 3.58 seconds. These are the existing automated tests; the two quiz traces provide additional manual integration checks.

MCP allowed new tools to be exposed without changing the agent implementation. Clear tool descriptions, typed arguments and explicit unavailable-input responses helped the model select the tool and explain its result.

One limitation is that make_quiz always selects the first matching glossary entry, so repeated requests for the same lecture produce the same quiz. Also, unavailable glossary coverage does not necessarily mean a lecture does not exist.

I used AI assistance for code and report preparation. I ran the commands myself and checked tool discovery, successful quiz generation, out-of-range handling and test results.

## Additional execution evidence

### aws_trace.txt

```text
[server] glossary: starting with command (uv run python -m app.mcp_server)
[server] aws: connecting to URL (https://knowledge-mcp.global.api.aws)
[model] gemini-3.5-flash-lite
[tools] MCP servers (app/mcp_servers.json)
Amazon S3 versioning is a bucket-level feature that preserves, retrieves, and restores every version of every object to protect against unintended overwrites or accidental deletions.
When enabled, it assigns unique version IDs to all modifications and inserts a delete marker instead of permanently removing deleted objects.

Lecture 1

--- trace ---
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'Amazon S3 FAQs', 'context': '#### What is Versioning?\n\nVersioning …
[usage] input 5,631 tokens / output 95 tokens / model responses 2
```

### summary_trace.txt

```text
[server] glossary: starting with command (uv run python -m app.mcp_server)
[server] aws: connecting to URL (https://knowledge-mcp.global.api.aws)
[model] gemini-3.5-flash-lite
[tools] MCP servers (app/mcp_servers.json)
In Lecture 2, we cover **Fine-Tuning and LoRA**. Here is a summary of what you will learn and try:

### Key Points
1. **Pretraining and Fine-Tuning**: Understand the distinction between general pretraining and fine-tuning a model for specific tasks, and learn when fine-tuning is appropriate versus when external data or tools are preferred.
2. **Supervised Fine-Tuning (SFT)**: Learn how training on input-output pairs shapes model behavior, and how data quality and formatting affect outcomes.
3. **PEFT and LoRA (Low-Rank Adaptation)**: Explore how training small low-rank matrices instead of all model parameters dramatically reduces GPU memory and storage requirements. Key hyperparameters include rank $r$, learning rate, and epochs.
4. **QLoRA**: Understand how 4-bit quantization combined with LoRA adapters reduces memory usage further, alongside trade-offs like quantization error and training speed.
5. **Overfitting**: Learn how to monitor validation performance to prevent overfitting.

### Homework / Exercise Approach & Hints
- **Hands-on practice**: You will use Google Colab to train a small model (such as `Qwen3.5-0.8B`) on fictional FAQ data.
- **Evaluation**: Compare output format compliance (e.g., JSON structure) and content accuracy both before and after training.
- **Tip for success**: Pay close attention to how training successfully teaches formatting rules and styles, but remember that it doesn't automatically substitute for logical reasoning on topics outside your training dataset!

Lecture 2

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # Lecture 02 Fine-Tuning and LoRA

## Aims

- Understand the difference between pretraining and fine-tuning, and when fi…
[usage] input 5,334 tokens / output 352 tokens / model responses 2
```
