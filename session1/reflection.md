Question 1: 
Why is commit history useful in maintenance? Give one situation and refer to your commits.

Answer: 
Each commit records the change, its message, author and date, so I can see what changed and why. This helps me investigate problems and understand past decisions.

Situation: 
If I edit the README and later find a mistake, I can use git log to find my earlier commits and git diff to check exactly what I changed.

Question 2: 
Difference between Git and GitHub, using your two repos as examples.

Answer: 
Git is the tool on my computer that tracks changes. GitHub is an online host that stores and shares Git repositories.

Example: 
scm-lab-evidence has commits on my computer, and after git push, a copy appears on GitHub.

Question 3: 
Why use a branch and pull request instead of changing main? What risk does this reduce?

Answer: 
A branch keeps unfinished work away from main, and a pull request lets someone review changes before they are merged. This reduces the risk of merging untested or incorrect code into the main version.

Question 4: 
Which commands changed only your computer, and which changed GitHub?

Answer: 
Commands like git add, git commit, git switch and git merge changed only my local repository. git push, git pull and git clone work with GitHub.

#Corrected Concept Table
| Term         | Definition                                                                         |
|--------------|------------------------------------------------------------------------------------|
| Repository   | The project folder and all of its history.                                         |
| Working tree | The files you are currently working on and editing.                                |
| Staging area | The changes you choose to include in the next commit.                              |
| Commit       | A saved version of your project, with details like who made it and when.           |
| Branch       | A separate line of work where you can make changes without affecting the main code.|
| Merge        | Combining changes from different branches.                                         |
| Remote       | A copy of your repository stored somewhere else, such as GitHub.                   |
| Push         | Uploads your local commits to the remote repository.                               |
| Pull         | Fetches new commits from the remote and merges them into your current branch.      |
| Clone        | Copies a remote repository to your computer for the first time.                    |