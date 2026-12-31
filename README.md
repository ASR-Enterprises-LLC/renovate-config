# renovate-config: shared policy for automatic dependency updates

- **What:** The Renovate preset our repositories extend. Patch and minor updates and lockfile refreshes merge themselves after a 7-day wait and passing checks. Major versions, 0.x packages and GitHub Actions updates wait for a person.
- **For:** Every repository owned by ASR Enterprises, and the public repositories of its founder. ASR Enterprises builds and maintains it.
- **Runs:** The Mend Renovate GitHub app reads `default.json` from `main`. A change applies to every repository on its next Renovate run, so changes go through a pull request. No services or data.
- **Status:** In build (2026-12-18). Piloted on a few repositories before rollout.

Next steps: tracked privately.

## Use

New repositories in this organization pick up `default.json` when Renovate onboards them. To use it
from another account, put this in the repository's `renovate.json`:

```json
{ "extends": ["github>ASR-Enterprises-LLC/renovate-config"] }
```

A repository where every change needs a person's review extends the opt-out after the default:

```json
{
  "extends": [
    "github>ASR-Enterprises-LLC/renovate-config",
    "github>ASR-Enterprises-LLC/renovate-config:no-automerge"
  ]
}
```

## Policy

| Update | What happens |
|---|---|
| Patch and minor, runtime, 1.0+ | One grouped PR a week; merges itself when every check passes |
| Patch and minor, dev tools, 1.0+ | A separate grouped PR a week; merges itself when every check passes |
| Lockfile refresh | Weekly; merges itself when every check passes |
| 0.x packages | Grouped PR a week; never merges itself |
| Major versions | Wait for approval on the Dependency Dashboard; never merge themselves |
| GitHub Actions | Grouped PR; never merges itself |
| Security fixes | Own PR after a 3-day wait; patch and minor merge themselves |

Every new version waits 7 days after release before Renovate offers it. PRs open on Mondays (security fixes any day) and
merge Monday to Thursday, 8 AM to 6 PM Eastern. An open PR that merges itself
can pick up newer versions on any day. One that waits for a person changes only on Mondays, so it
stays as reviewed. Renovate never merges a repository with no checks,
and never merges a branch that anyone else has pushed to.
