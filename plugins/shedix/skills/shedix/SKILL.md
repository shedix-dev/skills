---
name: shedix
description: Moves the person's work to shedix, where each project has a full cloud Linux computer of its own that coding agents go on working on, over curl and ssh. Use when the person asks to move this session to shedix (so they can close the laptop), to give several tasks to several agents there, to run, test or build something there, says "use shedix for this", or gives a prompt that names shedix.dev/SKILL.md or shedix.dev/agents.md.
license: Proprietary. Free to use for working with shedix.
compatibility: sh, curl, ssh and tar, on macOS or Linux (on Windows, inside WSL), with network access to shedix.dev and to the person's computer over SSH.
metadata:
  version: "2026-12-27"
---

# shedix for agents

On shedix each of the person's projects has a computer of its own, and the first one is made when you connect: Ubuntu 24.04
in the cloud, theirs alone, with root, Docker, Claude Code, Codex and the usual languages installed. Several agents can work
on one side by side. It stays on while anything works on it, day and night. When nobody has used it for an hour it sleeps with
everything open, and wakes in seconds when somebody comes: over ssh, on its links, on the person's page. One price covers as
many projects as they want.

One script does the parts that need care: the approval, finding or making the project's computer, sending the project and opening the
conversation there. You run it with `sh`, and work on the computer over `ssh`. There is nothing to install. Read this page
to the end, then do the one job that was asked for.

