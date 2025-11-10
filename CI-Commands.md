## Staging

All PRs must be tested in our staging environment to make sure that it won’t break anything (if there’s a reason it cannot be tested in staging, it must be indicated in the PR description).

To trigger deployment to staging, you just have to comment `/deploy` as a comment in the PR.
> ![NOTE]
> It should be a regular comment inside of the first page of the PR; writing the command as a review on a file or line(s) will not trigger deployment.