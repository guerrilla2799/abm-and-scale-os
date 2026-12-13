# Install

ABM & Scale OS is a set of Claude Code skills plus a plain-text `workspace/`. There is nothing to build and nothing to host.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- A terminal and a folder you are happy to keep program data in

That is the whole dependency list. Every integration in [docs/stack.md](docs/stack.md) is optional.

## Option 1 – clone and work inside the repo

```bash
git clone https://github.com/guerrilla2799/abm-and-scale-os.git
cd abm-and-scale-os
claude
```

Claude Code discovers project skills at `.claude/skills/`, not at a bare top-level `skills/`. This repo ships a committed symlink at `.claude/skills` pointing to `../skills`, so a fresh clone works with no setup and the skills stay browsable on GitHub where you expect them.

Confirm it loaded by asking for a skill by name in a new session. If nothing fires, your checkout did not materialize the symlink. Windows clones without symlink support write it as a plain text file. Copy instead:

```bash
rm -f .claude/skills
cp -R skills .claude/skills
```

That makes a second copy, so re-run it after a `git pull`.

Your program data accumulates in `workspace/`, which is gitignored by default.

## Option 2 – install the skills globally

Copy the skill folders into your personal skills directory so they are available in any project:

```bash
git clone https://github.com/guerrilla2799/abm-and-scale-os.git
cp -R abm-and-scale-os/skills/* ~/.claude/skills/
```

The skills read `docs/` and `templates/` and write to `workspace/`, all inside the folder you run `claude` from. Give each program folder all three:

```bash
mkdir -p ~/abm-program
cp -R abm-and-scale-os/workspace abm-and-scale-os/docs abm-and-scale-os/templates ~/abm-program/
```

Run `claude` from `~/abm-program`. If that folder is a git repo, add `workspace/` to its `.gitignore` before your first commit.

## Option 3 – install for one client or one program

If you run programs for more than one company, keep one workspace per program and do not share it. Account lists, dossiers, and pricing detail from one client should never end up in another client's context.

Install the skills globally first (Option 2). Then, from the folder that holds your clone, create one folder per program:

```bash
mkdir -p ~/programs/acme
cp -R abm-and-scale-os/workspace abm-and-scale-os/docs abm-and-scale-os/templates ~/programs/acme/
```

Run `claude` from `~/programs/acme` when you work on that program.

## First run

```
> run abm-program-setup
```

It asks for the objective, the motion, the segment, the budget, the team, and the constraints, then writes `workspace/program/charter.md`. Every other skill reads that file, so run this first.

Suggested order for a cold start:

1. `abm-program-setup`
2. `icp-definition`
3. `account-sourcing`
4. `account-tiering`
5. `buying-committee-map`
6. `positioning-narrative` and `messaging-hierarchy`
7. `signal-engine`
8. `play-designer`
9. `abm-and-scale-os` from then on

## Keeping program data private

In a clone of this repo, `workspace/` is gitignored. If you fork this repo and push it, verify before your first push:

```bash
git status --porcelain | grep workspace
```

Nothing should come back except `workspace/README.md` and `.gitkeep` files.

## Updating

```bash
git pull
cp -R skills/* ~/.claude/skills/   # only if you installed globally
cp -R docs templates ~/abm-program/   # repeat for each program folder
```

Skills are stateless. Updating them never touches your workspace.
