# Best Development Practices

## Pushing Changes

- Squash all commits before merging into staging
- The commit message that will get merged into staging once work in a feature branch is complete should be structured like the following:

  `<Issue #>:<Issue title>`

  `- <Issue description>`

  Example: 

    `Issue 1: Initialize repo and create basic administrative documents`
  
    `- Completed administrative tasks such as initializing the repo and create basic administrative documents, such as a README containing project description, tech stack, group members, etc. Additionally, created relevant milestones and labels for use in future issues.`

- Squashing commits on every commit can be done as follows:
  - `git add .` the changes you want to commit
  - `git commit -m "arbitrary message"`
  - `git rebase -i origin/master`
  - Change `pick` in your new commit (the one that has your arbitrary message), and change it to `s`
  - Save changes with `esc` then `:` + `w` + `q`
  - Then on the next screen, insert a `#` at the start of the line containing your arbitrary commit message.
  - Next, once again save changes with `esc` then `:` + `w` + `q`
  - Finally, execute `git push --force-with-lease` to push your changes

## Development Pipeline

- A new branch must be created for every issue that is worked on.
- Once the acceptance criteria has been satisfied for an issue, create a PR for the work on the branch.
- All PRs must get approved by all group members in order to be merged, and all PR feedback must be addressed.
- PRs are merged into the `staging` branch (after all feature branch commits are squashed into one with the above format), where the changes are verified once again.
- Finally, the single staging commit is merged into the `master` branch.
- Tentatively, a CI/CD Pipeline will be created for deployments to production (`master`).
