# Good first issues

## Check every repository link after the repositories go public

**Labels:** `good first issue`, `documentation`

**Description:** The repository links return 404 to visitors while the repositories are private. Once they are public, confirm each link in the table resolves.

**Acceptance criteria:**

- Every link in the README table opens the named repository.
- The `--exclude` for this account in `.github/workflows/ci.yml` is removed and the lychee job still passes.

## Add a one-line status to each table row

**Labels:** `good first issue`, `documentation`

**Description:** Add a short status to each repository row, such as "tested offline" or "needs a live tenant", taken from that repository's README limitations section.

**Acceptance criteria:**

- Each status matches the limitations section of the linked README.
- The table still fits on one screen at 1280 pixels wide.

## Group the table by platform

**Labels:** `good first issue`, `documentation`

**Description:** Split the repository table into Microsoft, other identity providers and cloud, and agent identity, so readers can find a platform quickly.

**Acceptance criteria:**

- Every repository appears in exactly one group.
- No repository is dropped from the table.
