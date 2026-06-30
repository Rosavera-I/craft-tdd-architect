Before writing tests, inspect:

1. Project structure: source directories, test directories, adjacent test files, fixtures, snapshots, examples, generated code, and integration/e2e locations.
2. Test framework and version: package manifests, lockfiles, Cargo.toml, pyproject.toml, build files, or framework config.
3. Existing test patterns: naming, structure, assertions, setup/teardown, async handling, parameterization, and fixture style.
4. CI configuration: GitHub Actions, Makefile, justfile, npm scripts, cargo aliases, or project task runners.
5. Coverage configuration: coverage command, thresholds, ignored paths, report format, and local/CI differences.

Use the discovered conventions by default. Ask a clarifying question only when project structure or verification commands are unclear enough that guessing would create churn.
