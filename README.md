
## Part 1 — Create GitHub Repository

 Open GitHub and log in.   
• Click + fi New repository.   
• Repository name: **DevOps-Week-02.**  
• Select Public.   
• Do not select “Add a README file”.  
• Click Create repository and keep the   repository URL ready.

## Part 2 — Create Project Folder in Ubuntu
Open Ubuntu and run

```
cd ~
mkdir DevOps-Week-02
cd DevOps-Week-02
pwd
```
## Part 3 — Initialize Git
• Initialize Git and configure your identity if required:  

```
git init
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global --list

```

## Part 4 — Create Project Files
• Create these files: README.md, index.html, app.txt, config.txt, notes.txt and .gitignore.

```
touch README.md index.html app.txt config.txt notes.txt .gitignore
ls -la
echo "# DevOps Week 02 Project" > README.md
echo "DevOps Application" > index.html
echo "Application information" > app.txt
echo "Application configuration" > config.txt
echo "Project notes" > notes.txt
echo "*.log" > .gitignore

```
## Part 5 — First Commit
 Check the status, add all files and create the first commit:

 ```
git status
git add .
git commit -m "Initial project setup"
git log --oneline

```
![](./image/Screenshot%20(16).png)

## Part 6 — Connect Local Project to GitHub
 Replace YOUR-USERNAME with your GitHub username and repository URL.

 ```
 git remote add origin https://github.com/YOUR-USERNAME/DevOps-Week-02.git
git remote -v
git branch -M main
git push -u origin main

```
## Part 7 — Create Feature Branch 1
Create the login feature branch, make a change, commit and push it:

```
git checkout -b feature-login
git branch
echo "Login feature added" >> app.txt
git diff
git add app.txt
git commit -m "Add login feature"
git push -u origin feature-login

```
## Part 8 — Create Feature Branch 2
Return to main, create the dashboard branch, make a different change, commit and push:

```
git checkout main
git checkout -b feature-dashboard
echo "Dashboard feature added" >> notes.txt
git add notes.txt
git commit -m "Add dashboard feature"
git push -u origin feature-dashboard
```
![](./image/Screenshot%20(17).png)


![](./image/Screenshot%20(18).png)

## Part 9 — Create and Merge Pull Request
• For a visible Pull Request, do not merge feature-login locally first. On GitHub open the repository fi Pull requests fi
New pull request. Select base: main and compare: feature-login. Create the PR with title Add login feature, then click
Merge pull request and Confirm merge.

```
After merging on GitHub, update local main:
git checkout main
git pull origin main
```

![](./image/Screenshot%20(19).png)


![](./image/Screenshot%20(20).png)

## Part 10 — Merge Feature Dashboard
• Merge the second feature branch into main and push:

```
git merge feature-dashboard
git push origin main
git log --oneline --graph --all
```
## Part 11 — Resolve a Merge Conflict (Optional)

 Create two different changes to the same line from main and feature-conflict to demonstrate conflict resolution.

 ```
git checkout main
git checkout -b feature-conflict
echo "Feature Conflict Branch" > app.txt
git add app.txt
git commit -m "Update app from conflict branch"
git checkout main
echo "Feature Main Branch" > app.txt
git add app.txt
git commit -m "Update app from main"
git merge feature-conflict
```

![](./image/Screenshot%20(21).png)

![](./image/Screenshot%20(22).png)

## Part 12 — Resolve the Conflict
• If a conflict appears, run git status and open app.txt. Remove the conflict markers and keep the required content, for
example both lines. Then complete the merge:
nano app.txt
**Save: Ctrl + O fi Enter fi Ctrl + X**

```
git add app.txt
git commit -m "Resolve merge conflict"
git status
git push origin main
```

![](./image/Screenshot%20(23).png)
