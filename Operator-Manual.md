# Operator Notes

- ***Strongly recommend*** that you install smartgit [https://www.syntevo.com/smartgit/download/](https://www.syntevo.com/smartgit/download/)
- Ask to join the `Azul Operators` group on DataBiosphere via Slack
- Confirm access to Gitlab:
    1. Add your SSH key to your user account on Gitlab under the `Settings/SSH Keys` panel

     2. Confirm SSH access to the gitlab instance

    ```bash
    ssh -T [git@ssh.gitlab.dev.singlecell.gi.ucsc.edu](mailto:git@ssh.gitlab.dev.singlecell.gi.ucsc.edu)
    Welcome to GitLab, @amarjandu!
    ```

    3. Confirm access to fetch branches

    ```bash
    git fetch -v gitlab.dcp2.dev
    From [ssh.gitlab.dev.singlecell.gi.ucsc.edu](http://ssh.gitlab.dev.singlecell.gi.ucsc.edu/):ucsc/azul
    = [up to date]        develop                    -> gitlab.dcp2.dev/develop
    = [up to date]        issues/amar/2653-es-2-slow -> gitlab.dcp2.dev/issues/amar/2653-es-2-slow`
    ```

- Review Counts

    When verifying accuracy of the `review count` label, search for the string `hannes-ucsc requested` on the PR page. Make sure to check for comments that indicate if a review count was not bumped.

- Re-indexing Dev

    A timeout of the reindex build does not necessarily indicate a failure. Ultimately the queues are the authoritative source of truth for whether the build passes or fails.

    If the non-failed queues contain messages...wait, if failed queues contains messages, remove the messages from the failed queue, dump them into a file (`scripts/manage_queues.py dump -h`), open a issue on github and attach the file to the issue.