This is a very much work in progress.

Permanent branches:
- `dev-themes`: This is a branch for updating theme files (i.e., `.th.txt` extension files). Example work: coining new themes, improving existing themes, and deprecating old themes. 
- `dev-stories`: This is a branch for updating exiting story files (i.e., `.st.txt` extension files). Example work: improving theme motivations, improving story entries, adding new themes to existing stories, and deleting themes from stories. 

Thematically annotating a collection of stories for the first time is a common task. This is done by creating a new branch:
```
git checkout -b mycollection
git push --set-upstream origin mycollection
```
Annotate the stories on that branch. When completed, submit a pull request. The branch should be deleted after the pull requested is accepted.
