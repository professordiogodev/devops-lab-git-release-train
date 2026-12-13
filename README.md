<p align="center"><img src="assets/banner.svg" alt="Git Flow: The Release Train" width="100%"></p>

| | |
|-|-|
| **Time** | 90 min |
| **Cost** | free |
| **You need** | Git in your Ubuntu environment |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Commit the files the lab asks for. There is no questionnaire: your files and your fork are the submission.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at the files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** you ship a new version of an app with Git Flow, a common way of organising branches, while two teammates (played by a script) keep pushing work. Then you fix a production bug without shipping their unfinished work.

| You start with | You finish with |
|----------------|-----------------|
| a team repository with `main` and `develop`, and teammates who keep pushing | release `1.1.0` and hotfix `1.1.1` tagged and merged the right way, a history you can explain, and a green `verify.txt` |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=37910962" width="300" alt="Feature branches merging into develop and a release branch going to main"></p>

This week you ship Clippy 1.1.0. The team uses **Git Flow**: `develop` for work in progress, `main` for what customers run, and short-lived feature, release and hotfix branches in between. Priya and Tomas keep pushing while you work. Everything runs on your machine: a local `origin` plays the part of GitHub, and a script plays your teammates.

> [!IMPORTANT]
> **Your mission**
> - Build a feature on its own branch and keep up with a `develop` that keeps moving
> - Cut **release 1.1.0**, tag it, and merge it back
> - Survive a production bug: ship **hotfix 1.1.1** without shipping unfinished work
> - Understand the history you made, not just run the commands

**Time:** 90 min | **Cost:** free | **You need:** Git in your Ubuntu environment

> [!NOTE]
> **New to Git or to the terminal?** Every step below gives you the command, what you should see and what it means. Type the commands yourself and read each output: Git always tells you what it did and often what to do next. Your hashes (the 7-character codes like `acac801`) and dates will differ from the examples; everything else should look the same.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Before you start: the words, and the map

| Word | What it means |
|------|---------------|
| **repository** (repo) | a project folder whose whole history Git remembers |
| **commit** | one saved snapshot, with a message saying what changed and why |
| **branch** | a named line of commits. You can switch between branches |
| **merge** | bring the commits of one branch into another |
| **origin** | the shared copy everybody pushes to (here it plays GitHub) |
| **push / fetch / pull** | send your commits to origin / download others' commits without touching your files / download **and** merge them |
| **tag** | a permanent name on one commit, like `v1.1.0` |

**Git Flow**, the way this team works, is just a set of rules about branches:

![Git Flow: feature branches merge into develop, a release branch goes from develop to main with a version tag, and fixes are brought back into develop](assets/chart-git-flow.png)

Three commands tell you where you are, at any time. Use them often:

```bash
pwd                               # which folder am I in?
git status                        # which branch, and what changed?
git log --oneline --graph --all   # the whole map, newest commit first
```

**Two terminals.** This lab uses **two different Git repositories**, so you keep one terminal open in each:

| | Folder | What it is | What you run there |
|-|--------|-----------|--------------------|
| **Terminal A** | this lab repository (`devops-lab-git-release-train`) | your fork: the helper scripts, and the file you hand in | `./setup.sh`, `./teammate.sh`, `./verify.sh`, `./teardown.sh`, and the final commit of `verify.txt` |
| **Terminal B** | `~/git-lab/clippy` | the team's project, which `setup.sh` creates for you: the story happens here | every `git` command of Parts 1 to 4, and editing `app.py` |

Why two? Your Git practice (branches, merges, tags) must happen in the team's project, not in your fork, and the helper scripts live in your fork. Two tabs mean you never have to `cd` back and forth. If you are ever unsure where you are, type `pwd`. Open a second tab now (Windows Terminal `Ctrl+Shift+T`, Mac Terminal `Cmd+T`, then go into your Ubuntu environment as usual).

**Set your name once**, if you never did (Git writes it into every commit):

```bash
git config --global user.name "Your Name"
git config --global user.email you@example.com
```

> [!TIP]
> Every `git commit` and `git merge` below has `-m "message"`. Without it, Git opens a text editor for the message. If you ever land in a strange full-screen editor: in **nano** press `Ctrl+O`, `Enter`, `Ctrl+X`; in **vim** (the screen shows `~` on the left) press `Esc`, type `:wq` and press `Enter`.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Set the scene

