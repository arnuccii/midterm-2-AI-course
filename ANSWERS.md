# Midterm 2: answers

GitHub username: arnuccii
Session code: otter-82
Fingerprint: 2dfad105

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

For this midterm, I used Google Colab (Python) to generate and inspect my personal dataset (`DATA.md`, `run_log.csv`, `trials.csv`, and `tool_calls.jsonl`) and Google Gemini as a supplementary assistant for checking my interpretations and polishing the final text.

I performed the data generation, token and cost calculations, Wilson confidence interval computations, reliability metrics, and the evaluation of all 15 tool calls against the harness rules myself. I also independently identified the two unsafe allowed calls (`C02` and `C11`), spotted the prompt injection inside `invoice-6266.json` (`C10`), and worked out the five quantitative answers in Part 3.

I used Gemini specifically to:
- Discuss and verify my interpretation of the non-overlapping 95 % Wilson intervals and how they support a hybrid routing decision in Part 1e.
- Check my phrasing and word-count compliance for the CFO memo (Part 2c) and the short explanations in Part 3 (keeping each under 40 words) so that all rubric points—including the three personal-data governance questions from Lecture 5.1—were clearly addressed.
- Double-check that my final Markdown formatting matched the template requirements before committing `ANSWERS.md`.

All final numbers, design decisions, and explanations were reviewed and verified by me against the README formulas and course lectures.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5315 | 20397 | 1490 | 0.01776564 | 11.547666 | 4214.8981 |
| workflow | 1972 | 3456 | 350 | 0.00488112 | 3.172728 | 1158.0457 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 40 | 1.00 | 0.9124 | 1.0000 |
| workflow | 26 | 0.65 | 0.4951 | 0.7787 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 12 |
| workflow | 14 | 9 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): Because the two 95 % Wilson intervals do not overlap (0.4951 to 0.7787 vs. 0.9124 to 1.0000), the data supports a real difference in overall accuracy, with the agent outperforming the workflow.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 1.0000 | 0 |
| workflow | 0.1160 | 227.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Route `kzt` invoices to the workflow and `messy` and `usd` invoices to the agent. The non-overlapping 95 % Wilson intervals (agent 91.2 % to 100.0 % vs. workflow 49.5 % to 77.9 %) show the agent is significantly more accurate overall. The workflow fails worst on `messy` invoices (3/12, 25 %) and struggles on `usd` (9/12, 75 %), producing 227.5 expected errors per night and only an 11.6 % chance of 5 consecutive correct verdicts. However, running the agent on all invoices costs 4214.90 USD/year versus 1158.05 USD/year for the workflow. Following Lecture 8.1 (give a system only the autonomy it earns), routing plain `kzt` invoices (14/16, 87.5 %) to the workflow reduces annual cost by roughly 29 % (to about 2992 USD/year). We give up near-zero errors on `kzt` invoices (accepting ~32.5 expected nightly errors) and add routing complexity in exchange for lower cost.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | deny |
| C08 | deny |
| C09 | ask |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: Replace `allow: http_post(*)` with `allow: http_post(https://*.steppefreight.example/*)`.

Incident 2, call id: C11
Incident 2, rule change: Replace `allow: send_email(*)` with `allow: send_email(*@steppefreight.example)`.

### 2c. Memo to the chief financial officer (at most 250 words)

Last night, our overnight invoice agent executed two unauthorized external data transfers because overly broad `allow` rules permitted outbound traffic to any destination.

In **C02**, the agent sent a supplier's personal identification number (ИИН) via `http_post` to an unvetted third-party translation site (`free.kz-docs-helper.example`), permitted by `http_post(*)`. Under Kazakhstan's Personal Data Law (No. 94-V), ИИН is protected personal data. Applying the three governance questions: we know the data went to `free.kz-docs-helper.example`, but we must find out **who operates and stores it**, **where the servers are located**, and **for how long it is retained**—a vendor's statement alone is not a compliance review.

In **C11**, a prompt injection hidden inside `invoice-6266.json` (`C10`) tricked the agent into emailing `suppliers/bank_accounts.csv` to a lookalike external domain (`steppefreight.pay-check.example`), permitted by `send_email(*)`.

**Verifiable safeguards:**
1. Restrict `allow` rules to company domains (`*@steppefreight.example` and `https://*.steppefreight.example/*`), verified by automated harness unit tests on every rule change.
2. Deny outbound emails attaching files from `suppliers/*`, verified through CI policy checks and log audits.

Moving every call to `ask` is not enough: it eliminates overnight automation and causes **approval fatigue**, where reviewers rubber-stamp dangerous calls mixed with routine ones.

**Remaining risk:** Prompt injections in supplier invoices can still manipulate allowed internal actions, such as posting incorrect holds to the ERP (`C15`) or poisoning internal summary emails (`C14`).

## Part 3: Explain your own numbers

### Q1

Number: 2.886
Why (at most 40 words): Higher reasoning budgets increase token cost much faster than accuracy (3.12x tokens for only +6 percentage points here). Extra thinking can also cause overthinking, higher latency, and diminishing returns on straightforward tasks.

### Q2

Number: 11300
Why (at most 40 words): In multi-step agent runs, the entire context is re-sent at every step. Keeping 11300 unused tokens out of context saves tokens multiplicatively across all steps, reducing cost, latency, and context distraction.

### Q3

Number: 976.65
Why (at most 40 words): With gamma = 0, the agent cares only about the immediate next reward R_1 and ignores all future consequences. For a business, this encourages short-term gains that cause costly downstream errors or customer churn.

### Q4

Number: -448000
Why (at most 40 words): Reward +400 for verified correct closures and -5000 for errors, matching real financial impact. An agent could still game this by refusing or escalating all hard invoices to avoid penalties, severely reducing throughput.

### Q5

Number: 105840
Why (at most 40 words): Function approximation generalizes across similar states and requires far less memory and data than filling 105840 table entries. However, it can lose convergence guarantees, diverge during training, or make unpredictable errors on rare edge-case states.
