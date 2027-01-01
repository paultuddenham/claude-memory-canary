# Memory Canary for Claude Code (free)
[![selftest](https://github.com/paultuddenham/claude-memory-canary/actions/workflows/selftest.yml/badge.svg)](https://github.com/paultuddenham/claude-memory-canary/actions/workflows/selftest.yml)

One Python file that checks whether a test note synced between two machines, and
helps you see whether Claude Code can read it there. If you sync notes between a
desktop and a laptop through a git repo, this is the test that tells you whether
the other side actually got the test note, instead of trusting that the push went
out.

It is the "two-facts test" done at the right layer: seed two unguessable facts (a code
word and a number) on machine A, check for them on machine B. The script checks both
against a checksum; your session is asked for the code word. PASS or FAIL, with the
reason and the age.

## Use it

You need Python 3.8+, git, and a clone of the same private repository on each
machine. The repository needs at least one commit before you clone it. Machine A
needs permission to push and machine B needs permission to pull.

1. Prove the script works on this machine (builds a throwaway repo, touches nothing
   else):
   ```
   python memory_canary.py selftest
   ```
   Five lines, all PASS.
2. On machine A:
   ```
   python memory_canary.py seed --repo ~/memory
   ```
   It writes `working/canary.md` with a code word and a number, commits and pushes,
   and prints both.
3. On machine B:
   ```
   python memory_canary.py check --repo ~/memory --expect WORD
   ```
   It pulls, then prints PASS only if the canary is there, unchanged, written by a
   different machine and under 24 hours old (`--max-age-h` to change). Put the code
   word from step 2 in place of `WORD`, so an older canary cannot pass if the latest
   seed never arrived.
4. The human half: open a Claude Code session on machine B, started inside the
   cloned repo (for example `cd ~/memory`) so it can read `working/canary.md`, and ask, in your own
   words, what the canary's code word is. A wrong answer means this session did
   not retrieve the code word. A correct answer shows it can read the note, not
   that it loads your notes on its own.

Exit code 0 = PASS, 1 = FAIL, so it can run from a scheduler or a monitor.

## More

Write-up of the design: https://tudlab.com/memory

The real setup it comes from, drawn as one map with real counts: https://tudlab.com/answers/home-run-by-ai-agents-map

MIT licence.
