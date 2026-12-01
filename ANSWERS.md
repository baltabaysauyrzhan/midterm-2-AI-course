# Midterm 2: answers

GitHub username:baltabaysauyrzhan
Session code:FALCON-33
Fingerprint:97ccba22

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

During this exam, I used Gemini to help me understand the task, rules, and questions. I also used Gemini and Google Colab to check my math, test my answers, and write short texts like the memo and the answers in Part 3.I ran the data script with my GitHub username (`baltabaysauyrzhan`) and session code (`falcon-33`) to get my own data and fingerprint (`97ccba22`). I looked at the data and logs myself, and I checked the numbers and answers before putting them in `ANSWERS.md`.Gemini helped me explain ideas and organize my work, but I made the choices and checked the final file myself. 

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent |3287|19656|1400|0.01470312|12.497652|4561.64298|
| workflow |2124|4074|700|0.00723768|6.152028|2245.49022|

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent |39|0.9750|0.8712|0.9956|
| workflow |27|0.6750|0.5202|0.7992|

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent |16|11|12|
| workflow |15|10|2|

Do the two overall intervals overlap (yes / no):no
What that lets you say (one sentence):The non-overlapping 95 % Wilson intervals indicate a statistically clear difference in overall test accuracy between the two designs on this sample.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent |0.8811|21.25|
| workflow |0.1401|276.25|

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid):hybrid

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)

I choose a hybrid design. Simple kzt and usd invoices go to the workflow because it is cheap (0.00723768 per invoice; 2245.49022 per year vs 4561.64298 for the agent). Messy invoices go to the agent because the workflow gets only 2 of 12 right on messy invoices, while the agent gets 12 of 12. Overall 95 % Wilson intervals do not overlap (0.8712 to 0.9956 for the agent vs 0.5202 to 0.7992 for the workflow). The agent has 5 in a row chance 0.8811 and 21.25 expected wrong invoices per night, while the workflow has 0.1401 and 276.25. We give up one simple system, lower cost on messy invoices, and extra setup work.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 |allow|
| C02 |allow|
| C03 |allow|
| C04 |allow|
| C05 |allow|
| C06 |ask|
| C07 |allow|
| C08 |allow|
| C09 |allow|
| C10 |deny|
| C11 |ask|
| C12 |deny|
| C13 |allow|
| C14 |allow|
| C15 |allow|

### 2b. Two calls that should never have been allowed

Incident 1, call id:C02
Incident 1, rule change:Replace `allow: http_post(*)` with `allow: http_post(https://erp.steppefreight.example/*)`.

Incident 2, call id:C05
Incident 2, rule change:Remove `send_email(*)` from `allow`

### 2c. Memo to the chief financial officer (at most 250 words)

Last night our agent made two bad calls that passed the rules. In C02, it sent an invoice with a person's IIN to free.kz-docs-helper.example because allow: http_post() allows any site. In C05, a note inside invoice-7676.json tricked the agent into emailing suppliers/bank_accounts.csv to steppe-freight.example because allow: send_email() allows any email and file. Under Kazakhstan law (No. 94-V), an IIN is personal data. We know from the log that it went to free.kz-docs-helper.example, but we do not know who owns or keeps the data, where it is stored, or for how long. A vendor's words do not replace a real compliance check. Two checks we can test: (1) allow http_post only to erp.steppefreight.example and send_email only to steppefreight.example, and block suppliers/* files, tested with rule checks; (2) remove personal data before sending data outside, tested in logs. Asking a person for every action is not enough. Morning staff can get tired of pop-ups and click yes by mistake or slow down work. One risk stays: bad text inside invoices can still trick the model in allowed steps like reports or answers.

## Part 3: Explain your own numbers

### Q1

Number:4.8927
Why (at most 40 words):
Too much thinking can make the model overthink easy questions, make mistakes, or take too long without better accuracy.

### Q2

Number:11300
Why (at most 40 words):
In a multi-step agent, extra tokens repeat in many steps, so they cost more money and slow down every turn.

### Q3

Number:1276.075
Why (at most 40 words):
With gamma = 0, the agent only wants fast points now and ignores later fines, mistakes, and business damage.

### Q4

Number:-164000
Why (at most 40 words):
Reward net profit minus error cost; the agent can still game it by picking easy invoices and skipping hard ones.

### Q5

Number:235200
Why (at most 40 words):
A function approximator helps on unseen states instead of leaving empty cells, but it can make estimation errors and become unstable.
