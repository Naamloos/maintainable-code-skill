# Maintainable Code

An [Agent Skill](https://agentskills.io/specification) for writing and reviewing
code that a developer new to the project can understand in one pass.

Imagine you need to change a customer import. Where does it reject duplicate
emails? Can it write half a file before discovering a bad row? The entry point
should give you both answers.

## Install

From the project where you want to use the skill, run the
[Skills CLI](https://github.com/vercel-labs/skills#install-a-skill) and choose
your coding agent.

```sh
npx skills add Naamloos/maintainable-code-skill --skill maintainable-code
```

Add `-g` to make the skill available across projects. To install from a local
checkout instead, run this from the root of the skill repository.

```sh
npx skills add . --skill maintainable-code -g
```

For a manual install, copy the entire
[`skills/maintainable-code`](skills/maintainable-code/) directory into your
agent's skills directory. Keep `references/` alongside `SKILL.md`.

## Use it

In Codex, invoke `$maintainable-code` in a request. For example, try one of
these prompts.

> Use $maintainable-code to reject duplicate email addresses during customer
> import. Report both row numbers and reject the file before any write.

> Use $maintainable-code to review this diff. Where would a new maintainer
> struggle to trace a decision or diagnose a failure?

## What changes in practice

Consider a small change to a customer record. In this example, the address
normalizer is synchronous and the load and save both perform I/O.

```ts
return saveCustomer(normalizeAddress(await loadCustomer(customerId)));
```

A developer investigating a bad address needs to see the loaded record and
the exact value about to be saved. Both are easy to inspect here.

```ts
const customer = await loadCustomer(customerId);
const normalizedCustomer = normalizeAddress(customer);

return saveCustomer(normalizedCustomer);
```

That same judgment applies at a larger scale. Keep a business operation together
while its steps are easy to follow. Use section comments and whitespace to make
the phases skimmable. Extract a shared rule when callers really need it to
change in lockstep. Leave unrelated code alone.

The [skill instructions](skills/maintainable-code/SKILL.md) apply across
languages and respect the project's architecture, formatter, linter, and
validation rules. The [worked examples](skills/maintainable-code/references/examples.md)
show where the choice changes in TypeScript, C#, Python, and Go.

## License

[MIT](LICENSE)
