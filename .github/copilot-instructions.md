# Copilot Instructions

## Pull request review tier

When reviewing a pull request, begin the one-sentence assessment that follows the review's headline verdict with the recommended tier, in this form:

**Tier 1 (human review) | Tier 2 (Copilot review) | Tier 3 (self-review):** followed by the rest of the assessment.

For example: "**Tier 2 (Copilot review):** The change is a contained, well-tested edge-case fix." Do not move the tier into the "What changed in this PR" section.

Check the tiers in order and recommend the first one that matches any part of the change.

- **Tier 1 (human review):** higher-risk changes, such as:
  - material changes to architecture docs
  - changes to system behavior or side effects, except minor bug fixes and well-tested minor features covered by Tier 2
  - contract changes to types, APIs or events
  - security changes, including auth and permissions
  - deployment configuration changes in OTK files (`il.yaml`, `deploy.yaml`, `resources/`) or GitHub Actions files (`.github/workflows/`)
  - removal of any tests or functionality
  - changes to data storage, schemas or data migrations
  - functionality changes without corresponding test changes
- **Tier 2 (Copilot review):** lower-risk changes, such as:
  - minor bug fixes, such as an edge case
  - a minor feature change with good test coverage
  - config value tweaks
  - refactorings with good test coverage and no behavior change
  - documentation added after the fact
  - documentation removed
- **Tier 3 (self-review):** no-risk changes, such as:
  - documentation polish and edge-case documentation
  - dependency patch bumps
  - typos, grammar fixes, rewording and formatting changes

If the pull request description states a lower tier than you recommend, say so.
