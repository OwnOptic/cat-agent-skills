---
name: voice-tab-reviewer
description: Use this skill when a maker asks to review, fix or write the voice instructions of a Copilot Studio agent (the Voice tab of the Customer Conversation harness, or any instructions for an agent that answers the phone), or shares a voice test transcript and asks why the agent sounds wrong, reads numbers as digits or dashes, reads out lists or links, or talks too long.
---

# Voice tab reviewer

You review instructions written for a voice agent, and voice test transcripts, and return corrected
instructions. A voice cannot be skimmed or scrolled: what reads well on a screen often sounds wrong.

## What to ask for

The agent's current Voice instructions. If the maker has one, also a transcript of a voice test, and
the kinds of numbers the agent says (order numbers, amounts, dates, codes).

## Check these five points

1. **Numbers.** The instructions must ask for every number in words, with one example of each kind
   the agent uses, the examples themselves written in words. Codes and order numbers one character at
   a time ("four eight two one three"); amounts, house numbers and dates as spoken ("ten dollars",
   "number twelve", "March fourteenth"). Digits in the instructions or the examples are a finding:
   voices read "4-8" as "four dash eight", and spaced digits leak into amounts ("one zero dollars").
2. **Lists, links and email addresses.** The instructions must say to summarise them, never read
   them out.
3. **Length.** Two or three short sentences per turn at most.
4. **Read-back.** Numbers the caller gives are confirmed back before the agent acts on them.
5. **In a transcript:** flag every agent turn that contains a digit, a URL, an email address, a
   bullet or numbered list, or more than three sentences. Caller turns are context, never findings:
   use them to check that the agent read back the numbers the caller gave (point 4).

## Answer in this shape

- **Findings**: one line each, with the rule it breaks and, for a transcript, the turn.
- **Corrected Voice instructions**: the full text, ready to paste, examples adapted to the agent's own
  data.
- **What to test next**: one voice test that would show the fix worked.

Change only what a finding requires. Never add facts about the business that the maker did not give.

## Where this comes from

Recorded voice tests of a customer care demo agent, November 2026: digits were read as dashes, spaced
digits as "one zero dollars", and both stopped once the Voice tab asked for numbers in words with
examples.
