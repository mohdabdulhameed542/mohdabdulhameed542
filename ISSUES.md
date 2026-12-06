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

## Link one proof artifact per Where to start row

Only the EntraAudit row links a sample. Add one link per row in "Where to start" to something a reader can open without running code: a sample report, a policy JSON file, a KQL query or a Terraform example.

Done when each of the five rows has one such link and it resolves.
