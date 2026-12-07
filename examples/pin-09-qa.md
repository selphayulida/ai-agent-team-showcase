# Worked example: pin-09 through QA

A Pinterest pin for the 2027 Planner & Journal bundle, taken through the QA
gate in November 2026. This is what the independent QA checkpoint was for.

## Round 1 — 24 Nov 2026: NOT YET, 6/10

Nina's QA scored the pin 6/10, verdict NOT YET, with 5 MUST FIX items:

1. Price shown without the discount-code context.
2. Mockup text about 5px — unreadable on a phone.
3. "2027" cut off on the cards.
4. Riviera design's right edge cut off.
5. Grey #6F675E off-palette — change to INK/maroon.

She also caught, in the same round, that the affiliate copy was missing its
commission disclosure — fixed by Editorial the next morning.

## Revision — 26 Nov 2026

Kai revised the pin and verified it with an automated render check
(Playwright): 7 of 8 checks passed. The only failure was a single pixel of the
old mockup colour (#F4EEE6).

## Round 2 — 26 Nov 2026: READY, 9/10

Nina's re-QA scored the revised pin 9/10, verdict READY, with no MUST FIX.

## What this shows

The gate worked as designed: a second pair of eyes with a scoring bar and
blocking fixes, independent of the manager who commissioned the work. The
first version did not ship; the fixed version did.
