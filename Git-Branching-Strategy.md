**TL;DR**: The following branching strategy is used on the project:
 - **feat/\***, **fix/\***, **chore/\***, **test/\*** (various "feature" branches, rebased to dev branch after review)
 - **dev** (auto-deployed to "dev" environment, linear history enforced)
 - **stage** (auto-deployed to "stage" environment on merge from dev branch)
 - **prod** (audo-deployed to "prod" environment on merge from stage branch)

**Reasoning points**:
 - We'd like to have as much auto-deployment as possible, and minimum amount of boilerplate and error-prone manual work.
 - Since we have demos, and are not planning a "true CD" releasing to prod every day, we need an intermediate env to prepare for a demo (e.g. stage/preprod), while still being able to go on with the active (future) feature development.
 - GitHub Flow would be the most "startup" strategy, if we'd be doing continuous deployments, like merge features to master several times a day and auto-deploy to prod. But that's not the case, we won't release before demo. So we can't use a by-the-book GitHub Flow.
 - Git Flow is too heavy and doesn't provide an answer for auto-deployment to the intermediate branch: release/* branches are manually created for each release, and then merged to master with manual/script tagging. master is where the prod code lives. We could use a non-versioned "release" branch, but would already be a deviation. So we can't use a by-the-book Git Flow.
 - GitLab Flow does look into the deployment side. It proposes to use a downstream after master: e.g. master is deployed to staging env, then master is merged into another branch like "prod" which is auto-deployed to "prod". This is the closest to what we try to achieve, but it gives no description of the pre-master branches, and also uses the "master" name, see below.
 - We'd like to have as much synchronization of the names used as possible. We'd like to avoid mismatches that need to be remembered (e.g. "feat"/"feature", "master"/"stage"). Ideally we'd like the names of "main" branches to correspond to the names of the envs they're being deployed to (e.g. "prod" branch deployed to "prod" env). Also we'd like to have "feature" branch names to correspond to the names we'll be using in commits (see [conventionalcommits.org](https://www.conventionalcommits.org/), e.g. "feat(1): ..." commit pushed to "feat/1" branch.
 - Following the "Black Lives Matter" movement in the US we'll be seeing more and more activity to stop using terminology like "master/slave", "whitelist/blacklist", e.g.:
    - [https://www.bbc.com/news/technology-53050955](https://www.bbc.com/news/technology-53050955)
    - [https://tools.ietf.org/id/draft-knodel-terminology-00.html](https://tools.ietf.org/id/draft-knodel-terminology-00.html)
   
   GitHub itself is moving away from the 'master' name, the name was never really descriptive anyway, it is not the last/prod branch in a GitLab Flow, so we don't really see a point of sticking to it.
 - Proposed is an optimal branching strategy considering deployments. Kind of a combination of Git Flow and GitLab Flow. A bit more complicated than GitHub Flow, but without the unneeded complexities of Git Flow, and more specific than GitLab Flow. Allows for auto-deployment on merge requests, does not require any manual release/* branch creation or master tagging. All the names are synced and easy to remember.