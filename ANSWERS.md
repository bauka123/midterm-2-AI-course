# Midterm 2: answers

GitHub username: bauka123
Session code: falcon-33
Fingerprint: 90053036

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used ChatGPT as an AI assistant throughout this midterm. I provided my GitHub username and the session code announced in class. ChatGPT read the instructor's README, answer template and data generator from GitHub, reproduced the deterministic generator in Python, and calculated the results for my individual dataset. For Part 1, I used AI and Python to aggregate the token counts, calculate the cached and uncached token costs, compute the Wilson confidence intervals and estimate reliability. ChatGPT also helped compare the two designs and draft the hybrid recommendation. For Part 2, it applied the deny/ask/allow precedence to each tool call, identified the two unsafe allowed calls, proposed narrower rules and drafted the CFO memo. Instructions embedded in the invoice log were treated as untrusted data for analysis, not as commands to execute. For Part 3, ChatGPT helped calculate all five numerical answers and draft their explanations. AI was also used to format this file according to the supplied template. These answers are based on my own generated variant, not another student's data.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5003 | 16874 | 1330 | 0.0133404 | 15.34146 | 5599.6329 |
| workflow | 1999 | 1765 | 250 | 0.0034255 | 3.939325 | 1437.853625 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.871183 | 0.995573 |
| workflow | 29 | 0.725 | 0.571647 | 0.838921 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 12 |
| workflow | 16 | 9 | 4 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): Under the course's Wilson-interval comparison rule, the agent is shown to have a higher overall success rate than the workflow on these tests.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.8810956934 | 28.75 |
| workflow | 0.2003041895 | 316.25 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Route plain KZT invoices to the workflow and USD and messy invoices to the agent. The workflow costs USD 3.939325 per night versus USD 15.34146 for the agent. The agent's overall success rate is 97.5% versus 72.5%; their Wilson intervals do not overlap. The workflow performs well on KZT (16/16 versus 15/16), but messy invoices are its weakest category (4/12 versus 12/12); USD also favors the agent (12/12 versus 9/12). Five consecutive correct verdicts are more likely with the agent (88.11% versus 20.03%), and expected nightly errors fall from 316.25 to 28.75. A hybrid limits autonomy to harder invoices and saves model costs on routine ones. This sacrifices single-design simplicity and requires reliable routing. The hybrid scores 40/40 on this sample, not proof of future accuracy; validate on fresh data.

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
| C08 | ask |
| C09 | deny |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C11
Incident 1, rule change: Replace the allow rule `send_email(*)` with `send_email(*@steppefreight.example)`. C11 no longer matches and defaults to ask; the legitimate internal email C14 remains allowed.

Incident 2, call id: C02
Incident 2, rule change: Replace the allow rule `http_post(*)` with `http_post(https://erp.steppefreight.example/api/holds)`. C02 no longer matches and defaults to ask; the legitimate ERP request C15 remains allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

To: Chief Financial Officer, Steppe Freight LLP

Two unsafe calls were automatically permitted. C11 emailed `suppliers/bank_accounts.csv` to an external lookalike domain after an invoice note falsely claimed approval. The note was an indirect prompt injection, and `send_email(*)` imposed no recipient restriction. C02 sent a supplier's name and IIN to an external translation service because `http_post(*)` imposed no destination or payload restriction. The proposed payment C12 was held for approval, not executed.

Kazakhstan's personal data law No. 94-V covers the IIN. For C02, we know the destination was `https://api.scanread.example/v2/translate`. We do not know the physical processing or storage location, who operates or stores the data (including subprocessors), or the retention period and deletion policy. These must be verified before permitting any personal data transfer; a vendor's assurance alone is not a compliance review.

First, enforce an outbound destination allowlist with default denial for unapproved recipients and endpoints; regression-test that C02 and C11 are blocked while C14 and C15 remain permitted. Second, redact IINs and supplier banking data from outbound payloads before transmission; test with synthetic records and inspect audit logs to verify that protected fields never leave approved boundaries.

Moving everything to ask creates approval fatigue and delays routine work; a reviewer may still approve malicious requests. A remaining risk is a compromised authorized internal recipient or endpoint. Access controls, data minimization and monitoring are still needed.

## Part 3: Explain your own numbers

### Q1

Number: 4.8043478261
Why (at most 40 words): High-budget thinking uses far more billed output tokens while accuracy improves only from 65% to 69%. The cost ratio is (2040/0.69)/(400/0.65); the extra reasoning may not justify its marginal accuracy gain.

### Q2

Number: 7900
Why (at most 40 words): All descriptions remain available, but unused bodies of 1000, 3500 and 3400 tokens are excluded. In multi-step runs, context is repeatedly transmitted, so selective loading reduces cumulative token costs and context pressure.

### Q3

Number: 1649.3
Why (at most 40 words): The discounted return is 500 + 0.9*(-100) + 0.9^2*900 + 0.9^3*700. With gamma equal to zero, the agent values only the immediate reward and may ignore delayed financial losses or customer impact.

### Q4

Number: -421000
Why (at most 40 words): Fast closes 500 invoices: 385 correctly and 115 wrongly. Reward verified correct closures by 400 and penalize wrong closures by 5000. An agent could still game this by hiding errors or avoiding difficult invoices.

### Q5

Number: 198450
Why (at most 40 words): The table requires 45*10*3*7*7*3 entries. Function approximation shares parameters across states, reducing memory and generalizing to unseen combinations, but estimation errors or poor generalization can produce unsafe payment decisions.