In **terminal A**, go into your clone of this lab and build the team's world:

```bash
cd devops-lab-git-release-train
./setup.sh
```

Run it **without** `sudo`.

It ends with:

```text
Ready. Your working copy is: /home/you/git-lab/clippy   (origin is /home/you/git-lab/origin.git)
```

Now switch to **terminal B** (the second tab) and go to the team's working copy that `setup.sh` just created. **Do all Git work in terminal B.**

```bash
cd ~/git-lab/clippy
pwd
```

`~` is your home folder, so `pwd` prints something like `/home/you/git-lab/clippy`.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Recon: read the history before you touch it

<p align="center"><img src="assets/gifs/recon.gif?v=eb539200" width="640" alt="Terminal recording: the branches and the short history of the Clippy repository before the release"></p>

In terminal B:

**Step 1. The map.**

```bash
git log --oneline --graph --all --decorate
```

You should see three commits. The names in brackets are branches and tags pointing at a commit:

```text
* acac801 (origin/develop, develop) Document how to run Clippy
* 1d3c370 Add /stats endpoint
* 815a5ae (HEAD -> main, tag: v1.0.0, origin/main, origin/HEAD) Initial Clippy service
```

`HEAD -> main` means "you are on `main`". Who wrote what?

```bash
git shortlog -sn --all
```

**Step 2. Branches and tags.**

```bash
git branch -a      # -a also shows the branches on origin (remotes/origin/...)
git tag -n         # tags with their message
```

Which branch is the "customers run this" branch, which is the "work in progress" one?

**Step 3. The version.** `cat VERSION` prints the version `main` says it is.

**Step 4. What is on develop but not yet on main?**

```bash
git log main..develop --oneline
```

`main..develop` means "commits in `develop` that `main` does not have". You should see two: `Document how to run Clippy` and `Add /stats endpoint`.

> [!NOTE]
> **Think** Why does Git Flow keep two long-lived branches instead of one? What does `main` promise to everybody?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - A feature, while the world moves

**Step 1. Create the feature branch from `develop`.**

```bash
git switch -c feature/qr-codes develop
git status
```

`switch -c NAME develop` creates a new branch called NAME, starting from `develop`, and moves you onto it. You should see `Switched to a new branch 'feature/qr-codes'` and `On branch feature/qr-codes`.

**Step 2. Two commits.** In terminal B, create a file `qr.py` with a tiny function. You can use your editor, or this command (`printf` writes the text into the file):

```bash
printf 'def qr(code):\n    return code\n' > qr.py
git add qr.py
git commit -m "Add QR code helper"
```

`git add` chooses what goes into the next commit; `git commit` saves it. Now a second commit (`>>` adds a line at the end of the file; `-a` adds every changed file that Git already knows):

```bash
echo "# Returns the text to encode in a QR code" >> qr.py
git commit -am "Document QR helper"
```

**Step 3. Push the branch to origin**, and link it (`-u`) so later a plain `git push` knows where to go:

```bash
git push -u origin feature/qr-codes
```

**Step 4. Your teammate acts.** In **terminal A**:

```bash
./teammate.sh feature
```

It prints `Priya just merged 'Add rate limiting' into develop.`

> [!NOTE]
> **Predict** Priya just changed `develop` on the remote. You have not pulled. What does `git status` say? What does `git log --oneline --graph --all` look like after `git fetch`? Write down your prediction, then look.

Back in **terminal B**:

```bash
git status
git fetch
git log --oneline --graph --all
```

`git status` still says `up to date`: Git only knows what it last downloaded. After `git fetch` the map shows the fork in the road, your two commits on one side and Priya's on the other:

```text
* 195db94 Document QR helper
* 357e21a Add QR code helper
| * e6aa7cf Add rate limiting
|/
* acac801 Document how to run Clippy
```

**Step 5. Bring your branch up to date.** There are two ways. Pick one and be ready to say why:

- **Rebase** replays your two commits on top of Priya's: a straight line, but your commits get new hashes. `git rebase origin/develop`
- **Merge** keeps both lines and joins them with a merge commit: honest history, a little noisier. `git merge origin/develop -m "Merge develop into feature/qr-codes"`

