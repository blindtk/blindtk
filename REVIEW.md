# Review instructions

Before merging a change to one of the areas below, run `/code-review high`
once, on the final diff. In the PR, write the commit it reviewed and what
happened to each finding: fixed, or why not. Any other change needs only the
tests and CI.

- A workflow: its permissions, its triggers, the third-party code it runs.
- Anything that lets the `generate` job write to the repository.

Failure in this repo means third-party code gets a token that can write, or
something false or private appears on the public profile. That's always
Important.

- A claim about behavior needs a file and a line as evidence.
- Skip the generated SVGs in `assets/`, and anything CI already checks.
- Style and naming are a Nit. Report five of those at most.
