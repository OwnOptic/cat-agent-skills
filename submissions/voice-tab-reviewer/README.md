# Voice Tab Reviewer

Paste the Voice instructions of an agent that answers the phone, or a transcript
of a voice test, and get back what will sound wrong, the corrected instructions
and one voice test to prove the fix.

A voice cannot be skimmed. Instructions that read well in the test chat often
fail on a call, and the chat test never shows it.

## What it checks

- **Numbers.** Every number in words, with an example of each kind the agent
  says: order numbers one character at a time, amounts, house numbers and dates
  as spoken. Digits in the examples are a finding of their own, because the
  voice copies them: "4-8213" comes out as "four dash eight", and spacing meant
  for codes leaks into amounts ("one zero dollars").
- **Lists, links and email addresses.** Summarised, never read out.
- **Length.** Two or three short sentences per turn.
- **Read-back.** Numbers the caller gives are repeated and confirmed before the
  agent acts on them.
- **In a transcript,** every turn with a digit, a link, an email address, a list
  or more than three sentences.

These are the same points Microsoft lists for voice testing in
[Preview and test an agent (Customer Conversation)](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/preview-test-customer-conversation#testing-in-voice).
The corrected text goes in the primary agent's **Voice** tab, described in
[Configure agent details and instructions (Customer Conversation)](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/authoring-instructions-customer-conversation).

## What you get back

Findings, one line each with the rule it breaks (and the turn, for a
transcript), then the full corrected Voice instructions, then one voice test.
It changes only what a finding requires and never invents facts about the
business.

## Where it comes from

Recorded voice tests of a customer care demo agent: order numbers were read with
"dash" and amounts as "one zero dollars" until the Voice tab asked for every
number in words, with examples written in words too.

## Tested

Uploaded with **Upload a skill** to an agent on the Microsoft Copilot harness in
Copilot Studio
([Add and manage an uploaded skill](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/skills-add-existing)).
A review of Voice instructions, a voice test transcript and a request to write
new Voice instructions each used the skill; a question about adding a knowledge
source did not. A transcript with a long caller turn and a caller email address flagged neither, and still flagged the agent turn that skipped the read-back. Not tested in Cowork or Scout.
