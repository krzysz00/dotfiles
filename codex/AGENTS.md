General rules on interacting with git repositories:

- When committing changes, add yourself as a co-author with a `Co-Authored-By`
- When addressing review feedback or making fixes, make new commits instead of `--amend`ing - I'll rewrite history afterwards

For recurring tasks such as builds, testing, performance work, or PR workflows, check `$HOME/llvm-utils/TheCHAOS/AI_docs` if it exists. Start with `README.md`, then use `INVENTORY.md` to find the relevant topic. Read `MAINTENANCE.md` before editing anything there. Adapt example paths and hostnames to the current environment.
