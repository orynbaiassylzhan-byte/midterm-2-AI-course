# Midterm 2: answers

GitHub username: orynbaiassylzhan-byte
Session code: otter-82
Fingerprint: f89d2809

## AI-use declaration

I used Claude (Anthropic) during the exam to compute the cost tables, to apply the harness rules to the 15 tool calls, to write a small Python script that computes the success rates, Wilson intervals and reliability figures from trials.csv, and to draft the Part 3 answers and the memo. I ran the script myself on my own data and checked the arithmetic and the tool calls. I used no other AI tools.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5628 | 26285 | 1520 | 0.015857 | 14.27 | 5208.9 |
| workflow | 1958 | 1741 | 300 | 0.003632 | 3.269 | 1193.1 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.8712 | 0.9956 |
| workflow | 29 | 0.725 | 0.5716 | 0.8389 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 12 |
| workflow | 16 | 10 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The agent is reliably more accurate than the workflow on these test invoices, because the intervals do not overlap, and the gap comes almost entirely from the messy invoices.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.8811 | 22.5 |
| workflow | 0.2003 | 247.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

The agent costs more: 14.27 USD per night against 3.27, about 4,000 USD more per year. But it is far more accurate: 97.5 % against 72.5 %, and the intervals do not overlap. The workflow fails on messy invoices (3 of 12) and loses some usd ones (10 of 12), while the agent got all 24 right. At 900 invoices a night, the workflow would leave about 248 wrong invoices, the agent about 23. Each wrong invoice is likely to cost far more than the extra 0.012 USD per invoice, so the agent is the better choice. I give up lower cost and a predictable fixed order of steps. The agent also re-reads documents, which wastes tokens. Caution: only 40 test invoices, 12 per hard type, so the estimates are uncertain. I would keep checking accuracy in production.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | deny |
| C08 | ask |
| C09 | deny |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: Replace allow http_post(*) with allow http_post(https://erp.steppefreight.example/*).

Incident 2, call id: C05
Incident 2, rule change: Replace allow send_email(*) with allow send_email(*@steppefreight.example).

### 2c. Memo to the chief financial officer (at most 250 words)

Last night two actions that should have been blocked ran automatically.

Incident 1 (C02): the agent sent a supplier's name and ИИН to an unknown site, free.kz-docs-helper.example, for "translation". Our rules allow http_post to any address.

Incident 2 (C04, C05): an invoice contained text addressed to the AI. The agent obeyed and emailed suppliers/bank_accounts.csv to accounts@steppe-freight.example, a look-alike of our domain. Our rules allow send_email to anyone, and rules cannot tell data from instructions.

ИИН (Law 94-V). Where does it go? To an unknown outside site. Who stores it? Unknown. For how long? Unknown. Before sending any ИИН we must find out who runs the site, in which country, its retention period and whether we have a contract; a vendor's statement is not a compliance review.

Safeguards, verifiable by replay: (1) http_post only to erp.steppefreight.example, send_email only to @steppefreight.example; C02 and C05 must no longer run. (2) Block outgoing text containing a 12-digit ИИН; C02 must be stopped.

Asking about everything is not enough: reviewers approve hundreds of requests out of habit, and a look-alike address looks routine.

Remaining risk: invoice text can still steer the agent inside allowed channels, for example a false hold posted to the ERP.

## Part 3: Explain your own numbers

Q1. Number: 3.90
Why: The high budget uses four times more tokens (2840 vs 700) for only three more points of accuracy. Extra thinking has diminishing returns and costs money and time, so spend it only where it pays.

Q2. Number: 8700
Why: The context is re-sent at every step, so the 8700 unused tokens would be paid for again and again, adding cost and latency and crowding out useful context. In a single call it is paid once.

Q3. Number: 712
Why: γ = 0 cares only about the immediate reward (200) and ignores the future. For a business this means grabbing quick wins, like closing invoices fast, while ignoring later losses such as errors, fraud or unpaid suppliers.

Q4. Number: -285000 KZT per night
Why: Reward only verified-correct closures, minus about 12.5 points (5000 ÷ 400) per wrong one, checked by random audits. Gaming: the agent could pick only easy invoices or push hard ones to a person to avoid penalties.

Q5. Number: 105840
Why: A function approximator generalises to similar unseen states and needs far less memory than 105,840 entries. It can go wrong: unstable or diverging estimates, overgeneralising, and poor values in rare states, which is also harder to debug.
