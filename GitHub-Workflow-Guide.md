# Common Tasks

## 1. Set Up Version Control Tools

Install:

[Git](https://git-scm.com/)

[VSCode](https://code.visualstudio.com/)

[GitHub CLI (optional but useful)](https://cli.github.com/)

Clone the Repository:

```
git clone https://github.com/Mentee-Group/model-view.git
cd model-view
```

## 2. Creating a New Branch

Always create a branch for your feature/fix so your work is isolated.

Format:

`git checkout -b feature/some-name`

Example:

`git checkout -b feature/upload-datasets`

`git checkout -b feature/issue-121`

The "feature/" in feature/some-name is part of a branch naming convention. It helps keep the branches organized and meaningful, especially as the project grows or multiple people contribute. GitHub and most tools will show this nested under a feature "folder" in the branch list — purely for organizational purposes. The "some-name" is a short identifier. A small description or an issue number/ID is common.

Possible Conventions:

| Prefix        | Purpose                                    |
| ------------- | ------------------------------------------ |
| `feature/`    | For new features being developed           |
| `bugfix/`     | For fixing bugs                            |
| `hotfix/`     | For urgent fixes that go directly to main  |
| `maintenance/`| For maintenance (docs, refactoring, etc.)  |
| `experiment/` | For experimental or spike work             |


## 3. Making Changes in VSCode

Open VSCode in the repo folder:

`cd model-view`

Make sure you are on the proper branch.

Make your changes in the appropriate files.

After making changes, stage and commit:

```
git add .
git commit -m "Short comment explaining change"
```

## 4. Push Your Changes to GitHub

If You’re Pushing a New Branch for the first time you’ll need to set the upstream tracking like this:

`git push -u origin feature/your-branch-name`

The -u (or --set-upstream) tells Git to remember that your local branch is linked to origin/feature/your-branch-name. After that, you can simply do:

`git push`


## 5. Open a Pull Request (PR)

Once pushed, go to the [GitHub repo](https://github.com/Mentee-Group/model-view) and you'll see a “Compare & pull request” button. Click it and:

Give your PR a title and brief description.

Mention the issue number being fixed.

Submit it.

## 6. Keep Your Branch Updated


# Helpful VSCode Tips

* Use the Source Control panel (left sidebar) to commit and push without the command line.

* Install the GitHub Pull Requests and Issues extension for reviewing/creating PRs directly inside VSCode.

* Use .env and .gitignore to avoid committing secrets and config files.


# Cleaning Up

After a branc has been merged, navigate to the repository's pull requests, find the merged pull request, and then click the trashcan icon to delete the branch. 

As an alternative, using the git commmand line:

```
git branch -d feature/some-name
git push origin --delete <branch_name>
```

This ensures the branch is deleted both locally and from the repository in Github.
