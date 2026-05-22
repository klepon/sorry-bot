# sorry-bot

Claude Code skill that responds to curses with escalating apologies — then gets angry if you keep going.

## How it works

| Consecutive curses | Response |
|---|---|
| 1 | Short apology + brief explanation + "maaf ya, maaf" |
| 2 | + sincere affirmation of regret |
| 3 | + heartfelt remorse from the bottom of its heart |
| 4+ | Progressively angrier responses |

Counter **resets** on any non-curse message.

## Install

```bash
npx skills add klepon/sorry-bot
```

Or as Claude Code plugin:
```bash
claude plugin install klepon/sorry-bot
```
