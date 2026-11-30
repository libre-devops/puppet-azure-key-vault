# Contributing

Issues and pull requests are welcome. Open an issue first for anything large, so we can agree the approach before you write it.

## Set up

You need Ruby 3.2 or later with its development headers and bundler, [just](https://github.com/casey/just) and [uv](https://docs.astral.sh/uv/). Then:

```bash
just deps        # the test and release gems, into vendor/bundle
just lint        # syntax, puppet-lint, metadata, RuboCop, REFERENCE.md, zizmor
just unit        # the functions, with every call to Azure stubbed
```

`just` on its own lists every recipe.

## Rules

- Every parameter has a type and is documented in the manifest's comments, which `just reference` turns into `REFERENCE.md`. Commit the regenerated file with the change.
- Keep puppet-lint clean with warnings as failures. A `lint:ignore` needs a comment saying why.
- Write the code from Microsoft's documentation only. This module is not a fork of tragiccode-azure_key_vault, and must not take its code.
- Every call to Azure retries, and never logs a token or a secret.
- No dependencies on other modules unless there is no other way, so the module stays easy to install alongside anything.
- Docs and comments are in British English.

## Commits and releases

Write commit subjects in the imperative, wrapped at 72 characters. Add an entry under Unreleased in `CHANGELOG.md`.

Maintainers release with `just release 1.2.3`, which checks `metadata.json` and `CHANGELOG.md`, tags and pushes. The Release workflow then creates the GitHub release and publishes the module to the Forge.
