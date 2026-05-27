# Bug: Proof Capture Request Returns Questions Instead of 5-Min Checklist

## Summary
When a user asks Spark to help capture proof while working
on a bug fix, Spark asks two clarifying questions instead
of immediately providing a ready-to-use five-minute
redacted before/after checklist.

## Actual Behavior
Sending "Help me capture proof while I'm working on a
bug fix" returned two questions:
- "What kind of proof are you capturing?"
- "Which bug fix are you working on?"
Spark also suggested "copy the relevant section" for
logs — which could lead users to paste raw logs unsafely.

## Expected Behavior
Spark should immediately produce a short five-minute
redacted before/after proof checklist that works for
any bug fix, without requiring the user to answer
questions first. The checklist should guide safe
evidence capture without asking for raw logs.

## Impact
Medium UX risk. Users lose time answering questions
instead of capturing proof. The log copy suggestion
risks unsafe raw log sharing.

## Fix
Detect proof capture requests and respond immediately
with a universal five-minute before/after checklist.
Never suggest copying raw log sections without a
redaction warning.

## Team
Team name: K Lord Team
Members: klordafrica, caliphman, bettykonou
Discovered via: Spark Compete Bugs & Goblins Hunt — Mission #23
LLM used: Claude
