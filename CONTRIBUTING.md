# Contributing

This repository holds the GitHub profile README. Corrections to links or wording are welcome as a pull request.

- Keep each change small and say why it is needed.
- Link only to repositories under this account.
- CI checks links with lychee and Markdown style with markdownlint-cli2. Run them locally before opening a pull request:

```sh
lychee --no-progress --accept 200,429 './**/*.md'
markdownlint-cli2 '**/*.md'
```
