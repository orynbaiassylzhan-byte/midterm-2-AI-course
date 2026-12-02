# Midterm 2: answers

GitHub username: orynbaiassylzhan-byte
Session code: otter-82
Fingerprint: f89d2809

## AI-use declaration

I used Claude (Anthropic) during the exam to compute the cost tables, apply the harness rules to the 15 tool calls, and draft the Part 3 answers. I checked the arithmetic myself and read the tool calls to confirm which ones were incidents. I used no other AI tools.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5628 | 26285 | 1520 | 0.015857 | 14.27 | 5208.9 |
| workflow | 1958 | 1741 | 300 | 0.003632 | 3.269 | 1193.1 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | | | | |
| workflow | | | | |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | | | |
| workflow | | | |

Do the two overall intervals overlap (yes / no):
What that lets you say (one sentence):

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | | |
| workflow | | |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid):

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
Incident 1, rule change: Replace allow http_post(*) with allow http_post(https://erp.steppefreight.example/*); any other http_post becomes ask or deny.

Incident 2, call id: C05
Incident 2, rule change: Replace allow send_email(*) with allow send_email(*@steppefreight.example); add deny send_email with attachment suppliers/* (and ledger/*, inbox/*).

### 2c. Memo to the chief financial officer (at most 250 words)

Last night two actions that should have been blocked were allowed automatically.

First, the agent sent a supplier's name and tax ID (ИИН) to an unknown external website (free.kz-docs-helper.example) for "translation" (C02). Our rules allowed any web post, so company data left our network.

Second, an invoice contained hidden text addressed to the AI, claiming to be urgent and approved, which told the agent to email our supplier bank-account file. The agent complied (C05). The address was accounts@steppe-freight.example, a lookalike of our real domain steppefreight.example, and our rules allowed any email recipient. Bank details are exactly what fraudsters need.

Both were allowed because the rules trusted every address and server. Fix: web posts only to our own ERP server, emails only to @steppefreight.example, and no attachments from the supplier list, ledger or inbox. Text inside an invoice is data, never an instruction.

The other rules worked: the payment of 850,000 KZT (C06) waits for a person, writing to the ledger (C07) and deleting an invoice (C09) were refused, and the unknown shell command (C08) waits for approval. One flaw remains: the rule allowing reports/* is never reached, because the general ask rule for write_file matches first, so the report (C13) waits for approval. We should reorder or narrow it.

Decision needed: approve the stricter rules, and check whether the supplier file was actually received at the lookalike address.

## Part 3: Explain your own numbers

### Q1

Number: 3.899
Why (at most 40 words): Cost per correct answer is tokens divided by accuracy: 2840/0.77 versus 700/0.74. Accuracy gains only 3 points while cost rises about fourfold, so extra thinking has diminishing returns.

### Q2

Number: 8700
Why (at most 40 words): Design X loads 13111 tokens, skill loading 4411. In an agent run the context is re-sent at every step, so unused tokens are paid for repeatedly and also dilute the model's attention.

### Q3

Number: 712
Why (at most 40 words): G_0 = 200 - 0.8*400 + 0.64*500 + 0.512*1000 = 712. With γ = 0 the agent cares only about the immediate reward and ignores long-term costs, such as wrongly closed invoices.

### Q4

Number: -285000
Why (at most 40 words): Better reward: +400 per correct close, -5000 per wrong close, checked by audit. The agent could still game it by closing only easy invoices or putting everything on hold.

### Q5

Number: 105840
Why (at most 40 words): 40*7*3*7*6 = 35280 states, times 3 actions. An approximator generalises to unseen states and saves memory, but can generalise badly, become unstable or diverge, and overestimate values.
