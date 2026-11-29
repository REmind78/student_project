<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS4u5WnDuaIaHQXNLdhAlNZnGAVGA4_CXDwoNp4ZPaI6ejEQi43m5s9Tdc&s=10" alt="GIT" width="300" />

# student_project

## A simple Python project for learning Git and GitHub.


### 1.Repository creation and the first commit
Create a project named student_project. Create the main.py file inside it.
print("Hello Student")
Create a Git Repository for the project.
Check Repository status.
Add to main.py Stage.
Create the first commit with the appropriate message.
View the history of commits.
Suggested message:
Initial commit


```
mkdir sudent_project
cd student_project
touch main.py
echo 'print("Hello Student")' >> main.py
git status
git init 
git status
git add main.py
git commit -m "The main.py file was created with its initial content."
git log
```


### 2.Change the file, commit and modify the last commit
Change the main.py file as follows:
print("Hello Student") print("Welcome to Python Course")
See the changes with git diff.
Stage the file.
Create a Commit with Add welcome message.
Add the following line:
print("Learning Git")
Amend the last commit with git commit --amend without creating a new commit.
Check the history with git log.

```
echo 'print("Welcome to Python Course")' >> main.py
git diff 
git commit -am "Add welcome message"
echo 'print("Learning Git")' >> main.py
git commit --amend
git log
```

### 3.Branch and Merge
Create a branch named feature and enter it.
Create the student.py file:
name = "Ali" grade = 18 print(f"Student: {name} - Grade: {grade}")
Commit student.py.
Go back to main branch.
In main.py, add the following line and commit:
print("Main branch update")
Merge feature branch with main branch.
Check with git log that the commits of both branches are in the history.

```
git checkout -b feature
touch student.py
git status
echo -e 'name = "Ali"\ngrade = 18\n\nprint(f"Student: {name} - Grade: {grade}")' > student.py
git add Student.py
git commit -m "The student file was created and initialized"
git switch master
echo 'print("Main branch update")' >> main.py
git commit -am "Main branch update"
git merge feature
git log
```

### 4.Stash and restore changes
In the main branch, add the following line to main.py, but do not commit it:
print("Temporary change")
Check Repository status.
Temporarily commit changes with git stash.
Create a new branch named bugfix and enter it.
Create the bug.txt file and write Bug fixed inside it.
Bug fixed
Commit bug.txt.
Go back to the previous branch.
Roll back stash changes with git stash pop or git stash apply.
Check if Temporary change is present again in main.py.

```
echo 'print("Temporary change")' >> main.py
git status
git stash
git checkout -b bugfix
echo 'Bug fixed' > bug.txt
git add bug.txt
git commit -m "bug.txt created"
git switch master
git stash pop
cat main.py
```

### 5.Reset and Revert
Create the secret.txt file and put the following text inside it:
This file should not be here.
Commit the file.
Find the error with git log commit.
Revert the effect of that commit with git revert, without removing the previous commit from history.
Check that secret.txt does not exist in the final state.
Create a test commit with the message Temporary commit.
Return that commit to its previous state with git reset.
Check the difference between reset and revert with git log.
Note: reset on shared repositories can change the history; Be careful before using on a real project.


```
echo 'This file should not be here.' > secret.txt
git commit -am "secret.txt created"
git log commit 
git revert a994bdfdc6ec3
git status
git commit -am "Temporary commit"
git reset e41587c4f6c
git log
```

### 6.GitHub, Remote, Push, Pull and Authentication
Part 1 — Building a Repository on GitHub
Move the student_project to GitHub and manage it with an online repository.
Create a new repository named student_project.
Set Repository to Public.
Create README.md file.
# Student Project A simple Python project for learning Git and GitHub.
Part 2 — Connecting Local Repository to GitHub
Add the related GitHub Remote.
View remotes.
Set the Remote name to origin.
Check out the main branch.
Push the project.
git remote -v
Section 3 - Branch and Upstream
Create a new branch feature/student-info.
Make changes in it and commit.
Push the branch to GitHub for the first time and set it upstream.
Check if you can do Push without setting Remote and Branch again after setting upstream.
Section 4 - Clone
Suppose you have another computer. Clone the repository in the student_project_copy folder.
Check the project files.
View remote branches.
Check origin.
Make a small change, commit and push.
Section 5 — Pull
Go back to the original version of the project and receive the changes pushed from the second computer.
Get the changes with git pull and check the result.
```
git remote add origin https://github.com/REmind78/student_project.git
git remote
git log
git status
git push origin master
git checkout -b features/student
touch student-info.py
git add student-info.py
git commit -m "student-info.py created"
git push -u origin features/student-info
```
