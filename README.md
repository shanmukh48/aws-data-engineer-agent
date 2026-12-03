# AWS DEA-C01 Mock Test — Practice App

Practise for the **AWS Certified Data Engineer – Associate** exam
(DEA-C01) with **300 original scenario-based practice questions**.

> These questions are written fresh for this app, in the style of the real
> exam and from the official exam guide topics. They are **not real exam
> questions** and not exam dumps.

## The real exam, at a glance

| | |
| --- | --- |
| Exam code | DEA-C01 |
| Questions | 65 (50 scored + 15 unscored) |
| Time | 130 minutes |
| Question types | Multiple choice (1 of 4) and multiple response (2+ of 5) |
| Passing score | 720 out of 1000 (scaled) |
| Fee | $150 USD |
| Valid for | 3 years |

| Domain | Weight | Questions in this app |
| --- | --- | --- |
| 1. Data Ingestion and Transformation | 34% | 102 |
| 2. Data Store Management | 26% | 78 |
| 3. Data Operations and Support | 22% | 66 |
| 4. Data Security and Governance | 18% | 54 |
| **Total** | | **300** |

## How to run it on your Mac

```bash
cd aws-data-engineer-mock-test
pip install -r requirements.txt
python3 -m streamlit run app.py
```

Then open http://localhost:8501 in your browser.

## What the app does

1. **Home** — the exam facts and your progress summary.
2. **Full Mock Exam** — 65 questions drawn at the real exam weights
   (22 ingestion, 17 data store, 14 operations, 12 security), a 130-minute
   countdown timer, one question at a time with Next / Previous and
   flag-for-review. At the end you get your score, an estimated scaled
   score against the 720 pass mark, a per-domain breakdown, and a review
   of every question with its explanation.
3. **Domain Quiz** — pick one domain, 10 or 20 questions, untimed, with
   the explanation shown right after each answer.
4. **Practice by Service** — pick one AWS service (Glue, S3, Redshift,
   Kinesis, IAM, Lake Formation, ...) and practise 10 or 20 questions on
   just that service.
5. **Review Mistakes** — re-attempt every question you have answered
   wrong before.
6. **Progress** — a table of all past attempts plus accuracy by domain,
   so you can see your weak areas improve.

Your attempts are saved in `attempts.db` (SQLite, created automatically)
on your own computer. Nothing is uploaded anywhere, and no API key is
needed.

The scaled score shown after a mock exam is a simple estimate — AWS does
not publish its exact formula.

## Files

| File | What it is |
| --- | --- |
| `app.py` | The whole Streamlit app |
| `questions/domain1-ingestion.json` | 102 questions — Data Ingestion and Transformation |
| `questions/domain2-storage.json` | 78 questions — Data Store Management |
| `questions/domain3-operations.json` | 66 questions — Data Operations and Support |
| `questions/domain4-security.json` | 54 questions — Data Security and Governance |
| `requirements.txt` | Python packages (Streamlit only) |
| `validate_questions.py` | Checks the question bank: counts, fields, answers |
| `attempts.db` | Your saved attempts (created on first run) |

## How a question looks (JSON)

```json
{
  "id": "D1-001",
  "domain": 1,
  "topic": "Kinesis vs Firehose",
  "service": "Kinesis",
  "difficulty": "medium",
  "question": "A company collects clickstream events from its website...",
  "options": ["...", "...", "...", "..."],
  "correct": [0],
  "explanation": "Why the correct answer is right...",
  "why_wrong": {
    "1": "Why option B is wrong...",
    "2": "Why option C is wrong...",
    "3": "Why option D is wrong..."
  }
}
```

- `correct` is a list of option numbers (starting at 0). One number for a
  single-answer question, two numbers for a "Select TWO" question.
- `why_wrong` has one entry per **incorrect** option, keyed by its number.
- `service` is the one main AWS service the question tests (e.g. "Glue",
  "S3", "Redshift", "Kinesis"). It powers the **Practice by Service**
  mode. Minimums across the bank: Glue at least 20, S3 at least 15,
  Redshift at least 10, Kinesis at least 10, IAM at least 8,
  Lake Formation at least 5.

To add a question, copy one entry, give it the next free id, and run the
checker below.

## Check the question bank

```bash
python3 validate_questions.py
```

It loads all 300 questions and checks: the per-domain counts (102 / 78 /
66 / 54), every question has text, unique options, valid correct answers
and a non-empty explanation, no duplicated questions, and it simulates a
full 65-question mock draw at exam weights.
