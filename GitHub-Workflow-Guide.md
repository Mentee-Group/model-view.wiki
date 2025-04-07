# Common Tasks

## 1. Set Up Version Control Tools

Install:

[Git](https://git-scm.com/)

[VSCode](https://code.visualstudio.com/)

[GitHub CLI (optional but useful)](https://cli.github.com/)

Clone the Repository:

`git clone https://github.com/Mentee-Group/model-view.git`

`cd model-view`

## 2. Creating a New Branch

Always create a branch for your feature/fix so your work is isolated.

Format:

`git checkout -b feature/short-description`

Example:

`git checkout -b feature/upload-datasets`

## 3. Making Changes in VSCode

1. Open VSCode in the repo folder:

`cd model-view`

2. Make sure you are on the proper branch.

3. Make your changes in the appropriate files.

4. After making changes, stage and commit:

`git add .`

`git commit -m "Short comment explaining change"`

## 4. Push Your Changes to GitHub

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


