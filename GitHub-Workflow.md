This is a very much work in progress.

Permanent branch names follow the naming convention `dev-*`. Currently, there are two such permanent branches:
- `dev-themes`: This is a branch for updating theme files (i.e., `.th.txt` extension files). Example work: coining new themes, improving existing themes, and deprecating old themes. 
- `dev-stories`: This is a branch for updating existing story files (i.e., `.st.txt` extension files). Example work: improving theme motivations, improving story entries, adding new themes to existing stories, and deleting themes from stories. 

When merging a pull request from a permanent branch, choose the **Create a merge commit** option.

![merge-pull-request-options](https://github.com/user-attachments/assets/f65fcda3-a385-457a-991f-923b4db4ab4e)

Choose the **Squash and merge** option when merging pull requests from feature branches, and delete the branch afterwards.
A squash merge puts the branch's work on master as one new commit, so the branch's own commits never reach master.
If anyone keeps committing on a squash-merged branch, the next merge from master brings the same work in twice.
Either delete the branch after a squash merge, or reset it to master before anyone commits to it again.

For a long-lived branch that stays in use after the merge (a decade of films, a TV series), choose **Create a merge commit** instead and keep working on the branch.
Never rebase a shared branch onto master and push the result: the rebased commits are copies, and the originals stay on the branch.

Thematically annotating a collection of stories for the first time is a common task. This is done by creating a new branch:
```
git checkout -b mycollection
git push --set-upstream origin mycollection
```
Annotate the stories on that branch. When completed, submit a pull request. The branch should be deleted after the pull request is accepted.
