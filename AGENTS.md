# BSTravels-Systems

## Cursor Cloud specific instructions

This repository is currently a placeholder and contains **no application code**. As of
this writing the only tracked file besides this one is `.github/workflows/blank.yml`,
a starter GitHub Actions CI workflow whose steps just run `echo` commands.

Practical implications for a Cloud Agent:

- There is **nothing to install**: no `package.json`, `requirements.txt`, or other
  dependency manifest exists. The startup/update script is intentionally a no-op until
  real project files land.
- There is **no application or service to run** and **no test/lint/build commands** yet.
- The only executable logic is the CI workflow (`.github/workflows/blank.yml`). Its
  "hello world" behaviour can be reproduced locally by running its `echo` steps.

When real code is added, revisit the update script (via the environment setup flow) and
replace this section with the actual install/run/test/lint/build commands for the chosen
stack. The base VM already provides `git`, `python3`, and `node`/`npm`.