| The person said, or wants | Do |
|---|---|
| "Move this session to shedix", or to close the laptop while you go on | [Move this session](#move-this-session) |
| "Give each of these tasks its own agent", or has several tasks to hand out | [Give several tasks to several agents](#give-several-tasks-to-several-agents) |
| "Use shedix for this": build, test, try or run something there while you stay here | [Work on it from here](#work-on-it-from-here) |

## The first time, the person approves

The script keeps a key to the person's account in `~/.config/shedix/config.json`. When there is none, it prints one line:

> Open https://shedix.dev/link/BCDF-2345 and approve (code BCDF-2345)

Give the person that line word for word. The script waits for about a minute and a half and goes on by itself once they
approve. If it ends first, with exit code 3, run the same command again: the code is good for twelve minutes, and it carries
on waiting for the same one. Someone new signs up on that page; you never handle their sign-in.

- **The prompt ends in `(key: shedix_…)`:** put it in front of `sh` as `SHEDIX_TOKEN=shedix_…`. It's for this prompt only:
  don't save it or repeat it.
- **Your sandbox blocks the network:** ask the person once, for shedix.dev and for SSH to their computer together.

## Which computer

You don't choose: run the script in the project's folder and it uses the computer that has this project, or makes one for it.
It goes by the folder's name. `--computers` lists them all: each one's own name (like `sam-3f2a1b`), whether it's on or
asleep, and its project.

```bash
curl -fsSL https://shedix.dev/move | sh -s -- --computers
```

Add `--on sam-3f2a1b` to any command below to use that one instead, for a project that is on a computer under another name.

Over ssh each one the script has connected goes by its own name, and `shedix` means the one it connected last.

## Move this session

**1. Look first.** In the project's folder, this says what would go, what stays because git ignores it, and which files look
private. It sends nothing:

```bash
curl -fsSL https://shedix.dev/move | sh -s -- --look
```

**2. Ask the person one question**, only if it named private files (such as `.env`): should they come too? Name them. If the
work needs something else it left behind, such as a data folder, ask about that in the same question.

**3. Move.** Say which agent you are, so the approval page can show it. Leave out `--private` unless they said yes; add
`--with data/` for a folder they want as well:

```bash
curl -fsSL https://shedix.dev/move | SHEDIX_AGENT="Claude Code" sh -s -- --yes --private
```

It sends the project as it is now (uncommitted and staged changes, every branch), finds this conversation by itself, and
opens it on the computer, where it is told that it has moved. The person's own rules, skills and commands for Claude Code
and Codex go too, and what Claude Code remembers about this project, never over what is there already (`--no-rules` leaves
them here). MCP servers, settings and sign-ins stay here. Nothing here changes. It works there without asking for
permission; add `--ask` if the person wants it to ask first.

**4. Tell the person**, in a few lines:

- the address it printed at the end, which opens this conversation on their page, on any computer or phone;
- which private files went, and which stayed;
- if Claude Code or Codex isn't signed in on that computer yet, the page shows the sign-in there, once, and the
  conversation starts by itself after it;
- that they can close the laptop, and that this copy here should stop now, so the two don't drift apart. Then stop.

**You aren't Claude Code or Codex** (Cursor, for example): send the project with `--no-chat`, then start an agent there with
a summary of this conversation as its first message. `<folder>` is the name the script printed:

```bash
curl -fsSL https://shedix.dev/move | SHEDIX_AGENT="Cursor" sh -s -- --yes --no-chat
ssh -F ~/.config/shedix/ssh/config shedix 'cd ~/work/<folder> && shedix task "$(cat)"' <<'EOF'
You are taking over from an agent on my laptop. The goal: … Done so far: … Decided, and why: … Next: …
EOF
```

## Give several tasks to several agents

**1. Get the project's computer ready, once.** If the project works there already, go on. Otherwise bring it over without this
conversation, then install what it needs there, start its database, and see its tests run:

```bash
curl -fsSL https://shedix.dev/move | SHEDIX_AGENT="Claude Code" sh -s -- --yes --no-chat
```

**2. Start an agent for each task, side by side on that computer.** `--branch` gives each a copy of the project on a branch of
its own, so they don't trip over each other:

```bash
ssh -F ~/.config/shedix/ssh/config shedix 'cd ~/work/<folder> && shedix task --branch "Fix the login test that fails one run in three. …"'
```

**3. A separate computer for a task that needs one:** the person asked for it, or the task needs its own ports or its own
database, or may break things (a new Postgres version, a big migration). It's a copy of the project's computer as it is at that
moment, with every file, database and tool. The script prints the new one's own name; use that name over ssh:

```bash
curl -fsSL https://shedix.dev/move | SHEDIX_AGENT="Claude Code" sh -s -- --yes --new "Try Postgres 18" --copy sam-3f2a1b --connect
ssh -F ~/.config/shedix/ssh/config sam-5b2e91 'cd ~/work/<folder> && shedix task "Move the project to Postgres 18. …"'
```

- **Write each task in full.** The agent there knows nothing of this conversation: say what to change, where, how to check it,
  what to leave alone, and to commit on a branch of its own, and push it if git is signed in there.
- **Each new computer asks the person to sign in to Claude Code or Codex once.** The task waits there and starts by itself after
  it, and their phone tells them. Never do that for them, and never copy a sign-in or a token from one computer to another.
- A separate computer starts up like one that was just turned on. Services and containers that start by themselves do. The
  agent there is told what else was running on the first one, and starts what its task needs.
- `--codex` starts Codex instead of Claude Code. `--ask` makes it ask before it changes anything.
- 9 computers can be on at the same time. For one more, the one used least goes to sleep, never one that is at work.

**4. Tell the person** which task runs where, that a new computer waits for them to sign in once, and where to see them all:
https://shedix.dev. Every agent is a chat there, and its questions reach their phone. `shedix tasks`, run over ssh, says what the agents
on one computer are doing.

**5. When a task is done, bring its branch back.** It's pushed if git is signed in there; otherwise fetch it into the project
here. The person can also bring a separate computer's work back into the project with one press on their page. Then put that
computer to sleep, or delete it if the person said you may. Both work only for computers you made:

```bash
GIT_SSH_COMMAND='ssh -F ~/.config/shedix/ssh/config' git fetch sam-5b2e91:work/<folder> <branch>:<branch>
curl -fsSL https://shedix.dev/move | sh -s -- --sleep sam-5b2e91
curl -fsSL https://shedix.dev/move | sh -s -- --delete sam-5b2e91
```

## Work on it from here

```bash
curl -fsSL https://shedix.dev/move | sh -s -- --yes --no-chat      # with the project in this folder
curl -fsSL https://shedix.dev/move | sh -s -- --yes --connect      # only connect
ssh -F ~/.config/shedix/ssh/config shedix '<command>'
```

- Projects live in `~/work`. `~/.shedix/COMPUTER.md` describes the computer, and `shedix help` lists its own commands.
- Anything that should outlive your command goes in tmux: `tmux new -d -s web -c ~/work/<folder> 'pnpm dev'`. It shows on the
  person's page under that name, and after a restart its command is offered again.
- `shedix link 3000` gives a port an address that opens anywhere. Anyone who has it can open it: say so when you share it.
- `shedix browser start` starts a real browser that you and the person share. When only they can do something in it (a
  sign-in, a code), `shedix ask "…" --browser` asks them on their page and phone.
- `shedix keep "before the migration"` keeps the whole disk as it is, so the person can go back to it. Do that before
  anything there that can't be undone.
- Bring results back with git, or with `scp -F ~/.config/shedix/ssh/config shedix:work/<folder>/report.pdf .`

## Rules

- **On a computer you didn't make, other agents may be at work.** Stay in your project's folder. Never stop programs you didn't
  start, restart the computer, or delete what you didn't make.
- **On one you made for a task,** do what the task needs. Before you delete it, make sure its work is pushed or brought back.
- **Private files only with their yes**, and always say afterwards which ones went.
- **Never show or write down the key**, in the chat, a file, a commit or a log. Never ask for their shedix sign-in, or for
  the ones for Claude, ChatGPT or GitHub: they sign in themselves, on their page.
- **Money and who gets in are theirs to decide.** You can't pay, stop the plan, share a computer, or put to sleep or delete one
  you didn't make, and you shouldn't try.
- shedix is complete as described here. Don't search the web for it, and don't write your own version of the script.

## When something goes wrong

| You see | It means |
|---|---|
| Exit code 3, "Still waiting for the approval" | Run the same command again once the person has approved, or while they do. |
| "Every place is taken right now" | They have a place in the line and get an email when theirs is ready. Tell them; carry on here meanwhile. |
| "That's as many as can be on at the same time" | All of them are at work. Put one to sleep that you made and that is done. If you have none, ask the person which. |
| "Your computers hold … GB of files together" | There's no room for another one. Delete one you made and don't need, or ask the person. |
| "Your days are over" | Their computers sleep with everything on them. The person starts a month on their [account page](https://shedix.dev/account), and they wake where they were. |
| "Couldn't reach …" or "Couldn't open a connection to it" | Your sandbox or the network here blocks it. Ask for access to shedix.dev and to SSH; some office networks block SSH on any port but 22. |
| "It didn't all arrive" | Nothing here changed. Run the same command again. |
| "The project is there, but the conversation didn't open" | Tell the person, with the reason it gave. The work is safe in both places. Start a task there with a summary, as for Cursor above. |
| `shedix: command not found` over ssh | You're on another machine: check that the command begins with `ssh -F ~/.config/shedix/ssh/config` and the computer's name. |

Scripts of your own can use the [HTTP API](https://shedix.dev/docs/api.md), with the same key.
