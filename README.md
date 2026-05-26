# Craft

A Claude Code plugin with four behavioral guidelines for disciplined coding.

The skill loads only when relevant, so there's no per-turn token overhead in conversations where it doesn't apply.

## The Four Principles

| Principle | Purpose |
|-----------|---------|
| **Think Before Coding** | Surface assumptions, present interpretations, push back when warranted, stop when confused. |
| **Simplicity First** | Minimum code that solves the problem. No speculative features, abstractions, or error handling for impossible cases. |
| **Surgical Changes** | Touch only what the request requires. Don't refactor adjacent code or remove pre-existing dead code uninvited. |
| **Goal-Driven Execution** | Convert imperative tasks into verifiable goals so the agent can loop until success criteria are met. |

## Install

From within Claude Code:

```
/plugin marketplace add Abdul-Omira/craft
```

```
/plugin install craft@craft
```

Once installed, the skill is available globally across all your projects. Invoke it explicitly with `/craft`, or let Claude pull it in automatically when relevant.

## License

MIT — see [LICENSE](./LICENSE).
