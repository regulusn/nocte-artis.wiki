For a more thorough tutorial and interactive experience, give [http://learngitbranching.js.org/](learn-git-branching) a try.

1. **IMPORTANT**: Before creating new branches or doing anything after not working for a while, be sure to do `git fetch -p` and `git pull` to make sure you have the latest changes and you’re not basing your branch off of old commits.
 * Also, make sure you’re on the master branch (unless you’re doing an experiment specific to the branch you’re already working on).
2. Create a new feature branch using `git checkout -b <branch name>` and make sure to give it a descriptive name (for example, `create-dao-interface`).
3. At this point just go with what you usually do with Git. Commit often, try to make your commits reasonably descriptive, and revert as necessary.
 * The nice thing about feature branches is that commit descriptions aren’t as important, since the branch name should mostly describe what’s being worked on anyway.
4. **OPTIONAL**: When you’re ready to start merging your branch to master, ensure all of your work is committed first, then do git rebase -i and squash all of your commits together.
 * If you’re not familiar with vim, you can type dw to delete the word the cursor is highlighted on (in this case, "pick"), then press I to enter insert mode and type out “squash”, and escape to go back to normal mode. Do this for each commit listed  When you’re done, press ZZ (with shift held down) to save and exit.
 * On the next screen you can type out a description of your squashed commits so that everything appears as one nice, neat commit.
 * **NOTE**: If you’ve pushed your code to the remote repository before you’re ready to merge, rebasing is a huge pain in the ass and it’s not worth doing. Just skip to step 5.
5. Once your work is committed and ready for merging, go ahead and do `git push` to update the remote repository.
 * If git complains about there being no upstream, copy and paste the command it suggests (usually a push with the `--set-upstream` flag and `origin/<branch name>`)
6. At this point, you have two options for merging the branch with master:
 * GUI Option
   * Go to the repo on GitHub and select your branch from the dropdown menu.
   * Open a pull request while viewing your branch to merge with master. Make sure to leave a description in the comment.
   * Most of the time, the merge should be able to work automagically. Once you do this, you’re done!
 * Command Line Option
   * First, switch to master branch by doing git checkout master.
   * Simply do `git merge <branch name>`, and git will attempt to merge automagically just as before.
   * If you have merge conflicts, you will need to resolve those in the source code before continuing the merge. Use `git commit` to resume and complete the merge.
