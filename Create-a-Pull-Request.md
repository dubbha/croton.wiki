### Pull Request rules

 - At least two approving reviews required for PRs.
 - All checks must pass before merging.
 - Prepend your PR title with "WIP:" if you don't want it to be merged just yet.
 - Squash/rebase to develop branch, keep the history linear.
 - Merge to higher branches.
 - Make commits of logical and atomic units.
 - Check format of your commit message

### Pull Request Description

Please describe what was done as detailed as possible. But keep the description simple and readable. Use verbs in present tense such as: 
* add
* fix
* update
* etc.

_**Nice to have:** Add labels: fe, be, db, mobile to PR or commit messages._

### Commit messages recommendations

Follow the [Conventional Commits](https://www.conventionalcommits.org/) convention in your commit messages.
Incorporate the Trello task number (if you have one) in your commits so that it can be tracked back to the initial issue, e.g.:
```
git commit -m "feat(42): add deep thought dependency"
```
This will not be enforced in a pre-commit hook though, we're not developing a library, nor using release scripts analyzing commit messages.

