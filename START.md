# START: for the AI helper

Someone gave you this repo's link and wants their own video worker. You do the setup for them.
They may not be a developer: talk plainly, ask one question at a time, and run the commands yourself.

## 1. Make their own copy

Ask what to call it (suggest `my-video-worker`) and where to put it (suggest their Desktop). `cd` there first.

Download it and make it their own (a fresh history, nothing tied to this repo):

```bash
git clone --depth 1 https://github.com/NFTYoginis/your-animation-worker.git <name>
cd <name> && rm -rf .git && git init -q -b main && git add -A && git commit -qm "Start from your-animation-worker"
```

If that commit fails because git does not know who they are, ask for the name and email to use and set them inside the
folder with `git config user.name` / `git config user.email`. Do not guess.

**If they want it on their GitHub too** and `gh` is signed in (`gh auth status` succeeds), ask first, then:

```bash
gh repo create <name> --private --source=. --push
```

It starts private, so nothing is public unless they choose.

## 2. Hand over to the steps

Move into the new folder, read `steps/CONTEXT.md`, and begin step 00.

Before you start, tell them in two sentences what happens next: six short steps, about an hour in all, and they check
each step before the next one starts. At the end they have their first video and a worker that makes the next one from a one-page brief.
