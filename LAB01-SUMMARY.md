# Lab 01 · Git in practice: summary

<!--
How to fill this in
- Replace every TODO. `./scripts/check.sh summary` lists the ones you missed.
- Paste REAL output from your terminal inside the ```text blocks. Trim long output, but don't edit it.
- "In your own words" answers: 2 to 4 sentences that explain why, not only what.
- Commit this file as you go, with a message such as: docs(summary): add step 2
-->

- **Name:** H Swathi Shenoy
- **ID:** 261100660009
- **Repository:** https://github.com/Swathi04705/cce5051-lab01-261100660009
- **Git version:** git version 2.50.1 (Apple Git-155)

---

## Step 1 · Commits that tell a story

**`git log --oneline` after step 1:**

- 075a2b3 Merge branch 'main' of https://github.com/Swathi04705/cce5051-lab01-261100660009
- 8e44228 Update LAB01-SUMMARY.md
- 3c468d6 chore: ignore env files
- 41e92e0 feat(events): add the open source sprint
- 7bd279c fix(events): correct the hackathon title
- 798da88 Initial commit

**`git diff` and `git diff --staged` both showed something different. In your own words, what does each one compare?**
git diff compares the changes in the working directory with the staging area. It shows changes that have not been staged yet.

git diff --staged compares the staged changes with the last commit. It shows the changes that are ready to be committed.

## Step 2 · A commit hook the whole team shares

**What the hook did with each message** (write *accepted* or *refused*, and the reason it printed):

| Message | Result |
|---|---|
| `added new event` | Refused – invalid Conventional Commit format |
| `Feat: add an event` | Refused – type must be lowercase |
| `feat(events): add a long list of every single event that the cloud club is planning for this term` | Refused – 97 characters, exceeds 72-character limit |
| `fix(events): sort events by day` | Accepted – valid format and length |

**`git ls-files -s .githooks`:**

100755 1e70b3029102c60c89f484dfe6c82529881b99f9 0 .githooks/commit-msg
100755 a579e755fe43c7d890ba6e888ed643473e7fe1bd 0 .githooks/pre-commit

**In your own words: why does a teammate who clones your repository not get your hooks automatically, and what one command do they need to run?**

Git hooks are not automatically activated when a teammate clones a repository because the core.hooksPath setting is stored in the local .git/config file and is not shared through GitHub. They need to run git config core.hooksPath .githooks once to activate the shared hooks.

## Step 3 · A teammate pushes first

**The error `git push` printed when it was rejected:**

! [rejected] main -> main (fetch first)
error: failed to push some refs
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes.

**The conflict as Git left it in `events.py` (with the marker lines):**
<<<<<<< HEAD
    ("Thu", "Placement talk"),
=======
    ("Wed", "Placement talk, 10 am, Room 101"),
>>>>>>> b98f1e83c70e8044fc69299480dd4aedd9a29e32

**`git log --oneline --graph -5` after you pushed the merge:**

*   5cb95ad (HEAD -> main, origin/main, origin/HEAD) Merge branch 'main' of https://github.com/Swathi04705/cce5051-lab01-261100660009
|\
| * b98f1e8 feat(events): add time and room for the placement talk
| * 7cf0e3c Update LAB01-SUMMARY.md
| * 442836d Update LAB01-SUMMARY.md
| * 74a7d17 Update LAB01-SUMMARY.md

**In your own words: why was your push rejected, and why did `git pull` stop with a conflict instead of merging on its own?**

The push was rejected because the remote repository contained a commit from my teammate that was not present in my local branch. During git pull, Git found that both branches had modified the same line in events.py differently. Since Git could not automatically decide which change to keep, it stopped with a merge conflict. I resolved it manually by combining both changes into Thursday's placement talk with the time (10 am) and room (Room 101).

## Step 4 · A pull request

**Link to your merged pull request:** https://github.com/Swathi04705/cce5051-lab01-261100660009/pull/1

**Who reviewed it, and what did they ask for?** 
I reviewed my own pull request because I was working alone. I added a review comment asking for a docstring explaining what the count() function returns. I then added the docstring:"""Return the number of events."""
I replied to the review comment and resolved the conversation.

**`git log --oneline --graph -5` on main after `git pull`:**

*   6d0eea5 (HEAD -> main, origin/main, origin/HEAD) Merge pull request #1 from Swathi04705/feature/count
|\
| * d439264 docs(events): explain what count returns
| * 94c4d7c feat(events): show how many events there are
|/
* 21bb2f7 Update LAB01-SUMMARY.md
*   5cb95ad Merge branch 'main' of https://github.com/Swathi04705/cce5051-lab01-261100660009

## Step 5 · A release, and which workflow you used

**`git show v1.0.0 --stat` (first 12 lines are enough):**

tag v1.0.0
Tagger: Swathi Shenoy <swathishenoy004@gmail.com>
Date: Fri Dec 11 22:13:15 2026 +0530

Release 1.0.0

commit e25524c607d67622a0cc1b9176147c8db18c53cc (HEAD -> main, tag: v1.0.0, origin/main, origin/HEAD)

**Which workflow did this repository follow today: trunk-based development, GitHub flow or GitFlow? Give two facts from your history that show it.**
-I followed GitHub Flow, a simple form of trunk-based development.
-I used main as the long-lived branch and created a short-lived feature branch named feature/count.
-I merged the feature branch into main through a pull request after reviewing and updating the code. I then created the v1.0.0 release tag on main.

**A team ships a desktop app once every three months, and shops keep using old versions for a year. Which workflow would you choose for them, and why?**
-I would choose GitHub Flow if the team maintains one actively developed version of the desktop application. It supports short-lived branches, code reviews through pull requests, and frequent integration into main. If the team needs to maintain multiple supported versions, GitFlow could be more suitable because it provides separate release branches.

## Step 6 · Self-check

**Output of `./scripts/check.sh all`:**

```text
TODO
```

---

## If you finished early (optional)

<!-- Delete this section if you did not do it. -->

**Stretch A · main is protected. The error a direct `git push` to main printed:**

```text
TODO
```

**Stretch B · the commit `git revert` made, and why revert suits a branch others already pulled:**
TODO

## Use of AI tools

<!-- Say which tool you used and for what, or write "None". -->
TODO
