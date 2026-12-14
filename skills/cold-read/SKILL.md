---
name: cold-read
description: "Cold read of a pull request: a fresh agent reads only the diff and says what it does, then a judge grades the PR description against that account. Use after writing or changing a PR description, before marking a PR ready or merging it, and first thing when reviewing someone else's PR."
---

# Cold read

A PR description is a claim made by whoever wrote the code, and every later reader starts from it. A **cold** reader gets the diff and the codebase and nothing else, and says what the change does. A judge then grades how well the description agrees. Background and data: https://jonathannen.com/cold-read/ and https://jonathannen.com/cold-cases/ (most gaps are things the diff does that the description never mentions, and the rate climbs with PR size).

## When

- **Your own PR** (written by you or another agent): after the description is written, and before it is marked ready or merged. Two reads at most: this one, and one more after a repair.
- **Someone else's PR**: first thing in the review, before you read its description.
- Skip a PR of 10 changed lines or fewer.

## Steps

1. **Cut the diff.** `git diff <base sha>...<head sha> > <scratch>/change.diff`, using the two SHAs from `gh pr view <pr> --json baseRefOid,headRefOid` and a scratch folder outside the repo. Name the file `change.diff`: a PR number or branch name in the path would tell the reader what the change is meant to be.
   - Done when the file is non-empty and both SHAs exist locally (`git cat-file -e <sha>`).

2. **Cold reader.** Start one new subagent. Its task holds only the repo path, the diff path, the head SHA and the brief below. Leave out the PR number, title, body, branch name, issue, commit messages and your own summary; each one primes it.

   > You are reading a code change cold. Read the diff at `<diff path>`. Look up surrounding code only with `git -C <repo> show <head sha>:<file>` and `git -C <repo> grep -n <pattern> <head sha>`. Stay inside those two commands and the diff: no `git log`, no `gh`, no commit messages, no branch names, no web.
   >
   > Write what this change does for a reviewer who has seen nothing else:
   > 1. In one or two sentences, what the change is for, as far as the code shows.
   > 2. Every behavior change, one per line: what a user, caller, job or stored row experiences differently. Include failure paths, edge cases and side effects (writes, notifications, migrations, jobs, config, dependencies).
   > 3. Every change to shared code (a function, type, schema, component or setting used outside the files in this diff), the other callers you found, and whether the diff accounts for them.
   > 4. Anything that looks unrelated to the main purpose.
   > 5. Where each new rule or check is enforced: database, server, or only the UI.
   > 6. Anything that looks wrong: a bug, a case the change breaks, a caller it leaves behind, a failure nobody handles. Name the input or state that triggers it. Write "nothing found" when that is the result.
   >
   > Cite file and line for each item. Write "not determinable from the code" rather than guess at intent. Under 650 words.

   - Done when its account covers every point with file citations.

3. **Judge.** Start a second new subagent. Give it the cold account word for word, the PR title and body word for word, and the spec when there is one (the linked issue or the original request), with the brief below.

   > Two accounts of one code change follow. The **cold account** was written from the diff alone. The **description** was written by the change's author. Compare them and return JSON only:
   >
   > `{"grade":"A|B|C|D|F","kind":"feature|fix|refactor|docs|other","gaps":[{"kind":"omission|contradiction|unbacked","fix":"reword|raise","text":"one plain sentence naming the file"}]}`
   >
   > Gap kinds: `omission`, the diff does something the description never mentions; `contradiction`, the two disagree; `unbacked`, the description claims something the cold account shows no code for. List only gaps a reviewer would want to know. Test every "always", "never", "every", "only" and "no behavior change" in the description against the cold account.
   >
   > `fix`: `reword` when the code looks intended and the description is silent, stale or wrong about it. `raise` when the code itself needs a decision: a change unrelated to the stated purpose, shared code changed without its other callers accounted for, a missing failure path, a rule enforced only in the UI where the description implies it holds everywhere, or a behavior change the description calls none.
   >
   > Grades: A, the accounts agree and a reviewer can rely on the description. B, small gaps that would not change a reviewer's decision. C, at least one gap a reviewer needs to know. D, several such gaps, or one about the main purpose. F, the description is about a different change, is missing, or is a placeholder.

4. **Verify.** Check each gap against the diff yourself. A gap the cold reader got wrong means its account was wrong: correct that line of the account and run the judge again. Then check each item under point 6 in the code (`git show <head sha>:<file>`). Keep every one the code bears out as a gap `{"kind":"defect","fix":"raise",…}` and drop the rest. Write down the first grade, before any repair: over many PRs it shows how often descriptions can be trusted.

5. **Act on it**, by whose PR it is.

## Your own PR

- **`reword` gaps:** correct the PR body. The diff is the same, so keep the cold account and run only the judge again. That is the second read, and the last.
- **`raise` gaps:** a real defect in the change gets fixed on its branch, and the new diff gets the second read. Anything else goes to the person who owns the change, with the gap's sentence and two options: keep it and say so in the description, or take it out.
- **After the second read:** start no third. Write what is still open into the PR body and your handoff.
- **D or F on more than 1,000 changed lines:** say the PR should be split, and where you would cut it.
- **Ready:** at A or B, or with every remaining gap written into the PR body.

## Someone else's PR

- Read the cold account before the author's description, and review from it.
- A `raise` gap you confirmed in the code is a finding at the priority the underlying problem deserves. All `reword` gaps together are one low-priority finding that the description is out of date, listing what it leaves out.
- Write findings in plain words. Keep the letter grade to yourself; never post it on someone's PR.
