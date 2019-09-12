## Core branches

- `master` --- **Permanent**
  - For the next release.
  - Tags: _none_
- `release/vX.Y` --- **Permanent**
  - Branched from `master`.
  - For released product version `X.Y`.
  - Tags: `vX.Y.Z`, `vX.Y.Z-preview.N`
- `release/vX.Y.Z-hotfix.#` --- **Permanent _if created_**
  - Branched from tag `vX.Y.Z` on branch `release/vX.Y`.
    - Instigated by work item `#`.
  - For urgent re-release of "non-universal" changes for product version `X.Y.Z`.
    - _Non-universal_ here means "not applicable to all users".
  - Tags: `vX.Y.Z-hotfix.#.N`
- `vnext/#` --- **Transient**
  - Branched from and merges to `master`.
  - Resolves work item `#` for the next release.
- `vX.Y/#` --- **Transient**
  - Branched from and merges to `release/v*`.
  - Resolves work item `#` for released product version `X.Y`.
- `vX.Y.Z/#` --- **Transient**
  - Branched from and merges to `release/vX.Y.Z-hotfix.##`.
  - Resolves work item `#` for urgent re-releases of product version `X.Y.Z`.
- `fi/{targetVersion}={sourceVersion}` --- **Transient**
  - Branched from and merged to a version-specific (permanent) target branch.
  - Intended to accept a merge from a version-specific (permanent) source branch.
  - Allows forward integrations from source to target.
    - The latter should have been originally branched from the former.
    - Example: `fi/v2.5=vnext`

### Pre-release version numbering for hotfixes and pre-alpha status

The identifier `N` in `vX.Y.Z-hotfix.#.N` and `vX.Y.Z-preview.N` tags **always starts from one (`1`)**.

When the relevant branches are created, before the first tag exists, the version number in the app can be set to zero (`0`). Otherwise the version number in the app should be updated to the tag value before the tag is applied.

## Supplemental branches

- `support/#`
  - Branched from anything.
  - For changes that
    1. can't be included in a regular or hotfix release but
    1. are still required in order to support a customer.
  - Resolves work item `#`.
- `user/ABC`
  - Branched from anything.
  - For personal development by user `ABC`.
- `experimental/xyz`
  - Branched from anything.
  - For experimentation related to topic `xyz`.
- `archive/xyz`
  - Branched from any `prefix/xyz` and **locked**.
  - For "cold storage" of inactive branches whose histories are not otherwise preserved.

## Tags

**We always tag any commit from which we have built and distributed a binary executable.**

This includes both public distributions (releases) and internal distributions (alpha and beta previews).

Tag format is essentially a [semver](https://semver.org/) label, with our own conventions and constraints. By way of some examples:

- `v2.5.0` --- Wide release (major version's first release)
- `v2.5.1` --- Wide release (major version's first patch)
- `v2.5.1-hotfix.1234.1` --- Limited release (e.g. "quick" fixes for specific customers)
- `v2.6.0-preview.1` --- Mid-year, alpha, or beta testing
- `v2.6.0-preview.2` --- Mid-year, alpha, or beta testing

An attempt at a pseudo-regex for this format: `vX.Y.Z(-(hotfix|preview).N)?`

Note that this format is strict. No other label components or literals are allowed without team consultation and good justification.

Clarifying terminology: PMED's "major" version number is semver's minor version number (the Y in X.Y.Z).

## Prefixes and suffixes for branch names

Descriptive **suffixes** are always allowed for branch names. Here's an example of an acceptable suffixed branch name:

`vnext/1234-prevent-foobar-invalidation`

Categorizing **prefixes** are not recommended but may be approved for use by the team. Major sub-products might like to do this. For example, the PMED Calibrator product has used `CAT` as a prefix in the past, so an approved branching model might be any or all of the following:

- `CAT/master`
- `CAT/release/v1.0`
- `CAT/vnext/1234`
- `CAT/v1.0/5678`

## Cherry-picking

To apply a given set of changes to more than one target branch, we use one transient source branch per permanent target branch (always following the branch creation & naming strategy described above).

To avoid manually reapplying changes in multiple branches, we use git cherry-picking to apply changes from the branch in which the work was first done.

For example, if there is a bug work item with ID 1234 and this bug must be resolved for the next version as well as v2.5, then two transient branches are always created: `vnext/1234` and `v2.5/1234`. The work is done in one of these two branches (and is PR'd & merged to its target), and then those commits are cherry-picked into the other branch (which is then PR'd & merged to its target).

If cherry-picking a specific set of changes is ever problematic, we simply manually reapply changes.

Azure Repos docs on cherry picking:

- [Copy changes with cherry-pick](https://docs.microsoft.com/en-us/azure/devops/repos/git/cherry-pick?view=azure-devops&tabs=visual-studio)
- [Cherry-pick a pull request](https://docs.microsoft.com/en-us/azure/devops/repos/git/pull-requests?view=azure-devops#cherry-pick-a-pull-request)

## Pull requests (PRs)

- MUST NOT squash,
- MUST complete their work items, and
- MUST delete their source branch.

The team may _together_ approve justified exceptions to these policies.

## "Square of Success"

To guarantee a successful PR merge from a topic branch (e.g. `vnext/#` or `v*/#`) back to its source branch (e.g. `master` or `release/v*`), do the following **local** git operations:

1. Checkout the target branch.
1. Pull.
1. Checkout the topic branch.
1. Merge from the target to the topic.
1. If there are any conflicts, resolve them and commit the changes.
1. Push.