Run `git log --oneline --graph --all` again and compare.

**Step 6. Push again.** If you merged, `git push` just works. If you rebased, try `git push` and read the answer:

```text
 ! [rejected]        feature/qr-codes -> feature/qr-codes (non-fast-forward)
hint: Updates were rejected because the tip of your current branch is behind
```

Your old commits are on origin, your new ones are only here. Push safely with:

```bash
git push --force-with-lease
```

> [!WARNING]
> **Break it** Read what `git push --force` would do compared with `--force-with-lease` (look it up). Imagine Priya had pushed to **your** feature branch an hour ago. What does each command do to her commit?

**Step 7. Merge the feature into `develop`.** `--no-ff` ("no fast-forward") always creates a merge commit, so your feature stays visible as one group:

```bash
git switch develop
git pull
git merge --no-ff feature/qr-codes -m "Merge feature/qr-codes into develop"
git push origin develop
```

> [!TIP]
> **Checkpoint** `git log --oneline --graph develop` shows a merge commit that groups your two commits, and Priya's "Add rate limiting" is still there:
>
> ```text
> *   12b5019 (HEAD -> develop, origin/develop) Merge feature/qr-codes into develop
> |\
> | * 8694fcd Document QR helper
> | * 70fe2c5 Add QR code helper
> |/
> * e6aa7cf Add rate limiting
> ```

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - The release train: 1.1.0

This whole part happens in **terminal B**. On a release branch you only polish (version number, changelog), never add features.

**Step 1. Cut the release branch and bump the version.**

```bash
git switch -c release/1.1.0 develop
echo 1.1.0 > VERSION
git commit -am "Bump version to 1.1.0"
```

**Step 2. Ship it to `main`.**

```bash
git switch main
git merge --no-ff release/1.1.0 -m "Release 1.1.0"
```

**Step 3. Tag it** with an **annotated** tag (`-a`): it stores who tagged, when, and a message.

```bash
git tag -a v1.1.0 -m "Release 1.1.0"
git show v1.1.0
git show v1.0.0
```

`git show v1.1.0` starts with `tag v1.1.0`, `Tagger: ...`, the date and the message, then the commit. Compare with `v1.0.0`. What extra information does an annotated tag carry?

**Step 4. Bring the release back into `develop`** (otherwise `develop` would still say version 1.0.0), then push everything:

```bash
git switch develop
git merge --no-ff release/1.1.0 -m "Merge release/1.1.0 back into develop"
git push origin main develop --tags
```

> [!NOTE]
> **Think** Why `--no-ff` for the release? What would `git log main` look like with a fast-forward instead?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Saturday, 07:12: the incident

In **terminal A**:

```bash
./teammate.sh bug
```

It prints the incident report and also has Tomas push an unfinished experiment into `develop`. In **terminal B**, look at it:

```bash
git fetch
git log --oneline origin/develop
```

The newest line is `WIP: premium plans experiment`: unfinished work, now on `develop`.

> [!NOTE]
> **Predict** You need a fix in production **now**. Which branch do you start the fix from: `main` or `develop`? What goes wrong if you pick the other one?

