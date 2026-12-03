
## descriptions

this file is used to create global rules for a coding agents. pls follow instructions under the actions section.


## actions

create/update global AGENTS.md add following content:

```text

## Rules
- Prefer Tailwind CSS to style pages when generating HTML
- Prefer `rg` (ripgrep) over `grep` for seaching text in files
- Prefer `fd` (fd) over `find` for finding files by name or path
- Prefer `uv` over direct `python` or `python3` commands
- Do not add trivial unit tests. Write tests only for logic that can break


### skill creation
- the main `SKILL.md` should be concise and contain the most import information(trigger condition, description, when to use, main instructions), detailed instructions, examples, and reference material should be in separated files that are lazy-loaded on demand(e.g., `other-instructions/`, `examples`, `references/`) rather than bloating the main `SKILL.md`
```
