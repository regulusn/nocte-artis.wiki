For a more thorough tutorial and interactive experience, give [http://learngitbranching.js.org/](learn-git-branching) a try.

The following is a step-by-step guide to the typical process of creating, managing, and merging feature branches in Git. Some Agile/Scrum practices might sneak into this guide as well. Not strictly relevant to Git, but still useful to learn and use.

1. **IMPORTANT**: Before creating new branches or doing anything after not working for a while, be sure to do `git fetch -p` and `git pull` to make sure you have the latest changes and you’re not basing your branch off of old commits.
    * Also, make sure you’re on the master branch (unless you’re doing an experiment specific to the branch you’re already working on).
2. Create a new feature branch using `git checkout -b <branch name>` and make sure to give it a descriptive name (for example, `TASK123-create-cool-feature`).
    * Ideally, branch names should be prefixed with the task ID, which is typically identified by a category and ID number.
3. At this point just go with what you usually do with Git. Commit often, try to make your commits reasonably descriptive, and revert as necessary.
    * The nice thing about feature branches is that commit descriptions aren’t as important, since the branch name should mostly describe what’s being worked on anyway.
4. **OPTIONAL**: When you’re ready to start merging your branch to master, ensure all of your work is committed first, then do git rebase -i and squash all of your commits together.
    * If you’re not familiar with vim, you can type dw to delete the word the cursor is highlighted on (in this case, "pick"), then press I to enter insert mode and type out “squash”, and escape to go back to normal mode. Do this for each commit listed  When you’re done, press ZZ (with shift held down) to save and exit.
    * On the next screen you can type out a description of your squashed commits so that everything appears as one nice, neat commit.
    * **NOTE**: If you’ve pushed your code to the remote repository before you’re ready to merge, Git will complain about different commit history on remote. Do a `git log` to make sure your rebase has the correct commits, then do `git push -f` to force a push and overwrite the remote repository's history.
5. Once your work is committed and ready for merging, go ahead and do `git push` to update the remote repository.
    * If git complains about there being no upstream, copy and paste the command it suggests (usually a push with the `--set-upstream` flag and `origin/<branch name>`)
6. Next, set up a merge request on the GitHub repository. Typically, GitHub will display a link to quickly set up a merge request if you've recently pushed a branch or update.
    * Make sure your target branch is correct! Git defaults to `master`, but if you're trying to merge your branch into another feature branch, you will need to change it.
    * Give the merge request a description that includes, at minimum, a brief summary of the changes in the feature branch, any possible caveats or known issues introduced, and a link to the action item on Trello (if applicable).
    * **Any changes that may cause conflicts or modifies existing code that is used elsewhere should be reviewed when possible.** You can tag users that you want to review your code with an `@` to notify them, like so: [@regulusn](https://github.com/regulusn)
    * When reviewing code, make comments directly on files to identify specific issues or on the merge request to address something general to the branch. When everything looks good to you, comment "+1 code review" and give the MR a thumbs-up.
7. Once the merge request is approved and ready for a merge, simply click the merge button in your merge request.
    * If you do not have permission to merge to master, simply contact [regulusn](https://github.com/regulusn) to complete the merge process.