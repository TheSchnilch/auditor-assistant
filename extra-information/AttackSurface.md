# Attack Surface Generation

## Summary

When prompted to create or generate an attack surface for a source file, the
agent produces a concise map of everything an external actor can call in that
file.

## When to run

Trigger whenever the user asks to build/create/generate the attack surface for a
specific file (e.g. "create the attack surface for contracts/Vault.vy"). The
user names the source file; the agent analyzes exactly that file.

## Output location

Write one new markdown file per analyzed source file under `./attack-surfaces/`.
Name it after the source file, e.g. the attack surface for `contracts/Vault.vy`
goes to `./attack-surfaces/Vault.md`. If the target file already exists, update
it rather than creating a duplicate.

## What to include

Only externally reachable functions — anything callable from outside the
contract (Solidity `external`/`public`, Vyper `@external`, Move `public` /
`entry`, Rust/Anchor instruction handlers, etc.). Do not list internal or
private functions, helpers, or anything that cannot be called externally.

## File structure

One `## <ContractName>` section per contract (or module) defined in the source
file. Within each section, two lists:

1. The public functions any external account can call (no access control).
2. The public functions that are access controlled. Behind each, write the
   role/modifier that gates it, with no further explanation.

Do not mention internal and private functions anywhere.

### Template

```
## <ContractName>

### Public functions
- <function name>
- <function name>

### Access-controlled functions
- <function name> — <ROLE>
- <function name> — <ROLE>
```

Repeat the `## <ContractName>` block for every contract in the file. Omit a list
if it is empty (e.g. a contract with no access-controlled functions has only the
public-functions list).
