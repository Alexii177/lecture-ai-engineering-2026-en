# Lecture 08 answers

## Exercise

<!-- Leave incomplete steps blank. -->

- STEP 1–3 decisions (pass / fail):
- Why STEP 2 failed, based on the runs and traces:
- Notes or questions:

## Homework

- Level: Implementation
- What you did: I added a Cited pages check to the quality gate. It reads each lecture number and its list of pages, then checks every (lecture, page) pair against the search results.
- Results: With only Lecture 2 page 52 retrieved, p.52 passed, p.99 failed, and citing both together failed. All 31 tests passed in Codespaces. Both live runs passed all three regression cases with a 100% citation rate. The first run recovered from a Gemini 503 error. MLflow could not be downloaded, so the gate ran without MLflow recording.
- Notes: A valid first page can hide a second page that the agent never retrieved. I also checked the same page number in two different lectures. Matching the pair catches that mistake, but a retrieved page can still be irrelevant to the claim.
