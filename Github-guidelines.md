# Github Guidelines

_This guide is designed for those using git on a unix-based terminal_

_If using VSCode to make a pull requests, refer to [Sachinsf.com](https://www.sachinsf.com/how-to-push-the-code-from-vs-code-to-github/)_

## How to participate

1. Assign yourself to an open git issue
    - To suggest a new feature or bugfix:
      - Check it does not already exist first! If it doesn't then:
      - Open github issue
      - Label it accordingly
      - Discuss with project members on discord or through github
2. Create a branch with `<issue-number>-<branch-descriptor>` naming scheme [ *(see article)*](https://deepsource.io/blog/git-branch-naming-conventions/)
3. Work on assigned issue
    - Try not to go outside the scope of the git issue
      - discuss with project members if you end up having to implement new features outside of the original scope
4. Sync branch with dev
5. Create remote branch and push to that branch
6. Start the [pull request process](#pull-request=process)

## Pull Request Process

1. Create branch with correct naming scheme (see [section](#how-to-participate))
2. Ensure code is working properly and passed all tests (see [section](#testing))
3. Open PR (against dev branch)
4. Code review must be completed by running the code and tests, and ensuring code meets our coding standards (see [section](#coding-style))
    - *review is not necessary if PR is related to documentation or project maintenance*
5. Upon approving PR:
    - Close the github issue that the PR for
    - Delete PR branch
    - Merge PR into `dev` branch (*just merge PR to main if its related to documenation or project maintenance*)

## Git workflow: Issue branch workflow

- Branches are created from issues/ tasks
- Branches have the same name of its issue id#
- One Branch per issue and one issue per branch
- see [article](https://medium.com/flexisaf/git-workflow-for-your-project-3d9dbdc5f8e2)

## Pulling PR into local workspace for review

_Problem:_ Need to save your work in your own local repository and pull a pull review request to do a review of the code

_Notes are based on this [article](https://bocoup.com/blog/git-workflow-walkthrough-reviewing-pull-requests-local)_
- **NOTE**: This step is mainly for when git doesn't let you switch to another branch without first committing your changes to prevent losing your work
  - You might not need to do this  
- Save your work (two methods)
  - Commit your work
    - commits are for changes that you want to push to production eventually
    ```bash
    # Stage ALL changes for commit
    git add .

    # Commit your work
    git commit -m "Description of the changes..."
    ```
  - Stash your work
    - stashes are for local changes that you want to save temporarily because you need to work on another branch or for some other reason that requires you to leave the branch
    ```bash
    # stashes all changes
    git stash save --all "Description of the changes..."

    # view your stashes
    git stash list

    # to restore your stash and your workspace to the way it was
    git stash pop
    ```
- Pull Down PR branch
  - This is where you pull a read-only copy of the Pull Request so you can review it and run it on your computer
  ```bash
  # ID - numerical ID assigned to the PR; found in the PR URL or on top of the PR page
  # BRANCHNAME - the name you want to use for the branch you are creating to review the PR
  git fetch origin pull/ID/head:BRANCHNAME

  # Switch to the newly fetched PR branch
  git checkout BRANCHNAME
  ```

- Review Pull Request
  - Run application to ensure it works
  - Run any tests if available
  - Verify Pull Request successfully solves the git issue its based on
  - Submit your review and approve or deny the PR on github
  - Delete PR branch and return your workspace to its original state (`git checkout ...` or `git stash pop`)