**Step 1. Start the hotfix from `main`** (what customers run, without Tomas's experiment):

```bash
git switch -c hotfix/1.1.1 main
```

**Step 2. Fix the bug.** In **terminal B** (`~/git-lab/clippy`, where `app.py` lives), open `app.py` with `nano app.py` (`Ctrl+O`, `Enter` saves, `Ctrl+X` closes). `healthz()` always answers `"ok"`. Make it depend on a check, and add that check as a new function **at the end of the file**:

- in `healthz()`, change `"ok"` to `"ok" if storage_ok() else "degraded"`
- at the very end of `app.py`, add:

```python
def storage_ok():
    return True
```

Then bump the version and commit:

```bash
echo 1.1.1 > VERSION
git commit -am "Fix /healthz always reporting ok"
```

**Step 3. Ship the hotfix to `main` and tag it.**

```bash
git switch main
git merge --no-ff hotfix/1.1.1 -m "Hotfix 1.1.1"
git tag -a v1.1.1 -m "Hotfix 1.1.1"
git push origin main --tags
```

**Step 4. Now the step everybody forgets.** Is the fix in `develop`?

```bash
git log develop..main --no-merges --oneline
```

It prints `Fix /healthz always reporting ok`: a commit that `main` has and `develop` does not. If nobody merges it, the next release (made from `develop`) brings the bug back.

**Step 5. Merge the hotfix into `develop` too. Expect a conflict:** Tomas's experiment and your fix both added lines at the end of `app.py`.

```bash
git switch develop
git pull
git merge --no-ff hotfix/1.1.1 -m "Merge hotfix/1.1.1 into develop"
```

You should see:

```text
Auto-merging app.py
CONFLICT (content): Merge conflict in app.py
Automatic merge failed; fix conflicts and then commit the result.
```

Nothing is broken: Git stopped and asks you to decide. Open `app.py`. At the end you see:

```text
<<<<<<< HEAD
# WIP: experimental premium plans, NOT ready
PREMIUM_ENABLED = True
=======
def storage_ok():
    return True
>>>>>>> hotfix/1.1.1
```

Between `<<<<<<< HEAD` and `=======` is what `develop` has (Tomas's lines). Between `=======` and `>>>>>>>` is what your hotfix brings. You want **both**: delete only the three marker lines, keep the four lines of code, save. Then tell Git it is resolved and finish the merge:

```bash
git add app.py
git commit -m "Merge hotfix/1.1.1 into develop"
git push origin develop
git log develop..main --no-merges --oneline
```

The last command now prints nothing: `develop` has every fix that `main` has.

> [!WARNING]
> **Break it** Before you resolve it (or on a second try), explain what each side of the markers is. What would happen if you committed the file with the markers still in it? (Hint: try `python3 app.py` on a file with markers.)

> [!TIP]
> **Stuck?**
>
> | You see | It means | Do this |
> |---------|----------|---------|
> | `fatal: not a git repository` | you are in the wrong folder | `cd ~/git-lab/clippy` (terminal B) |
> | `./teammate.sh: No such file or directory` | you are in the team repo, not the lab repo | use terminal A |
> | `nano app.py` opens an empty file, or `app.py` is not found | you are in the lab folder (terminal A), where there is no `app.py` | close nano without saving (`Ctrl+X`, then `N`), and use terminal B: `cd ~/git-lab/clippy` |
> | `error: Your local changes ... would be overwritten` | you have unsaved work on this branch | `git status`, then commit it (or ask for help before deleting anything) |
> | `fatal: a branch named '...' already exists` | you created it before | `git switch NAME` instead of `git switch -c NAME` |
> | a merge went wrong and you want to start it again | | `git merge --abort` puts everything back as it was before the merge |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=0871a745" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 15 of 15"></p>

Switch to **terminal A** (the lab folder: the checker lives there, and it reads the team's history by itself):

```bash
./verify.sh
```

It reads the shared `origin` and checks the shape of the history, not exact commands, so there is more than one correct way to get there. Each line starts with `PASS` or `FAIL` and says what must be true, for example `FAIL  tag v1.1.0 exists and is annotated`. Fix what is red (in terminal B), push, and run it again until it ends with **ALL CHECKS PASSED (15/15)**.

When it is green, save the result in **your fork** (terminal A, in the lab folder). `tee` shows the output and writes it to a file at the same time:

```bash
./verify.sh | tee verify.txt
git add verify.txt
git commit -m "Add verify result"
git push
```

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=f4647b88" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 1 of 1"></p>

Leftovers keep doors open and pollute the next lab. Removing what you created is part of the job: **prove it is gone**.

Do this **last**, after `verify.sh` is green and your files are pushed (once you tear down, the lab can no longer be verified).

1. In **terminal A** (the lab folder), run `./teardown.sh`. It deletes `~/git-lab` (the fake origin and your working copy). You can close terminal B.
2. Make sure everything you want to keep is already committed in **this** repository.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Commit and push these files to **your fork**, then submit the **URL of your fork**:

- `verify.txt`: the green output of `./verify.sh`, saved with `./verify.sh | tee verify.txt`

Open the **Actions** tab of your fork to see the Lab check. Your instructor reads your files and may ask you to explain any line.
<!-- submission:end -->
