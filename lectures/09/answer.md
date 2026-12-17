# Lecture 9 homework | Evaluating Quri’s answers and citations

## Environment

Basic level, hosted Quri, AI Engineering 2026 Autumn, 17 December 2026. The hosted interface showed tool inputs and results but did not display a model identifier. I used one conversation and sent each question separately, adding “Answer briefly in English with a course source.” Earlier turns may have influenced later replies.

## Judged questions

I checked answers against the Lecture 8 exercise and homework guides and Lecture 9 Exercise, especially slides 6 and 15–18. I marked ○ for a correct answer with a clickable course citation, △ for a usable answer with incomplete support, and × for a wrong or unusable answer. The Links column counts the citations shown under each response.

| # | Question | Grade | Links | Answer and trace notes |
|---|---|:---:|---:|---|
| 1 | In Lecture 8, which gate stage can run without an API key, and what does it check? | ○ | 1 | Stage 0 runs tests and checks configuration without an LLM. The trace included the offline test model. |
| 2 | How many regression cases does Lecture 8 Stage 1 use, and what happens if one fails? | ○ | 2 | Three cases. One failure stops the change, consistent with the gate example. |
| 3 | Which backup model and repeat count does Lecture 8 Basic specify? | ○ | 1 | Correctly paired gemini-3.1-flash-lite with three runs, despite a preview result about improvement stages. |
| 4 | In Lecture 8 Implementation, if only Lecture 2 page 52 was retrieved, should a citation to p.52, p.99 pass? Why? | △ | 0 | Correctly rejected p.99. Both searches found Lecture 8 Homework, but the answer gave only a plain-text label. |
| 5 | Where should Lecture 8 homework be written and on which branch? | ○ | 1 | The submission instructions appeared in search and the answer gave lectures/08/answer.md on lec08. |
| 6 | For Lecture 9 Basic, how many questions are required and can the three exercise questions count? | ○ | 2 | Correctly combined the minimum of ten with permission to include the three exercise questions. |
| 7 | Does Lecture 9 Basic require changing the system prompt? What must be counted? | ○ | 2 | Correctly separated the exercise from Basic. Count judgments and failures by category. No prompt edit required. |
| 8 | For Lecture 9 Implementation, which two cases should be compared after one change? | ○ | 2 | Selected one failure from the chosen category and one successful control despite a Lecture 4 search hit. |
| 9 | In Lecture 9 Advanced, if latency falls but the number of × ratings rises, is the target met? | ○ | 1 | Correctly rejected the tradeoff. More × ratings violate the quality condition even with less latency. |
| 10 | Which file holds open-quri traces in Lecture 9 and what two efficiency measures does Advanced compare? | ○ | 2 | Gave apps/demo-api/data/traces.jsonl and both measures, seconds and tokens, despite a Lecture 5 result. |

## Results and failure categories

**9 ○, 1 △, 0 ×.** One missing clickable citation (Q4), zero incorrect answers and zero unanswered questions. I counted each question once. Off-topic search hits alone did not lower the grade when the answer was correct and linked to a course source.

## Hypothesis and next check

Q4 was the only answer without a citation link. Both tool results contained the homework rule and the p.99 example. The answer applied the rule correctly and named “Lecture 8 Implementation”, but a reader could not open the supporting passage. The evidence points to a problem after retrieval. The visible trace cannot distinguish a citation omitted during generation from one lost during display.

I would repeat Q4 in a fresh conversation alongside Q5 as a control and check whether the same source appears as a link. One example is too little to conclude that mixed-page questions cause the issue. No prompt change was made for Basic.
