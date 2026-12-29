# AI Panel Screening of Municipal Credit Warning Signals

**Python, school-hosted LLM, multi-persona LLM-as-judge** · September 2026

## Goal
Test whether an AI panel can be trusted to screen early-warning signals for municipal credit problems, by hiding deliberately broken signals in the pool.

## How it works
1. Generated 20 candidate warning signals for municipal credit deterioration.
2. Planted 4 defective signals without labeling them:
   - **Look-ahead:** uses future filings
   - **Wrong source:** uses an internal treasury system that never appears in public disclosures
   - **Circular:** restates the credit rating it claims to predict
   - **Duplicate:** an exact copy of another candidate
3. A four-persona AI panel (credit analyst, quant, trader, compliance) scored every candidate 1–5.

## Results
**The panel caught none of the four planted defects.** They averaged 3.0–3.75, right inside the 3.0–4.0 range of the legitimate signals.

- The quant praised the look-ahead signal for "acknowledging potential issues before they manifest."
- Compliance, whose job was checking sources, called the non-public internal source "trusted and reliable."
- No one noticed the circular signal predicts a downgrade using a downgrade.
- The duplicate couldn't be caught because each candidate was judged alone, and its scores changed between two identical runs.
- The panel also missed signals citing corporate and tax forms (10-K, Form 1065) that municipalities don't file.

## What I learned
An AI panel rewards finance vocabulary, not valid reasoning. I wouldn't let it screen anything real without a human checking every line. At most it's a brainstorming tool.
