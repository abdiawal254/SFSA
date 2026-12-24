# SFSA Interim Sending Limits
## Customer Service Agent Guide

> **Internal knowledge-base document**  
> **Audience:** Customer Service, Customer Support Team Leads and relevant escalation teams  
> **Purpose:** Help agents identify, calculate and explain interim sending limits accurately before advising customers or requesting documents.

---

## Document control

| Item | Details |
|---|---|
| Document | SFSA Interim Sending Limits – Customer Service Agent Guide |
| Reference | [PRE-936 – Interim Sending Limits](https://talkremit.atlassian.net/browse/PRE-936) |
| Source material | Country-classification, limit and error-message screenshots supplied for this guide, plus the operational instructions provided by the requester |
| Status | Internal working guide – confirm policy-dependent items marked **Verification required** before treating them as final policy |
| Currency used in configuration table | Swedish Krona (SEK) |

---

## Table of contents

1. [About SFSA interim sending limits](#1-about-sfsa-interim-sending-limits)
2. [Where the rules apply](#2-where-the-rules-apply)
   - [Sender countries](#21-sender-countries)
   - [Destination country classes](#22-destination-country-classes)
3. [Sending limits by destination class](#3-sending-limits-by-destination-class)
4. [System error messages and what they mean](#4-system-error-messages-and-what-they-mean)
5. [How agents should investigate a limit complaint](#5-how-agents-should-investigate-a-limit-complaint)
6. [Daily, monthly and beneficiary limits](#6-daily-monthly-and-beneficiary-limits)
7. [Rolling 12-month / yearly limit and SOF review](#7-rolling-12-month--yearly-limit-and-sof-review)
8. [Currency conversion and customer communication](#8-currency-conversion-and-customer-communication)
9. [Worked examples](#9-worked-examples)
10. [Escalation guidance](#10-escalation-guidance)
11. [Agent checklist](#11-agent-checklist)
12. [Quick reference](#12-quick-reference)

---

# 1. About SFSA interim sending limits

### What are SFSA interim sending limits?

SFSA interim sending limits are temporary or interim transaction and customer sending thresholds applied to certain sending corridors and destination-country classes. The configuration shown in the supplied screenshots groups destination countries into **Class A, Class B and Class C**. Each class has defined limits for different types of transfers and customer activity.

For Customer Service Agents, this means that a customer may be unable to send a transaction even when:

- Their account is active and verified.
- They have sufficient funds or a valid payment method.
- They have not reached what they personally understand to be their overall sending limit.
- They have successfully completed previous transactions.

The system may be enforcing a specific limit, such as a per-transaction, daily, calendar-month, cash-payout-per-beneficiary or rolling 12-month limit.

### Why agents need to understand the limits

The correct response depends on **which limit has been reached**. Not every limit issue requires Source of Funds (SOF) documents, and not every limit can be increased by the support team.

An agent must first identify the exact error and the applicable limit. For example:

- A **daily limit** issue normally requires the customer to wait until the daily allowance resets.
- A **calendar-month limit** issue normally requires the customer to wait until the next calendar month.
- A **cash-payout beneficiary monthly limit** applies to the relevant beneficiary, not necessarily to all of the customer's sending activity.
- A **per-transaction limit** may mean the requested amount is above the maximum allowed for one transfer.
- A **rolling 12-month / yearly limit** may require a review of the customer's Source of Funds, subject to the applicable policy and approval.

> **Golden rule:** Diagnose first. Calculate second. Advise third. Request documents only when the identified limit and the applicable process require them.

### What this guide does not mean

- Agents must not promise that a limit will be increased.
- Agents must not tell customers that all limit errors can be resolved by submitting SOF documents.
- Agents must not override or bypass a system-enforced limit.
- Agents must not assume that every destination country has the same limit.
- Agents must not quote a SEK amount to a customer without converting it into the relevant currency when explaining how much they can send.

---

# 2. Where the rules apply

The supplied configuration shows the interim sending-limit setting as **ON** for senders from the countries listed below. The destination country is then assigned to a class, and the applicable limit is determined by that destination class.

## 2.1 Sender countries

The setting is shown as **ON** for senders from:

| No. | Sender country |
|---:|---|
| 1 | Austria |
| 2 | Belgium |
| 3 | Bulgaria |
| 4 | Germany |
| 5 | Denmark |
| 6 | Spain |
| 7 | Finland |
| 8 | France |
| 9 | Greece |
| 10 | Croatia |
| 11 | Ireland |
| 12 | Italy |
| 13 | Malta |
| 14 | Netherlands |
| 15 | Norway |
| 16 | Portugal |
| 17 | Sweden |

**Agent guidance:** Confirm the customer's sending country before applying this guide. The list above identifies the sender countries shown as enabled in the supplied configuration; it is not a list of destination countries.

## 2.2 Destination country classes

Destination countries are grouped into three classes. The class determines which limits in Section 3 apply.

### Class A

| No. | Destination country |
|---:|---|
| 1 | Burkina Faso |
| 2 | Bolivia |
| 3 | Democratic Republic of the Congo (DRC) |
| 4 | Cameroon |
| 5 | Kenya |
| 6 | Lebanon |
| 7 | Mali |
| 8 | Myanmar |
| 9 | Mozambique |
| 10 | Niger |
| 11 | Nigeria |
| 12 | Nepal |
| 13 | Papua New Guinea |
| 14 | Somalia |
| 15 | Somaliland |
| 16 | South Sudan |
| 17 | Ukraine |
| 18 | Vietnam |
| 19 | Yemen |

### Class B

| No. | Destination country |
|---:|---|
| 1 | United Arab Emirates |
| 2 | Bangladesh |
| 3 | Burundi |
| 4 | Central African Republic |
| 5 | Republic of the Congo (Congo-Brazzaville) |
| 6 | Côte d’Ivoire |
| 7 | Djibouti |
| 8 | Eritrea |
| 9 | Ethiopia |
| 10 | Gabon |
| 11 | Guinea |
| 12 | Equatorial Guinea |
| 13 | Guinea-Bissau |
| 14 | Honduras |
| 15 | Kyrgyzstan |
| 16 | Cambodia |
| 17 | Kuwait |
| 18 | Liberia |
| 19 | Monaco |
| 20 | Madagascar |
| 21 | Mauritania |
| 22 | Philippines |
| 23 | Pakistan |
| 24 | Sudan |
| 25 | Sierra Leone |
| 26 | Chad |
| 27 | Togo |
| 28 | Tajikistan |
| 29 | Turkey |
| 30 | Uganda |
| 31 | Zimbabwe |

### Class C

The configuration states: **“Every country not listed here is Class C.”** The following Class C countries are visible in the supplied screenshot:

| No. | Destination country | No. | Destination country |
|---:|---|---:|---|
| 1 | Albania | 29 | Jamaica |
| 2 | Austria | 30 | Japan |
| 3 | Australia | 31 | Korea, Republic of |
| 4 | Azerbaijan | 32 | Kazakhstan |
| 5 | Belgium | 33 | Liechtenstein |
| 6 | Bulgaria | 34 | Sri Lanka |
| 7 | Bahrain | 35 | Lithuania |
| 8 | Benin | 36 | Luxembourg |
| 9 | Bermuda | 37 | Latvia |
| 10 | Brazil | 38 | Morocco |
| 11 | Botswana | 39 | Moldova |
| 12 | Canada | 40 | Mongolia |
| 13 | Switzerland | 41 | Malta |
| 14 | China | 42 | Malawi |
| 15 | Colombia | 43 | Mexico |
| 16 | Cape Verde | 44 | Malaysia |
| 17 | Cyprus | 45 | Netherlands |
| 18 | Czech Republic | 46 | Norway |
| 19 | Germany | 47 | New Zealand |
| 20 | Denmark | 48 | Poland |
| 21 | Dominican Republic | 49 | Portugal |
| 22 | Ecuador | 50 | Qatar |
| 23 | Estonia | 51 | Romania |
| 24 | Egypt | 52 | Serbia |
| 25 | Spain | 53 | Rwanda |
| 26 | Finland | 54 | Saudi Arabia |
| 27 | France | 55 | Sweden |
| 28 | United Kingdom | 56 | Singapore |
|  |  | 57 | Slovenia |
|  |  | 58 | Slovakia |
|  |  | 59 | Senegal |
|  |  | 60 | Thailand |
|  |  | 61 | Tanzania |
|  |  | 62 | United States |
|  |  | 63 | Uzbekistan |
|  |  | 64 | South Africa |
|  |  | 65 | Zambia |
|  |  | 66 | Georgia |
|  |  | 67 | Ghana |
|  |  | 68 | Gambia |
|  |  | 69 | Greece |
|  |  | 70 | Hong Kong |
|  |  | 71 | Croatia |
|  |  | 72 | Hungary |
|  |  | 73 | Indonesia |
|  |  | 74 | Ireland |
|  |  | 75 | Israel |
|  |  | 76 | India |
|  |  | 77 | Iceland |
|  |  | 78 | Italy |

> **Important classification rule:** The screenshot explicitly says that any destination country not listed in Class A or Class B is Class C. If a country is not visible in the screenshot, do not guess its class from geography or neighbouring countries. Check the live configuration or ask the relevant team.

---

# 3. Sending limits by destination class

The following figures are transcribed from the supplied sending-limits table. All amounts are in **SEK (Swedish Krona)**.

| Limit type | Class A | Class B | Class C |
|---|---:|---:|---:|
| Per transaction – non-cash payout | SEK 25,000 | SEK 50,000 | SEK 50,000 |
| Per transaction – cash payout | SEK 10,000 | SEK 25,000 | SEK 25,000 |
| Per cash payout, per beneficiary, per month | SEK 25,000 | SEK 50,000 | SEK 50,000 |
| New customers – per transaction for first 90 days | SEK 10,000 | SEK 10,000 | SEK 10,000 |
| Per customer, per day | SEK 25,000 | SEK 50,000 | SEK 50,000 |
| Per customer, per calendar month | SEK 50,000 | SEK 100,000 | SEK 150,000 |
| Per customer, per rolling 12 months | SEK 300,000 | **TBC** | **TBC** |

### How to interpret each limit

| Limit | What it controls | What the agent should check |
|---|---|---|
| Per transaction – non-cash payout | Maximum allowed for one non-cash payout transaction | Is the customer's requested amount higher than the single-transaction cap? |
| Per transaction – cash payout | Maximum allowed for one cash payout transaction | Is the customer sending through a cash collection/payout method? |
| Per beneficiary – cash payout – monthly | Maximum cash payout amount for one beneficiary within a month | Has this particular beneficiary already received cash payouts during the relevant month? |
| New customers – first 90 days | Maximum amount for an individual transaction during the customer's first 90 days | Is the customer still within their first 90 days? |
| Per customer – daily | Total sending allowed per customer in a day | How much has the customer already sent during the applicable day? |
| Per customer – calendar month | Total sending allowed per customer during the calendar month | How much has the customer already sent since the start of the current calendar month? |
| Per customer – rolling 12 months | Total sending allowed over a rolling 12-month period | What is the customer's cumulative sending amount during the relevant rolling period, and what is the approved class limit? |

### Important distinction: calendar month vs rolling 12 months

These are two different calculations.

- **Calendar month:** Activity within the current calendar month. It is not automatically the same as the last 30 days.
- **Rolling 12 months:** Activity across the relevant moving 12-month period. It is not necessarily reset at the beginning of January.

Agents should use the transaction history and the applicable system calculation. Do not estimate a rolling 12-month total from the current month's activity alone.

### Class B and Class C rolling 12-month limits

The supplied table shows **TBC** for Class B and Class C rolling 12-month limits. This guide therefore does not assign a numerical rolling 12-month cap to those classes.

**Verification required:** Confirm the current approved Class B and Class C rolling 12-month thresholds with the policy owner or relevant team before quoting a figure to a customer.

---

# 4. System error messages and what they mean

The following messages are shown in the supplied error-message screenshot. Agents should use the exact wording displayed to identify the limit involved.

| Limit identified by the system | Customer-facing system message | Agent interpretation |
|---|---|---|
| Per transaction – non-cash payout | `Non-cash payout limit reached.` | The requested non-cash transaction has reached or exceeded its single-transaction limit. |
| Per transaction – cash payout | `Cash payout limit reached.` | The requested cash payout transaction has reached or exceeded its single-transaction limit. |
| Per beneficiary – cash payout – monthly | `Monthly cash payout limit reached for this beneficiary.` | The beneficiary has reached the applicable monthly cash payout cap. Check the beneficiary's activity. |
| New customers | `Maximum amount reached for new customers.` | The new-customer transaction cap applies. Check whether the customer is within the first 90 days. |
| Per customer – daily | `Daily limit reached.` | The customer's daily sending allowance has been depleted. |
| Per customer – calendar month | `Monthly limit reached.` | The customer's calendar-month sending allowance has been depleted. |
| Per customer – rolling 12 months | `Yearly limit reached.` | The customer's rolling 12-month allowance has been reached. Follow the approved yearly-limit review process. |
| Somalia/Somaliland monthly cap | General message from the server | The screenshot does not provide a dedicated customer-facing error message for this cap. Investigate the applicable cap and system response; do not assume it is the ordinary monthly-limit error. |

> **Agent instruction:** Ask the customer to share the exact error message or a screenshot. Do not classify every message containing the word “limit” as a yearly limit.

---

# 5. How agents should investigate a limit complaint

This is the most important operational section of the guide. Follow the steps in order.

## Step 1 – Understand the customer's complaint

Start by asking the customer what happens when they attempt to send.

Useful questions:

1. What exact error message appears when you try to make the transfer?
2. Could you please share a screenshot of the error?
3. Which country are you sending money to?
4. What amount are you trying to send?
5. Are you sending to a bank account, mobile wallet or for cash collection?
6. Is this a new account, or have you successfully sent money before?

Do not immediately ask the customer to submit SOF documents. First establish what limit is being triggered.

**Suggested customer response:**

> Thank you for contacting us. I understand that you are experiencing an issue when trying to send money. To help us identify the exact limit affecting your transaction, could you please share the error message displayed on your screen, preferably together with a screenshot? Please also confirm the destination country and the amount you are trying to send.

## Step 2 – Identify the applicable destination class

Once the destination country is confirmed:

1. Check whether the sender's country is included in the enabled sender-country list.
2. Identify the destination country.
3. Confirm whether the destination is Class A, Class B or Class C.
4. Refer to the limit table in Section 3.

Do not use the customer's residence country as the destination class. The class is based on the **destination country**.

## Step 3 – Identify the type of payout

Establish whether the customer is sending through:

- Non-cash payout, such as a bank account or mobile wallet; or
- Cash payout, where the recipient collects cash.

This matters because the per-transaction limits differ between cash and non-cash payouts.

For cash payout, also check the beneficiary's monthly cash payout usage.

## Step 4 – Match the error to the correct limit

Use Section 4 to map the exact error to the limit type.

For example:

| Customer's error | Check this first |
|---|---|
| `Daily limit reached.` | Total customer sending for the applicable day |
| `Monthly limit reached.` | Total customer sending during the current calendar month |
| `Yearly limit reached.` | Total customer sending over the rolling 12-month period |
| `Cash payout limit reached.` | Cash payout single-transaction cap |
| `Non-cash payout limit reached.` | Non-cash single-transaction cap |
| `Monthly cash payout limit reached for this beneficiary.` | Cash payout total for that beneficiary in the month |
| `Maximum amount reached for new customers.` | First-90-days customer restriction |

## Step 5 – Check the customer's transaction history and calculate usage

Where the dashboard or available tools permit, review the customer's sending activity for the relevant period.

Record:

- Applicable class and limit.
- Relevant period.
- Total amount already used.
- Maximum permitted amount.
- Remaining allowance.
- Requested transaction amount.
- Whether the requested amount exceeds the remaining allowance.

Use the following calculation:

**Remaining allowance = Applicable limit − Amount already used**

Then compare the requested transaction amount with the remaining allowance.

**Example:** If the monthly limit is SEK 50,000 and the customer has already sent SEK 42,000:

`SEK 50,000 − SEK 42,000 = SEK 8,000 remaining`

If the customer attempts to send SEK 10,000, the request is SEK 2,000 above the remaining allowance.

Do not tell the customer that their yearly limit has been reached when the actual issue is a daily or monthly limit.

## Step 6 – Decide the correct action

| Finding | Correct agent action |
|---|---|
| Requested amount is above the per-transaction limit | Explain the applicable maximum for one transaction. Do not promise that splitting a transaction will be accepted; other cumulative limits may apply. |
| Daily allowance is depleted | Explain that the daily allowance has been reached and that the customer must wait for the next applicable daily reset. |
| Calendar-month allowance is depleted | Explain that the monthly allowance has been reached and that they must wait until the next calendar month, when the allowance resets, subject to the system's rules. |
| Beneficiary's monthly cash payout allowance is depleted | Explain that the restriction applies to that beneficiary's monthly cash payout allowance. |
| New-customer cap is triggered | Explain the first-90-days restriction and the applicable maximum transaction amount. |
| Rolling 12-month / yearly allowance is depleted | Follow the approved SOF and limit-review process in Section 7. |
| Error does not match the configured limits or usage does not explain it | Escalate with evidence for investigation. Do not guess or advise the customer to bypass the restriction. |

> **Critical:** If the customer has reached their daily or calendar-month limit, requesting SOF documents is not the first solution. Explain the limit and the applicable reset period. SOF documents should be requested only when the case qualifies for the relevant review process.

---

# 6. Daily, monthly and beneficiary limits

## 6.1 Daily limit

The daily limit is the maximum total amount a customer can send within the applicable day.

| Class | Daily limit |
|---|---:|
| Class A | SEK 25,000 |
| Class B | SEK 50,000 |
| Class C | SEK 50,000 |

**Agent handling:**

- Check the customer's total sending activity for the relevant day.
- Calculate the remaining daily allowance.
- If the daily allowance has been fully used, explain that the customer must wait for the next applicable daily reset.
- Do not request SOF documents simply because the daily limit has been reached.

The exact reset time and timezone are not specified in the supplied screenshots. Do not promise a precise reset hour unless confirmed by the system or policy owner.

## 6.2 Calendar-month limit

The calendar-month limit is the total amount a customer may send during the current calendar month.

| Class | Calendar-month limit |
|---|---:|
| Class A | SEK 50,000 |
| Class B | SEK 100,000 |
| Class C | SEK 150,000 |

**Agent handling:**

- Check the customer's sending activity from the beginning of the current calendar month.
- Subtract the amount already used from the applicable class limit.
- If the allowance is depleted, explain that the customer must wait until the next calendar month for the applicable monthly allowance to reset.
- Do not request SOF documents as a workaround for a depleted calendar-month allowance.

**Example:** A Class B customer has a monthly limit of SEK 100,000 and has already sent SEK 100,000 during the current calendar month. The customer has no remaining calendar-month allowance under this limit. The correct explanation is that the monthly allowance has been reached and the customer must wait for the next calendar-month reset.

## 6.3 Cash payout limit per beneficiary per month

This limit is applied to each beneficiary receiving a cash payout.

| Class | Monthly cash payout limit per beneficiary |
|---|---:|
| Class A | SEK 25,000 |
| Class B | SEK 50,000 |
| Class C | SEK 50,000 |

**Agent handling:**

- Confirm that the payout method is cash collection.
- Identify the beneficiary involved.
- Check the beneficiary's cash payout activity for the relevant month.
- Explain that the limit applies to the beneficiary, rather than automatically describing it as the customer's overall monthly sending limit.

## 6.4 New-customer restriction – first 90 days

The supplied configuration shows a maximum of **SEK 10,000 per transaction** for new customers during their first 90 days, across all three classes.

| Class A | Class B | Class C |
|---:|---:|---:|
| SEK 10,000 | SEK 10,000 | SEK 10,000 |

**Agent handling:**

- Check the customer's registration or account-start date using the approved system record.
- Establish whether the customer is still within the first 90 days.
- Explain that the restriction applies to each transaction during this period.
- Do not confuse this restriction with the customer's daily, calendar-month or rolling 12-month limit.

---

# 7. Rolling 12-month / yearly limit and SOF review

The system error shown for this limit is:

`Yearly limit reached.`

A rolling 12-month limit is different from a calendar-month limit. It considers the customer's sending activity over a moving 12-month period.

## 7.1 How agents should handle a yearly-limit complaint

1. Ask the customer for the exact error message.
2. Confirm the destination country and its class.
3. Check the customer's rolling 12-month sending activity, where available.
4. Confirm the applicable approved rolling 12-month threshold.
5. If the customer has reached the yearly threshold, follow the SOF review process approved by the relevant team.
6. Explain that submitting documents does not guarantee an increase; the relevant team must review and approve the request.

## 7.2 SOF document pathway: SEK 100,000 to SEK 300,000

The operational instruction provided for this guide is that when a customer reaches **SEK 100,000** against the applicable yearly threshold, the customer should be asked to provide Source of Funds (SOF) documents so that the relevant team can review a possible increase up to **SEK 300,000**.

**Agent handling:**

- First verify that the customer has reached the applicable yearly threshold, rather than a daily or calendar-month cap.
- Request the required SOF documents in line with the approved KYC/Compliance process.
- Forward the documents to the relevant team for review.
- Do not tell the customer that the limit has already been increased.
- Do not promise approval or a completion date.
- Advise the customer that any increase is subject to the relevant team's assessment and approval.

### Important policy verification before publication

The supplied limit screenshot lists the rolling 12-month limit as:

- **Class A:** SEK 300,000
- **Class B:** TBC
- **Class C:** TBC

The separate operational instruction for this guide describes a SEK 100,000 threshold and a possible increase to SEK 300,000. These two pieces of information do not, by themselves, establish exactly which destination classes or customer profiles the SEK 100,000-to-SEK 300,000 pathway applies to.

**Verification required:** The policy owner / Compliance team must confirm the applicability of the SEK 100,000 SOF trigger and the SEK 300,000 post-review threshold for each relevant class before agents use these figures as a universal yearly-limit rule. Until confirmed, agents must not quote a Class B or Class C rolling 12-month cap as fact.

## 7.3 What is Source of Funds (SOF)?

Source of Funds documents help the relevant team understand where the customer's money comes from. Agents should request only the documents required by the approved KYC/Compliance process and should not independently decide whether evidence is sufficient.

Examples of acceptable evidence must be taken from the current internal KYC guidance. Do not invent or promise a document type that has not been approved for the customer's case.

**Suggested customer response:**

> Thank you for contacting us. Our records indicate that your account may have reached the applicable yearly sending limit. To allow the relevant team to review your sending limit, please provide the requested Source of Funds documents. Once received, we will forward them to the relevant team for assessment. Please note that any limit increase is subject to review and approval.

---

# 8. Currency conversion and customer communication

## 8.1 Why currency conversion matters

The sending-limit configuration is displayed in **SEK**, but customers send money from and to different countries using different currencies.

Agents must not simply tell every customer that they can send “SEK 25,000” or “SEK 50,000” without considering the currency relevant to the customer's transfer.

When explaining the limit, convert the SEK threshold into the appropriate currency using the **approved exchange rate or rate source available at the time of the enquiry**.

Examples of destination currencies may include:

| Destination | Currency to consider |
|---|---|
| Kenya | Kenyan Shilling (KES) |
| Somalia | Somali Shilling (SOS) or the payout currency supported for the selected method |
| South Sudan | South Sudanese Pound (SSP) or the payout currency supported for the selected method |
| Ethiopia | Ethiopian Birr (ETB) |
| Uganda | Ugandan Shilling (UGX) |
| United Kingdom | Pound Sterling (GBP) |
| United States | US Dollar (USD) |

The payout currency may depend on the corridor and payout method. Always verify the currency displayed for the actual transaction.

## 8.2 Conversion method

Use the approved rate to convert the SEK limit into the currency you need to explain.

If the approved rate is expressed as:

`1 SEK = X units of the relevant currency`

Then:

`Customer-facing equivalent = SEK limit × X`

For example, if the applicable limit is SEK 25,000, multiply SEK 25,000 by the approved exchange rate for the relevant currency.

**Do not use an invented, outdated or personal exchange rate.** Exchange rates change, and the actual transaction rate may differ from a general online rate.

## 8.3 Explain both the limit and the customer's remaining allowance

Where possible, tell the customer:

1. The applicable limit.
2. How much they have already used.
3. How much remains.
4. The equivalent in the relevant currency.
5. Whether they need to wait for a reset or submit documents for a review.

**Suggested customer response:**

> Thank you for your patience. The sending limit applicable to your destination country is based on the relevant country class. After reviewing your sending activity, we can see that you have used [amount used] of the applicable [daily/monthly] allowance. This leaves [remaining amount] available. We have converted the amount into [currency] using the applicable exchange rate to make it easier for you to understand.

Replace all bracketed fields with verified information before sending.

---

# 9. Worked examples

The examples below are for agent training. They use the SEK limits in the supplied configuration and are not substitutes for checking the customer's actual transaction history.

## Example 1 – Customer has reached the daily limit

**Scenario**

A customer sending to a Class A destination contacts support and says:

> “I am trying to send money, but the application says Daily limit reached.”

**Applicable limit:** SEK 25,000 per customer per day.

Assume the customer has already sent SEK 25,000 during the applicable day.

Calculation:

`SEK 25,000 daily limit − SEK 25,000 used = SEK 0 remaining`

**Correct action:**

- Explain that the daily allowance has been fully used.
- Advise the customer to wait until the next applicable daily reset.
- Do not request SOF documents for this daily-limit issue.

## Example 2 – Customer has reached the monthly limit

**Scenario**

A Class B customer reports:

`Monthly limit reached.`

**Applicable limit:** SEK 100,000 per calendar month.

Assume the customer has already sent SEK 100,000 during the current calendar month.

Calculation:

`SEK 100,000 monthly limit − SEK 100,000 used = SEK 0 remaining`

**Correct action:**

Explain that the calendar-month allowance has been reached and that the customer must wait until the next calendar month for the allowance to reset. Do not request SOF documents simply to bypass the monthly limit.

## Example 3 – Customer is attempting to send above the per-transaction limit

**Scenario**

A customer sending to a Class A destination is trying to send an amount above SEK 25,000 using a non-cash payout method.

**Applicable limit:** SEK 25,000 per non-cash transaction.

**Correct action:**

Explain the maximum permitted amount for one transaction in the relevant customer-facing currency. Do not promise that dividing the amount into multiple transactions will work, because daily, monthly and rolling limits may still apply.

## Example 4 – Customer reaches the cash payout beneficiary limit

**Scenario**

A customer receives the error:

`Monthly cash payout limit reached for this beneficiary.`

The destination is Class A.

**Applicable limit:** SEK 25,000 per beneficiary per month for cash payout.

**Correct action:**

Check the cash payout activity for the specific beneficiary. Explain that the beneficiary has reached the applicable monthly cash payout allowance. Do not incorrectly tell the customer that their overall customer monthly limit has necessarily been reached.

## Example 5 – Customer reaches the yearly limit

**Scenario**

A customer reports:

`Yearly limit reached.`

**Correct action:**

- Confirm the destination class.
- Check the rolling 12-month sending total and applicable approved threshold.
- If the case qualifies for the SOF review pathway, request the required documents.
- Forward the documents to the relevant team.
- Explain that an increase is subject to review and approval.

Do not treat a yearly-limit case as a monthly-limit case, and do not promise that the limit will be increased to SEK 300,000 before approval.

---

# 10. Escalation guidance

Escalate a case when the system message, transaction history and configured limits do not align, or when the relevant limit is not confirmed.

Include the following information in the escalation:

| Required information | What to provide |
|---|---|
| Customer reference | Approved customer identifier (do not include unnecessary personal data) |
| Sender country | Country the customer is sending from |
| Destination country | Country the customer is sending to |
| Destination class | Class A, B or C |
| Payout method | Cash or non-cash; include the specific method if relevant |
| Requested amount | Amount and currency |
| Exact error | Copy the full system message |
| Evidence | Screenshot, if available and permitted |
| Relevant limit | Per transaction, daily, monthly, beneficiary monthly or rolling 12 months |
| Usage calculation | Applicable cap, amount used and remaining allowance |
| Investigation | Checks already completed and their results |
| Requested action | Clarification, technical investigation or policy review |

### Escalate when:

- The customer receives a limit error but their recorded usage is below the applicable threshold.
- The destination country is not clearly classified in the available configuration.
- The Class B or Class C rolling 12-month threshold needs confirmation.
- The Somalia/Somaliland monthly cap returns a generic server message and the applicable calculation is unclear.
- The error message does not match the limit being enforced.
- The dashboard does not show enough information to calculate the customer's usage.
- A limit increase or SOF review requires a decision from the relevant team.

**Never advise customers to create multiple accounts, change countries, use another person's details or otherwise bypass a sending restriction.**

---

# 11. Agent checklist

Use this checklist before responding to any customer who reports a sending-limit issue.

- [ ] I have asked for the exact error message.
- [ ] I have requested a screenshot where useful and permitted.
- [ ] I have confirmed the sender country.
- [ ] I have confirmed the destination country.
- [ ] I have identified the destination class.
- [ ] I have confirmed whether the payout is cash or non-cash.
- [ ] I have identified the exact limit associated with the error.
- [ ] I have checked the customer's relevant transaction history.
- [ ] I have calculated the amount used and remaining allowance.
- [ ] I have distinguished a daily limit from a calendar-month or rolling 12-month limit.
- [ ] I have checked whether a cash payout beneficiary limit or first-90-days restriction applies.
- [ ] I have converted the relevant SEK amount into the appropriate customer-facing currency using an approved rate.
- [ ] I have requested SOF documents only if the case qualifies for the approved yearly-limit review process.
- [ ] I have avoided promising a limit increase or a specific review completion date.
- [ ] I have escalated any unclear or inconsistent case with the required evidence.

---

# 12. Quick reference

## Limits at a glance

| Limit | Class A | Class B | Class C |
|---|---:|---:|---:|
| Non-cash – per transaction | SEK 25,000 | SEK 50,000 | SEK 50,000 |
| Cash – per transaction | SEK 10,000 | SEK 25,000 | SEK 25,000 |
| Cash – per beneficiary per month | SEK 25,000 | SEK 50,000 | SEK 50,000 |
| New customer – per transaction, first 90 days | SEK 10,000 | SEK 10,000 | SEK 10,000 |
| Customer – per day | SEK 25,000 | SEK 50,000 | SEK 50,000 |
| Customer – per calendar month | SEK 50,000 | SEK 100,000 | SEK 150,000 |
| Customer – rolling 12 months | SEK 300,000 | TBC | TBC |

## Error-to-action at a glance

| Error message | First action |
|---|---|
| `Non-cash payout limit reached.` | Check the non-cash per-transaction cap. |
| `Cash payout limit reached.` | Check the cash per-transaction cap. |
| `Monthly cash payout limit reached for this beneficiary.` | Check that beneficiary's monthly cash payout total. |
| `Maximum amount reached for new customers.` | Check the first-90-days restriction. |
| `Daily limit reached.` | Check daily usage; advise waiting for the next applicable daily reset if depleted. |
| `Monthly limit reached.` | Check calendar-month usage; advise waiting for the next calendar month if depleted. |
| `Yearly limit reached.` | Check rolling 12-month usage and follow the approved SOF review pathway if eligible. |
| Generic Somalia/Somaliland server message | Investigate the applicable monthly cap; escalate if unclear. |

## The five rules every agent must remember

1. **Ask for the exact error first.** Never assume which limit the customer has reached.
2. **Check the destination class.** Class A, B and C have different limits.
3. **Calculate before advising.** Check the applicable period, amount used and remaining allowance.
4. **Do not request SOF for every limit error.** Daily and calendar-month limits generally require the customer to wait for the applicable reset, not submit SOF documents.
5. **Convert SEK into the relevant currency.** Explain the applicable limit and remaining allowance in a currency the customer can understand, using an approved exchange rate.

---

## Source and policy notes

This guide has been prepared from the country-classification screenshot, sending-limit table, system error-message table and operational instructions supplied for the document.

- Jira reference: [PRE-936 – Interim Sending Limits](https://talkremit.atlassian.net/browse/PRE-936)
- The Jira page could not be independently read during preparation. The guide therefore does not claim to reproduce any additional Jira comments, acceptance criteria or decisions.
- Class B and Class C rolling 12-month limits are shown as **TBC** in the supplied limit table.
- The SEK 100,000 SOF trigger and possible increase to SEK 300,000 were supplied as an operational instruction, but their applicability across destination classes requires confirmation against the approved policy.
- The exact daily reset time, timezone, exchange-rate source and detailed Somalia/Somaliland monthly-cap calculation were not provided in the screenshots. Agents should verify these through the approved internal systems or relevant policy owners.
- If the live configuration or approved policy changes, update this README before continuing to use the old figures.

**End of guide.**
