# Suggest Edit

## Context

Azure DevOps contains [Suggestions](https://devblogs.microsoft.com/devops/introducing-the-new-pull-request-experience-for-azure-repos/#add-suggested-changes-and-commit-within-a-pull-request) but this is mainly used for small syntax fix or typos. However, in most cases of refactoring the code changes are not contained to a single or consecutive lines. There is no good way to suggest edits that span multiple lines or files to the author of PR.

## Feature

This extension provides a mechanism to suggest diffs of staged changes to the author as a [git patch](https://git-scm.com/docs/diff-generate-patch). As a reviewer, once you have checked out the PR, you can make necessary changes that you would want to suggest and stage them (do not commit them). From the command palette select `AzDO Pull Requests: Suggest Edit`. The extension will create a patch document and submit it as a comment on the PR. Azure DevOps will render this as any other comment with body containing the diff in markdown code block. However the reviewer can open the PR *description* page on VS Code and the extension will show an additional *Apply Patch* button on this comment. *Apply Patch* will `git apply` the patch on the checkout PR.
