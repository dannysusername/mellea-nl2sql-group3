# Mellea open-source issues: who builds what

*CIS 3590 · Internship Ready Software Development · FIU × IBM Research*

Three student projects built on IBM's Mellea library. Each peer advisor runs one project with four groups. Each group owns a connected part of the system (usually one GitHub epic and its sub-issues) rather than unrelated tickets.

| 3 | 12 | 47 | 11 | 1 |
|---|---|---|---|---|
| projects / advisors | groups | issues (12 epics + 35 tasks) | groups on PRs | learning group (no PRs) |

**Contents**
- [Assignment at a glance](#assignment-at-a-glance)
- [Every project has the same four parts](#every-project-has-the-same-four-parts)
- [Advisor checklist](#advisor-checklist)
- [Ask-Your-Database (Advisor A)](#ask-your-database) ← **our project (Group 3)**
- [Grounded Q&A Assistant (Advisor B)](#grounded-qa-assistant)
- [Resume Skills-Gap Analyzer (Advisor C)](#resume-skills-gap-analyzer)

---

## Assignment at a glance

Effort is estimated in points: **S = 1** (a few hours), **M = 2** (a solid week of group work), **L = 3** (core Mellea logic or heavy labeling), and an epic counts 1 for tying its children together. Groups with fewer issues get the harder ones, so the effort is close to even across the board. Issues tagged "under epic #N on GitHub" were moved to another group to balance the work or keep related code together. Group 12 has no points because it makes no pull requests.

**Ask-Your-Database** (Advisor A · NL2SQL)

| Lane | Group | Job | Issues | Points |
|---|---|---|---|---|
| 1 · Foundation | Group 1 | Foundation | #1 #5 #6 #7 #8 | 7 |
| 2 · Data | Group 2 | Test set & scorer | #2 #9 #10 #11 | 7 |
| 3 · Mellea core | Group 4 | Mellea IVR loop | #3 #12 #13 | 7 |
| 4 · Measure + report | **Group 3** ⭐ | Baseline & benchmark | #4 #15 #16 #14 | 7 |

**Grounded Q&A** (Advisor B · RAG with citations)

| Lane | Group | Job | Issues | Points |
|---|---|---|---|---|
| 1 · Foundation | Group 5 | Foundation | #1 #2 #3 #4 #5 | 7 |
| 2 · Data | Group 6 | Evaluation set & baseline | #6 #9 #13 | 7 |
| 3 · Mellea core | Group 7 | Grounding guardrail | #7 #10 #11 #12 | 8 |
| 4 · Measure + report | Group 8 | Stability & benchmark | #8 #14 #15 | 7 |

**Resume Skills-Gap** (Advisor C · Extraction + grounding)

| Lane | Group | Job | Issues | Points |
|---|---|---|---|---|
| 1 · Foundation | Group 9 | Setup, job data & final report | #1 #5 #6 #7 #8 #4 #15 | 9 |
| 2 · Data | Group 10 | Schemas, matching & baseline | #2 #10 #9 #13 #16 | 9 |
| 3 · Mellea core | Group 11 | Grounding & suggestions | #3 #11 #12 #14 | 9 |
| 4 · Learning | Group 12 | Learning track | none (no PRs) | – |

---

## Every project has the same four parts

Lane 1 builds the foundation, lane 2 builds the test data, lane 3 adds the Mellea guardrail, and lane 4 measures and writes up the results. The groups differ, but the course story stays the same: **build a baseline, add Mellea, and show the improvement with numbers.** In the Resume project, Groups 9–11 cover all four parts and Group 12 follows a learning track.

### Lane 1 is on the critical path
Groups 1, 5 and 9 must finish setup and the first end-to-end run early, because the other three groups build on it. Their issues are the smallest, so once the foundation is done they become the project's integration owners: README, demo, and first review on other groups' PRs.

### Agree on the interfaces in week 1
Each project section has a short contract: function names and file formats. When all four groups code to it from day one, groups 2–4 can start against a stub or a hand-pasted sample instead of waiting for lane 1.

### How four groups work at the same time
Most dependencies are on what code looks like (a function name, a file format, a data sample), not on finished code. Those can be agreed in week 1. Every issue below has a "Start without waiting" note.

- **Epics aren't worked on directly.** Each repo has four parent issues (NL2SQL #1–#4, Grounded Q&A #1, #6, #7, #8, Resume #1–#4) that close when their sub-issues merge. The owning group's last PR updates its README section and closes the epic.
- **Week 1: settle the interfaces and commit stubs.** At kickoff each project picks its dataset, corpus or job search and commits a stub file with the shared function names returning fake data. Groups code against those names; when the real version merges, the stub is replaced and nothing else changes.
- **Use hand-made samples until real data arrives.** One posting pasted by hand, five questions written by hand, three passages copied from the source. That's enough to build and test almost every issue.
- **Do the independent work first.** Every student sets up Python, Ollama and Mellea on their own laptop in week 1, with no PR: Groups 2–4 follow NL2SQL #5 and #6, Groups 6–8 follow Grounded Q&A #2, and Groups 10–12 follow Resume #5 and #6. Only the setup group (1, 5 or 9) opens the official PRs. Other groups use that week on the Mellea examples for their issues and on designing schemas and test formats.
- **Inside a group, split the work.** Setup steps without links run at the same time on different members (e.g. loading the database alongside installing Mellea).
- **What really has to wait:** the final benchmark numbers (NL2SQL #14, Grounded Q&A #15, Resume #16) compare the finished baseline and Mellea versions. Those groups build their scripts early on stubs and spend the last week or two producing real results.

---

## Advisor checklist

| Project | Day-1 decision | First hand-off to push early | Most likely to slip |
|---|---|---|---|
| Ask-Your-Database (Advisor A) | Which database | #8 end-to-end run | #14 benchmark |
| Grounded Q&A (Advisor B) | Which document set | #4 passage splitting, frozen by week 2 | #15 benchmark (needs #9, #12, #13) |
| Resume Skills-Gap (Advisor C) | Job search keywords + register the USAJOBS key | Group 10's data-class PR; the bullet format between Groups 11 and 9 | #15 report and #16 comparison |

---

## Ask-Your-Database

*Advisor A · Groups 1–4 · `mellea-nl2sql`*

Students ask a real relational database a question in plain English. A Granite model writes the SQL, and Mellea checks that the query parses, runs and returns rows. If it fails, Mellea feeds the error back and the model fixes the query.

The project's claim is simple and measurable: **accuracy and the share of queries that fail to run, before and after Mellea.**

### Week-1 interface contract

```text
# lane 1 (#8); lanes 3 + 4 write their own versions
generate_sql(question: str) -> str

# lane 1 (#8); read-only connection
run_sql(sql: str) -> list[tuple]

# lane 2 (#9, #10)
tests/questions.json
  [{"id", "question", "gold_sql", "expected_rows"}]

# lane 2 (#11); used by lanes 3 and 4
score(generate_fn) -> float
```

Lanes 3 and 4 both pass their generator into `score()`, so the baseline and Mellea numbers come from the same scorer.

### Lanes (read left to right in the order the work can start)

| Group | Stage | Issues in order |
|---|---|---|
| **Group 1** · Foundation (epic #1) | Foundation | #5 (S) Env + install Mellea → #6 (S) Connect backend → #7 (M) Load DB + schema → #8 (M) First query → SQL → rows |
| **Group 2** · Test set & scorer (epic #2) | Build | #9 (M) Write 25–40 questions → #10 (M) Expected answers → #11 (M) Scoring runner |
| **Group 3** · Baseline & benchmark (epic #4) | Measure + write-up | #15 (S) Plain-prompt generator → #16 (M) Run baseline, record rates → #14 (L) Cross-model benchmark |
| **Group 4** · Mellea IVR loop (epic #3) | Build | #12 (L) @generative + requirement → #13 (L) Repair loop |

Hand-offs between groups are the advisor's checkpoints. A hand-off isn't a wait: the receiving group starts on a stub or sample.

### Group 1 · Foundation — 7 pts
*Picks the database and builds the first end-to-end path every other group calls.*

**#1 · Project scaffold & first end-to-end query** — *epic*
Tracking issue. It closes when #5–#8 merge. The database chosen here is what the other three groups write questions and code against.

**#5 · Set up environment & install Mellea** — S
Python 3.11+ virtual environment, `pip install mellea`, and a README Setup section.
- **Done when:** A fresh clone installs and runs without errors.
- **Tip:** Pin versions in `requirements.txt` so all four groups run the same Mellea.
- **Start without waiting:** Groups 2–4 do this on their own laptops in week 1, with no PR. Group 1 opens the official PR.

**#6 · Connect a backend & run a test generation** — S
Install Ollama, pull a Granite model, and make one trivial Mellea call that prints a reply.
- **Mellea pointer:** `docs/examples/hello_world.py` in the Mellea repo.
- **Done when:** An example prints a model response.
- **Start without waiting:** Groups 2–4 also do this locally, with no PR, so every student can call the model from week 1.

**#7 · Load the chosen database & document its schema** — M
Choose Olist (e-commerce), Lahman (baseball) or MovieLens. SQLite builds are the easiest. A script connects and lists the tables, and the README names the dataset.
- **Done when:** Script lists tables; dataset noted in README.
- **Tip:** Decide this in the week-1 kickoff. Lane 2 can't write questions until it's settled.
- **Start without waiting:** Runs in parallel with #5 and #6. Loading the database needs neither Mellea nor Ollama, so one or two members take it on day 1.

**#8 · First end-to-end: Query → SQL → result** — M
One hard-coded question goes to the model, the model writes SQL, the SQL runs, and the rows print. This is where `generate_sql` and `run_sql` from the contract first exist.
- **Done when:** Correct rows for one documented sample question.
- **Start without waiting:** Needs #5, #6 and #7 inside the group. It's the only Group 1 issue that has to wait.
- ⚠️ *Note:* The issue doesn't give the sample question or expected rows; the group chooses and documents them.

### Group 2 · Test set & scorer — 7 pts
*Builds the benchmark that every accuracy number in the project comes from.*

**#2 · Build QA test set and scoring harness** — *epic*
25–40 questions with known answers and a one-command scorer, committed as JSON or CSV with README instructions.

**#9 · Write the natural-language question list** — M
Plain-English questions about the chosen database. Mix single-table lookups, joins, aggregates and a few tricky ones (dates, ties, NULLs) so the baseline fails some of them.
- **Done when:** Questions committed to the repo.
- **Start without waiting:** Start the day the database is picked at kickoff. Olist, Lahman and MovieLens publish their table layouts, so nobody needs Group 1's code to write questions.
- ⚠️ *Note:* No acceptance criteria or file location; use the contract's `tests/questions.json`.

**#10 · Add expected answers for each question** — M
For each question, write the correct SQL by hand, run it, and store the result or row count next to the question. Hand-written gold SQL makes the answers reproducible.
- **Start without waiting:** Download the same public database to your own laptop and write the gold SQL against it. No need to wait for #7 to merge.
- ⚠️ *Note:* No acceptance criteria. Suggest: every question has a `gold_sql` that runs.

**#11 · Build the scoring runner** — M
One command runs every question through a system and prints accuracy. Decide how results are compared (row sets, ignoring order and column names).
- **Done when:** Prints an accuracy number; README explains how to run it.
- **Tip:** Take the generator as a parameter so lanes 3 and 4 reuse it unchanged.
- **Start without waiting:** Build it with 3 hand-written questions and a fake generator that returns the gold SQL. It should score 100%, which shows the scorer works.

### Group 3 · Baseline & benchmark — 7 pts ⭐ (us)
*Produces the "before" numbers, then the final cross-model comparison.*

**#4 · Baseline: plain-prompt SQL generation (no validation)** — *epic*
The no-Mellea reference point. Accuracy and failure rate are recorded and reproducible from a clean clone.

**#15 · Plain-prompt SQL generator (no validation)** — S
One prompt in, SQL out, no checks. It's nearly the same as #8, so reuse lane 1's code rather than writing a second generator.
- **Done when:** Produces SQL for the test-set questions.
- **Start without waiting:** Code against the `generate_sql` stub; swap in #8's code when it merges.

**#16 · Run baseline & record accuracy + failure rate** — M
Run #15 through the scorer. Record accuracy and the share of queries that throw an error, both in the README.
- **Done when:** Both metrics in the README.
- **Start without waiting:** Wire it up with 5 hand-written questions and a stub scorer; rerun on the full set when #11 lands.

**#14 · Cross-model benchmark + results write-up** — L · *under epic #3 on GitHub*
Baseline vs. Mellea on at least two Granite model sizes, with a reproducible README table and a short "why Mellea helped". This is the project's final deliverable.
- **Done when:** Reproducible results table in the README.
- **Start without waiting:** Write the benchmark script early and run it on stubs. Final numbers come in the last week or two, once #13 and #16 are done.
- ⚠️ *Note:* Model sizes aren't specified. Pick sizes that run on student laptops.

### Group 4 · Mellea IVR loop — 7 pts
*The core Mellea work: fewer issues, but the hardest ones.*

**#3 · Add Mellea IVR loop** — *epic*
Instruct, Validate, Repair. Previously failing queries get repaired, unit tests cover the Mellea behavior, and the README documents the improvement.

**#12 · Typed Mellea call + executable requirement** — L
Wrap SQL generation in an `@generative` function and attach a code-checked requirement: the SQL parses and runs. For example, a `simple_validate` that executes it on a read-only SQLite connection.
- **Mellea pointer:** `docs/examples/generative_stubs/`, `docs/examples/instruct_validate_repair/`, `mellea/stdlib/requirements/`
- **Done when:** Queries are validated as runnable before use.
- **Start without waiting:** Use your own copy of the database and a few hand-written questions. You don't need #8 or the test set to build the requirement.
- ⚠️ *Note:* The issue says `@Generative`; the decorator is `@generative` (lowercase).

**#13 · Enable the repair loop** — L
When the requirement fails, retry with the database error message fed back to the model. Then run it against lane 2's test set and add unit tests.
- **Mellea pointer:** `RejectionSamplingStrategy(loop_budget=…)`, `RepairTemplateStrategy` in `mellea/stdlib/sampling/`
- **Start without waiting:** Test repair by feeding the loop deliberately broken SQL before the test set exists.
- ⚠️ *Note:* No acceptance criteria; use epic #3's.

---

## Grounded Q&A Assistant

*Advisor B · Groups 5–8 · `mellea-grounded-qa`*

Students answer questions over a real document set (FIU catalog and policies, a product manual, or IRS publications). Every answer must cite the passage it came from, or honestly say "not found in the sources".

The measurable claim: compared with plain retrieve-then-answer, **Mellea's grounding requirement cuts hallucinations and refuses unanswerable questions.**

### Week-1 interface contract

```text
# lane 1 (#4); IDs never change after week 2
chunks.jsonl  {"id", "doc", "text"}

# lane 1 (#5)
retrieve(question, k=5) -> list[Passage]

# lane 3 (#10-#12); lane 2's baseline returns the same shape
answer(question) -> Answer
  Answer = {text, citation_id, quote, found}

# lane 2 (#9)
eval/answerable.json    {"q", "expected", "passage_id"}
eval/unanswerable.json  {"q"}
```

Lane 2's baseline returns the same `Answer` shape without checks, so lane 4 benchmarks both with one script.

### Lanes

| Group | Stage | Issues in order |
|---|---|---|
| **Group 5** · Foundation (epic #1) | Foundation | #2 (S) Env + install Mellea → #3 (S) Pick the corpus → #4 (M) Load + chunk → #5 (M) Retrieve top passages |
| **Group 6** · Evaluation set & baseline (epic #6) | Build | #9 (L) Build both question sets → #13 (L) Plain-RAG baseline |
| **Group 7** · Grounding guardrail (epic #7) | Build | #10 (M) Typed answer + citation → #11 (L) Grounding requirement → #12 (M) Repair or refuse |
| **Group 8** · Stability & benchmark (epic #8) | Measure + write-up | #14 (M) Majority voting → #15 (L) Cross-model benchmark |

### Group 5 · Foundation — 7 pts
*Chooses the corpus and builds load → chunk → retrieve.*

**#1 · Project scaffold + load and search the document set** — *epic*
Tracking issue for #2–#5. When it's done, a sample question returns relevant passages and the corpus is named in the README.

**#2 · Set up environment & install Mellea** — S
Python 3.11+ virtual environment, `pip install mellea`, README Setup section. Include connecting Ollama + Granite here, since this repo has no separate backend issue.
- **Done when:** A fresh clone installs and runs without errors.
- **Start without waiting:** Groups 6–8 do this on their own laptops in week 1, with no PR. Group 5 opens the official PR.

**#3 · Select & add the document set** — S
Choose the FIU catalog and policies, a public product manual, or IRS publications. Commit the files or a loader, and document the choice.
- **Done when:** Corpus committed or loadable, and documented.
- **Tip:** The FIU catalog is familiar to students, which makes unanswerable questions easy to write.
- **Start without waiting:** Decide at kickoff so Group 6 can start reading the corpus right away.

**#4 · Load & chunk the documents** — M
Split documents into paragraph-sized passages and store them with stable IDs. Lane 2 cites those IDs, so they must not change after week 2.
- **Mellea pointer:** `ParagraphChunking` in `mellea/core/chunking.py`
- **Done when:** Passages exist and can be searched.

**#5 · Basic retrieval: question → passages** — M
Given a question, return the top-k passages. Keyword search (BM25) is enough to start; embeddings are an upgrade.
- **Mellea pointer:** `docs/examples/rag/simple_rag_with_filter.py` (FAISS + sentence-transformers)
- **Done when:** Relevant passages for a sample question.

### Group 6 · Evaluation set & baseline — 7 pts
*Writes the questions everything is judged on, then the "before" system.*

**#6 · Build answerable + unanswerable question sets** — *epic*
Both sets committed as JSON or CSV, with the README explaining the split.

**#9 · Create [Un]Answerable question set** — L
30–50 answerable questions, each with the expected answer and supporting passage ID, plus 10–15 questions the corpus can't answer (the refusal test). This is mostly careful reading and the heaviest manual task in the project.
- **Start without waiting:** Start writing questions from the source documents as soon as the corpus is picked; attach passage IDs once #4's chunks are stable.
- ⚠️ *Note:* No acceptance criteria; use epic #6's.

**#13 · Plain-RAG baseline (no grounding)** — L · *under epic #7 on GitHub*
Retrieve, then answer, with no checks; record the hallucination rate. This group also writes the project's definition of a hallucination (hand labels, or an LLM judge spot-checked by hand) so lane 4 measures the same thing.
- **Done when:** Baseline runs; hallucination rate recorded.
- **Start without waiting:** Use a stub `retrieve()` that returns hand-picked passages; switch to #5 when it merges.
- ⚠️ *Note:* The issues never define how a hallucination is counted.

### Group 7 · Grounding guardrail — 8 pts
*The core Mellea work: cite a passage that actually supports the answer, or refuse.*

**#7 · Grounding requirement: cite the source or say "not found"** — *epic*
Unanswerable questions are refused, answerable ones carry a valid citation, and the hallucination rate is materially lower than the baseline.

**#10 · Typed answer with citation** — M
An `@generative` function that returns a Pydantic model: answer text, cited passage ID, a short supporting quote, and a found flag.
- **Mellea pointer:** `docs/examples/information_extraction/101_with_gen_stubs.py`
- **Done when:** Output includes an answer and a citation.
- **Start without waiting:** Paste 3 passages by hand as context. No retriever is needed to build the typed answer.
- ⚠️ *Note:* The issue says `@Generative`; the decorator is `@generative` (lowercase).

**#11 · Add the grounding requirement** — L
Check that the cited passage actually supports the answer. A cheap layer: code verifies the quote appears in that passage. A smarter layer: an LLM-judged `req("…supported by the passage")`.
- **Mellea pointer:** `GroundednessRequirement` in `mellea/stdlib/requirements/rag.py` (needs the Hugging Face backend and a GPU)
- **Done when:** Unsupported answers are rejected.
- **Start without waiting:** Build on #10 inside the group, still using hand-pasted passages.

**#12 · Repair / refuse on unsupported answers** — M
Retry within a sampling budget. If the answer is still unsupported, return "not found in the sources".
- **Mellea pointer:** `RejectionSamplingStrategy(loop_budget=…)` in `mellea/stdlib/sampling/`
- **Done when:** Refuses instead of inventing on the unanswerable set.
- ⚠️ *Note:* No formal acceptance criteria.

### Group 8 · Stability & benchmark — 7 pts
*Makes answers consistent, then proves the guardrail works with numbers and a demo.*

**#8 · Benchmark + results write-up** — *epic*
Baseline vs. Mellea on at least two Granite sizes; correct-answer, hallucination and correct-refusal rates; README table; a demo that runs from a clean clone. Counted as M because the demo lives here.

**#14 · Answer stability via majority voting** — M
Ask the same question N times and keep the consensus answer. Measure how much answers change with and without voting.
- **Mellea pointer:** `MBRDRougeLStrategy` in `mellea/stdlib/sampling/majority_voting.py`
- **Done when:** Measured variance drops with voting.
- **Start without waiting:** Majority voting works on any Mellea call; test it with a stub retriever and a handful of questions.
- ⚠️ *Note:* "Variance" isn't defined. Suggest: share of questions whose answer changes across 5 runs.

**#15 · Cross-model benchmark + write-up** — L
Run baseline and Mellea on the full question sets across two or more Granite sizes; README table plus "why Mellea helped".
- **Start without waiting:** Build the benchmark script on stubs early; final runs at the end, once #12 and #13 are done.
- ⚠️ *Note:* No acceptance criteria; use epic #8's.

---

## Resume Skills-Gap Analyzer

*Advisor C · Groups 9–12 · `mellea-resume-readiness`*

Students compare a resume against real USAJOBS postings. The output is a match score, the qualifications that are missing, and 3–5 suggested resume bullets.

Mellea's job: **every extracted requirement and every suggestion must trace back to text in the posting, never invented.**

### Week-1 interface contract

```text
# Group 9 (#7, #8)
data/postings/*.json   data/resumes/

# Group 10 (#9, #10): data classes merge first
extract_job(text) -> JobRequirements
extract_resume(text) -> ResumeProfile

# Group 10 (#13)
match(resume, job) -> Match  {score, missing}

# Group 11 (#14); bullet format agreed with Group 9 for #15
suggest(match, posting) -> list[Bullet]  {text, posting_quote}
```

Groups 10 and 11 start with one posting pasted by hand into `data/postings/` while Group 9 finishes the API client. Group 12 makes no PRs.

### Lanes

| Group | Stage | Issues in order |
|---|---|---|
| **Group 9** · Setup, job data & final report (epics #1 + #4) | Foundation | #5 (S) Env + install Mellea → #6 (S) USAJOBS key + first call → #7 (M) Fetch + save ~20 postings → #8 (S) Load sample resumes → #15 (M) End-to-end report |
| **Group 10** · Schemas, matching & baseline (epic #2) | Build | #10 (M) Resume schema + extractor → #9 (M) Job schema + extractor → #13 (M) Match score + missing list → #16 (M) Baseline vs Mellea |
| **Group 11** · Grounding & suggestions (epic #3) | Build | #11 (L) Grounding requirement → #12 (M) Repair + measure → #14 (L) Grounded bullets |
| **Group 12** · Learning track (no PRs) | Learning | Local setup → Three Mellea examples → Run the final app |

### Group 9 · Setup, job data & final report — 9 pts
*Builds the setup and USAJOBS client first, then owns the final end-to-end report (epic #4).*

**#1 · Scaffold + fetch real job postings from USAJOBS** — *epic*
Tracking issue for #5–#8. When it's done, setup is documented, real postings are saved locally, and the USAJOBS key lives in an environment variable, never in the repo.

**#5 · Set up environment & install Mellea** — S
A `uv` virtual environment on Python 3.11+, Mellea installed, and a README Setup section. Connecting Ollama + Granite fits here too, since this repo has no separate backend issue.
- **Done when:** A fresh clone installs and runs without errors; README documents setup.
- **Start without waiting:** Groups 10, 11 and 12 do this on their own laptops in week 1, with no PR. Group 9 opens the official PR.
- ⚠️ *Note:* The issue asks for `uv` but writes `pip install mellea`. Use `uv add mellea` (or `uv pip install`) to keep it consistent.

**#6 · Register USAJOBS key & make a first API call** — S
Register a free key at developer.usajobs.gov, read it from an environment variable, and make one test call to the Search endpoint that prints the JSON. The call has to come from Python, not a browser.
- **Done when:** A test call returns JSON; the key is never committed.
- **Tip:** Add `.env` to `.gitignore` in the same PR, before anyone has a key on disk.
- **Start without waiting:** Every student registers their own USAJOBS key on day 1 (a key can't be shared in a public repo), so #7 never waits on this PR.

**#7 · Fetch & save real postings** — M
Search by keyword and location (e.g. "software developer", "Miami, FL") and save about 20 postings as structured JSON in `data/`, with README steps to re-run the fetch. Group 11 needs about 15 of these to measure grounding.
- **Done when:** About 20 structured postings saved locally; re-run steps in the README.

**#8 · Load sample resumes** — S
Load resumes from a public dataset (the issue points to a Hugging Face resumes dataset; the name on the page looks garbled) and/or add a couple of hand-made samples, readable as text and previewable.
- **Done when:** Sample resumes load as text and can be previewed.
- **Tip:** This also covers privacy: test with public or made-up resumes, never classmates' real ones.
- **Start without waiting:** Runs in parallel with #6 and #7, since it doesn't touch USAJOBS. One member can take it on day 1.

**#4 · Generate the match score + skills-gap report** — *epic*
Second epic for this group. Its sub-issues are split across three groups: #13 and #16 (Group 10), #14 (Group 11) and #15 (Group 9). Group 9 opens the final PR that closes it: end to end on one resume and one posting, every gap and suggestion cited from the posting, with a sample report.

**#15 · End-to-end report + README sample** — M
Combine the score, gaps and suggestions into one readable report, and paste a sample into the README. This is also the project demo, which suits the group that owns setup.
- **Done when:** Running the example prints the full report; sample in the README.
- **Start without waiting:** Assemble the report from stubs; swap in #13 and #14 as they merge.

### Group 10 · Schemas, matching & baseline — 9 pts
*Turns raw text into typed data, computes the gap, and measures its own plain-prompt extractor against the Mellea version.*

**#2 · Define extraction schemas for resume + job requirements** — *epic*
Both extractors return fully populated objects on one sample each. Make the first PR the data classes alone (field names and types, no extraction code) so Groups 9 and 11 can build test objects from day 2.

**#10 · ResumeProfile schema + extractor** — M
A Pydantic `ResumeProfile` (skills, experience, education) and an `@generative` function that fills it from resume text.
- **Mellea pointer:** `docs/examples/information_extraction/`
- **Done when:** Returns a fully populated `ResumeProfile` for a sample resume.
- **Start without waiting:** Start with one hand-written resume; switch to #8's samples when they land.

**#9 · JobRequirements schema + extractor** — M
A Pydantic `JobRequirements` (required skills, preferred skills, qualifications) and an `@generative` extractor.
- **Done when:** Returns a fully populated `JobRequirements` for a sample posting.
- **Start without waiting:** Paste one posting from usajobs.gov into `data/postings/` by hand and build the extractor on it.
- ⚠️ *Note:* The issue says `@Generative`; the decorator is `@generative` (lowercase).

**#13 · Match logic: score + missing list** — M · *under epic #4 on GitHub*
Compare a `ResumeProfile` against `JobRequirements` and print a score and a list of missing items. Plain Python over normalized skill names keeps the score explainable; an LLM step can handle synonyms ("JS" vs "JavaScript").
- **Done when:** Prints a score and missing-items list for one resume and one posting.
- **Start without waiting:** Hand-make one `ResumeProfile` and one `JobRequirements` object and build the matching on those.

**#16 · Baseline vs Mellea on hallucination + write-up** — M · *under epic #4 on GitHub*
The baseline is a plain-prompt version of the group's own extractor (#9), with no grounding. Compare it with the grounded Mellea version from Group 11 (#12): count how often each invents requirements or suggestions, and write up why Mellea helped.
- **Start without waiting:** The plain-prompt extractor needs nothing from other groups; the comparison waits for Group 11's #12.
- ⚠️ *Note:* No acceptance criteria, and "invented" needs a counting rule.

### Group 11 · Grounding & suggestions — 9 pts
*The core Mellea guardrail, reused to keep every suggested bullet tied to the posting.*

**#3 · Grounding requirement for job postings** — *epic*
Invented requirements are rejected and repaired; tested on about 15 postings; before/after grounding rate recorded.

**#11 · Add the grounding requirement** — L
Every extracted requirement must be backed by text in the posting; flag or drop the rest. Combine a code check (the phrase, or a close match, appears in the posting) with an LLM-judged `req()`.
- **Mellea pointer:** `mellea/stdlib/requirements/` (`req`, `simple_validate`)
- **Done when:** Requirements not in the posting are flagged as unsupported.
- **Start without waiting:** Build it on the hand-pasted posting; switch to #7's real postings for measurement.

**#12 · Enable repair & measure grounding** — M
Turn on repair so unsupported items are fixed or removed. Run about 15 real postings and record the grounding rate before and after.
- **Mellea pointer:** `RejectionSamplingStrategy`, `RepairTemplateStrategy`
- **Done when:** Before/after grounding rate in the README.
- **Start without waiting:** Write the repair code on the pasted posting first. The ~15-posting measurement waits for #7.

**#14 · Grounded resume-bullet suggestions** — L · *under epic #4 on GitHub*
3–5 draft resume bullets aimed at the missing qualifications, each tied to a phrase in the posting, not generic advice. It reuses the grounding check from #11 to enforce that every bullet cites posting text.
- **Done when:** Every bullet traces to the posting and is tailored to it.
- **Start without waiting:** Use a hand-made `Match` object with a few missing skills. Read epic #4 once for the "every item cited" rule, and agree the bullet format with Group 9, who owns the epic.

### Group 12 · Learning track — no PRs
*A light, introductory load with no pull requests. The group learns the same tools the other groups use, on its own laptops.*

**Week 1 · Set up on your own laptop** — no PR
Follow Resume #5 and #6 locally: Python 3.11+, Ollama with a Granite model, Mellea, and your own free USAJOBS key read from an environment variable. No pull request. If a step in Group 9's setup instructions fails, tell Advisor C.

**Weeks 2–3 · Work through three Mellea examples** — no PR
In the Mellea repo, run `docs/examples/hello_world.py`, then an `@generative` function from `docs/examples/generative_stubs/`, then the instruct-validate-repair loop in `docs/examples/instruct_validate_repair/`. For each, make one small change and write a few sentences on what it did. These are the same three ideas the other groups use in their issues.

**End of term · Run the finished app** — no PR
Run the finished skills-gap analyzer on a sample resume and a real job posting, then write a short reflection on where Mellea caught an invented requirement.

---

*Sources: issue pages at github.com/swith004/mellea-nl2sql, mellea-grounded-qa and mellea-resume-readiness (read Oct 29, 2026); Mellea source at github.com/generative-computing/mellea. Sizes, lanes and moved issues are planning suggestions, not IBM's labels.*
