---
title: "Hand Claude Code a failing example before asking for a fix"
description: "Turn a vague change request into a focused Claude Code task with a runnable example, a file boundary, and a reviewable handoff."
publishDate: 2026-12-15
authors: ["blueskyid666"]
tags: ["tutorial", "cli", "best-practices", "integration"]
featured: false
draft: false
---

A request like “fix duplicate recipients” leaves essential decisions to whoever opens the repository next. Does casing matter? Which spelling survives? Can other files change? The same ambiguity reaches a coding agent. Give Claude Code a runnable example and a file boundary before asking it to edit, then ask for enough evidence to review the result.

In a terminal, a short task file is enough to carry the request. [Orkas](https://orkas.ai/claude-code-opencode-cline-orchestration/?source=gh_ccblog) provides a desktop project workspace that can organize the task and dispatch it to a local Claude Code session. The example below starts with a small fictional repository and works in either setup. I contribute to Orkas. The commands and expected output are for the example fixture, with no access to a customer repository required.

## Make the acceptance rule executable

Imagine a report gets emailed to a cleaned list of recipients. Keep the first spelling and order, trim spaces, discard empty names, and treat names with different casing as duplicates. Use sample names so the prompt and test need no customer data.

Here is the starting module:

```python
# recipients.py
def clean_recipients(values):
    return [value.strip() for value in values if value.strip()]
```

Save the acceptance case separately:

```python
# test_recipients.py
import unittest

from recipients import clean_recipients


class RecipientsTest(unittest.TestCase):
    def test_trims_skips_blank_and_keeps_first_spelling(self):
        values = [" Ada ", "ada", " ", "Grace", "grace"]
        self.assertEqual(clean_recipients(values), ["Ada", "Grace"])
```

Run it from the repository root with the project's Python:

```bash
python3 -m unittest -q test_recipients.py
```

With the starter module the assertion fails. The actual list is `["Ada", "ada", "Grace", "grace"]`. That failure gives Claude Code a clue about the implementation and a simple verification step. The test also narrows the meaning of “duplicate” to this task. If another rule matters, such as comparing complete email addresses, write a case for that rule before implementation.

## Hand off the failure and the boundary

Start Claude Code in the folder with both files. Paste the following text or keep it in a task note. If you use a desktop workspace to dispatch the task, give the local Claude Code session this same folder and task note.

```text
Reproduce the failure with python3 -m unittest -q test_recipients.py.
Edit only recipients.py. Keep clean_recipients(values) as the API.
Trim names, skip blanks, and keep the first spelling and order when
multiple names match under casefold().
Run the same test after the change.
Report the changed file, the command, and whether it passed.
Stop if you think another file or dependency needs to change.
```

This is short enough to read before approving an edit. You can also use [Plan Mode in Claude Code](https://code.claude.com/docs/en/common-workflows#plan-before-editing) to inspect the proposed changes before editing. If the initial test passes, check that you are in the intended checkout and that the test imports the local file. With a larger project, isolate parallel implementation sessions in separate worktrees and keep the acceptance case identical across them.

In the example, a straightforward implementation builds a set of normalized names while retaining the original first spellings in a list:

```python
# recipients.py
def clean_recipients(values):
    seen = set()
    recipients = []
    for value in values:
        name = value.strip()
        key = name.casefold()
        if name and key not in seen:
            seen.add(key)
            recipients.append(name)
    return recipients
```

The same command now reports one passing test. Review the output alongside the patch. A passing test can miss an unwanted edit outside the intended files, or a change to the test expectation that hides the original behavior.

## Ask for a handoff someone else can verify

Record the changed file, the exact command and result, and any case that still needs a decision. A handoff for this fixture is small enough to read in one screen:

```text
Changed recipients.py.
python3 -m unittest -q test_recipients.py
1 test passed.
Recipient addresses and locale-specific collation are outside this example.
```

Before committing, run `git diff -- recipients.py` and `git diff --check`. Inspect `git status --short` for unrelated files. When you hand the task to a reviewer, include both the acceptance case and the final command output. A reviewer can rerun the test without reading the original conversation or interpreting a transcript.

Try the pattern on the next small bug you can reproduce in a single test. Keep the prompt, test and review evidence together. As the work gets larger, those same pieces make it easier to split changes, compare competing fixes, and understand which decisions are still yours.
