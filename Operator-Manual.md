## Notes

While dev is configured to index TDR snapshot hca_dev_20201203___20210426, reindexing will produce some expected failed notifications.
Refer to https://github.com/DataBiosphere/azul/labels/expected for details on the subgraphs that are known to fail. 


## Manual

- It is ***strongly recommend*** that you install smartgit [https://www.syntevo.com/smartgit/download/](https://www.syntevo.com/smartgit/download/)
- Ask to join the `Azul Operators` group on DataBiosphere via Slack
- Confirm access to Gitlab:
    1. Add your SSH key to your user account on Gitlab under the `Settings/SSH Keys` panel

     2. Confirm SSH access to the gitlab instance

    ```bash
    ssh -T git@ssh.gitlab.dev.singlecell.gi.ucsc.edu
    Welcome to GitLab, @amarjandu!
    ```
     3. Add the gitlab instances to the local working copy's `.git/config` file using:
    
    ```bash
    [remote "gitlab.dcp2.dev"]
        url = git@ssh.gitlab.dev.singlecell.gi.ucsc.edu:ucsc/azul
        fetch = +refs/heads/*:refs/remotes/gitlab.dcp2.dev/*
    [remote "gitlab.dcp2.prod"]
        url = git@ssh.gitlab.azul.data.humancellatlas.org:ucsc/azul.git
        fetch = +refs/heads/*:refs/remotes/gitlab.dcp2.prod/*
    ```
    4. Confirm access to fetch branches

    ```bash
    git fetch -v gitlab.dcp2.dev
    From ssh.gitlab.dev.singlecell.gi.ucsc.edu:ucsc/azul
    = [up to date]        develop                    -> gitlab.dcp2.dev/develop
    = [up to date]        issues/amar/2653-es-2-slow -> gitlab.dcp2.dev/issues/amar/2653-es-2-slow`
    ```

- Standardizing Remote Repository Names

   If the name of the remote repository on GitHub is set to `origin` it is recommended to rename the remote repository to `github`. Run:
   ```bash
   git remote rename origin github
   ```

- Review Counts

    When verifying accuracy of the `review count` label, search for the string `hannes-ucsc requested` on the PR page. Make sure to check for comments that indicate if a review count was not bumped.

- Reindexing Dev

    A timeout of the reindex build does not necessarily indicate a failure. Ultimately the queues are the authoritative source of truth for whether the build passes or fails.

    If the non-failed queues contain messages...wait, if failed queues contains messages, remove the messages from the failed queue, dump them into a file (`scripts/manage_queues.py dump -h`), open a issue on GitHub and attach the file to the issue.

- Git aliases

   Add these to the `~/.gitconfig` file:
   ```
   [alias]
   # https://www.atlassian.com/blog/git/advanced-git-aliases
   # For a local branch to the remote branch
   prv = reset --hard @{U}
   # For auto-squashing and rebasing
   prsq = "!f() { GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash ${1:-develop}; }; f" 
   ```
- Push Errors

   If an error occurs when pushing to the develop branch, ensure that the branch you would like to merge in is rebased on develop and 
   has completed its CI pipeline. If there is only one approval (from the primary reviewer) an operator may approve a PR that does not
   belong to them. If the PR has no approvals (for example, it belongs to the primary reviewer), the  operator may approve the PR and
   seek out another team member to perform the second needed review.
   When making such a pro-forma review, indicate this within the review summary ([example](https://github.com/DataBiosphere/azul/pull/2646#pullrequestreview-572818767))

- Handing off PR to new Operator

   Use this [filter](https://github.com/DataBiosphere/azul/pulls?q=is%3Apr+is%3Aopen+reviewed-by%3Ahannes-ucsc+review%3Aapproved) on the
   PR page to select the approved PRs then assign to the next operator.

- Slot Commitment Management

   When performing a reindex on `dev`, or `prod` we purchase a BigQuery slot commitment in order to reduce cost.
   From the `Reservation` tab in the [BigQuery Console](https://console.cloud.google.com/bigquery/). Press `Buy Slots`, for number of slots
   we currently use `100` slots, no additional features/changes of the slots are required.

   Next from the `Reservations` tab allocate `100` slots to the `default` reservation.

   Next from the `Assignments` tab create an assignment of the reservation to the google cloud project that is used by the stage. 
   You may need to start typing within the search box for selecting the `Organization`, currently there is an error within the UI.

- Using `sandbox` Label

   The operator sets `sandbox` label on a PR before pushing the PR branch to Gitlab. If the resulting sandbox build passes the PR is merged 
   and the label stays on. If the build fails the label is removed. Only one un-merged PR should have the label.

- Failures on `sandbox` IT

   If a failure is observed in the integration test while running a sandbox PR, an operator should do minor failure triage. First, check if
   the PR has the `reindex` tag. If so, run an early reindex and see if that resolves the failure. If not, determine if the 
   failure could have been caused by the changes in the PR. If so, there is no need to open up a new ticket. Bounce the PR back to the 
   "In progress" column and notify the author of the failure and ideally provide a link.

   In other occasions when the failure might be uncommon or irregular, it's suggested to open a new ticket describing the failure. These 
   types of infrequent failures tend to solve themselves on the second/third run of the IT job. While the the operator has discretion on 
   whether or not to open a new ticket, it is important to record unusual failures to determine their eventual frequency.

- Failures during reindex

   The status of the queues should be checked after a reindex. Use `python scripts/manage_queues.py` to identify any failed messages. If failed messages are found, document the failures within the PR that added the changes, triage against expected failures from existing issues, create new issues for unexpected failures, ping people on the Slack channel `#dcp2` about those issues, and finally clear the fail queues so they are empty for the next reindexing.

   For an example of how to document failures within a PR click [here](https://github.com/DataBiosphere/azul/pull/3050#issuecomment-840033931).

- Chain shortening 

   For the blocked PR, change the target branch to develop and rebase on develop using `--onto`. If rebasing is not straightforward, 
   let the PR author handle it. Last, remove the blocking relationship.

- Upgrading GitLab

   Occasionally it fall on the operator to upgrade the Azul GitLab instance.  If the current major version is `n` and the latest available 
   major version is greater than `n+1` (i.e. upgrading directly to the latest version would skip one or more major versions) then multiple 
   successive upgrades must be made, such that no upgrade skips a major version. For example, if the current version is 13.x.y
   and the latest available version is 15.x.y, then one would first upgrade to 14.x.y and then repeat the process to upgrade to 15.x.y.

   Before any changes are applied, stop the instance (do not terminate) and create a snapshot of its EBS volume. Edit 
   `terraform/gitlab/gitlab.tf.json.template.py`, updating the versions of the docker images for `gitlab-ce` and `gitlab-runner`. Then 
   `_select dev.gitlab`, `cd` to `terraform/gitlab`, and `make apply`. It may be necessary to set `CI_COMMIT_REF_NAME=develop` to work 
   around `check_branch`.
   
   The GitLab instance should be online again in 10 minutes or so. If it takes substantially longer, contact the lead.

- Running `make requirements_update`

   The operator can run `make requirements_update` when a PR contains [R] tag and the transitive dependencies have become outdated. The 
   changes can be [committed separately]( https://github.com/DataBiosphere/azul/issues/2899#issuecomment-804508017) with a title like: 
   ```[R] Update requirements```. 

- Reindexing prod

   To prevent prod from going down longer than necessary when merging a PR that requires a reindex, preemptively cancel the integration test
   before it runs, and run `early_reindex`.

## Github bot account

Continuous integration environments (Gitlab, Travis) may need a Github token to access Github's API. To avoid using a personal access token tied to any particular developer's account, we created a Google Group called `azul-group@ucsc.edu` of which Hannes and Trevor are owners. We then used that group email to register a bot account in Github. Apparently that's ok:

> User accounts are intended for humans, but you can give one to a robot, such as a continuous integration bot, if necessary.

(https://docs.github.com/en/github/getting-started-with-github/types-of-github-accounts#personal-user-accounts)

Only Hannes knows the Github password of the bot account but any member of the group can request the password to be reset. All members will receive the password reset email. Hannes and Trevor know the 2FA recovery codes. Hannes sent them to Trevor via Slack on 05/11/2021.