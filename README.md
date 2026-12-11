# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The starter runs as it is, without learning anything. It prints the score of
`INITIAL_INSTRUCTIONS` on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

### How the analyst learns a desk's conventions

```mermaid
flowchart TD
    A[Score the initial instructions on check] --> P{Perfect check score?}
    P -- Yes --> G
    P -- No --> B[Answer the learn questions with the best instructions]
    B --> C{Any mistakes?}
    C -- No --> G[Answer test questions with the best instructions]
    C -- Yes --> D[Show the optimizer up to four mistakes per question kind]
    D --> E[Evaluate the proposed rewrite on check]
    E --> F[Keep it if accuracy rises by at least one percentage point]
    F --> H{Five rounds or two consecutive rejected rewrites?}
    H -- Yes --> G
    H -- No --> P
```

The analyst reads the report and question in one model call. If its reply includes a valid expression, the course calculator evaluates it. Otherwise the analyst uses the numeric answer. Each round, the optimizer sees the current instructions and up to four wrong answers per question kind, including the source table and the desk's answer. It is asked to recompute the examples and identify the units, sign and denominator that explain the answers. A candidate must answer at least one more of the 100 check questions correctly to replace the best version. An empty rewrite counts as a rejection and receives no score. The loop stops at a perfect check score, after two consecutive rejections, when no learning errors remain, or after five rounds. With the supplied split sizes it uses at most 1,005 model calls before the final test.

### Public desk results

![Check accuracy over four accepted rewrites: 56% initially, then 67%, 76%, 81% and 100%.](check_scores.png)

The initial analyst answered 56 of the 100 check questions correctly. Each rewrite improved on the previous one. The fourth reached 100/100, so the loop stopped after 824 model calls. With the instructions fixed, the analyst answered **100/100 on the public test**. The full run took 8.7 minutes. The [round history](history.csv) records each candidate, and the [test results](results.csv) give both answers for every question.

### What the analyst learned

The [final instructions](best_instructions.txt) distinguish three questions that could all sound like “change.” For a one-year change, the desk uses the difference divided by the magnitude of the starting value, expressed as a percentage. For a question about how much an item decreased, it wants the size of the drop in the table's units. For a change in an item's share, it wants the difference between the two years' shares in percentage points.

The distinction also matters across years. On T005, operating cash flow went from 210,027 in 2017 to 339,096 in 2019. The cumulative gain was 61.4535%. The desk's answer was 27.0644%, which comes from taking the square root of the ratio before subtracting one and converting to percent. The final instructions explicitly count the two years between the column labels.

### Where the instructions still fall short

Every public test answer passed the course scorer. T060 nevertheless exposes a wording problem in the final prompt. Diesel emissions rose from 36.76 to 316.35 tonnes. The desk records the change as 760.5822%, well above the “0–100 scale” in the instructions. The analyst returned 760.5821545157781, so it chose the correct formula and did not cap the result. “Multiply the fractional change by 100” would express the intended unit without suggesting an upper bound.

T060 also shows a discrepancy in how the analyst presents its answer. The learned prompt requests four decimal places, while the answer routine keeps the calculator's full precision. That explains the extra digits in the CSV. Across all 100 test questions, the largest absolute difference from the desk's recorded number was below 0.00005.

### Reflection on working with AI

If revenue moves from 80 to 100, I can defend two answers to “What was the change?” The difference is 20 in the table's units, and the increase is 25 percent. A calculator can check both results. Choosing between them requires evidence about what the reader meant. Before asking an agent to interpret a question like this, I would write down the quantity I think it asks for, its unit, and one other plausible reading. That gives me a specific point to challenge when I read the answer.

I would give the agent a different job next: find a table where the two readings produce clearly different numbers. If the starting value happens to be 100, the difference and percentage increase coincide. Getting that example right tells me very little about the rule. Looking for an example that could prove my interpretation wrong is a better use of a second opinion than asking for a more confident explanation.

Before sharing an analysis, I want to be able to point to the cells I used, explain the denominator, and say what would change my conclusion. I would keep one rejected interpretation alongside the one I chose. A colleague could then question the actual decision, and I could revise it without having to reconstruct why it seemed reasonable in the first place.
