# Task 3 — Setup & Git Workflow

## 1. Install and verify tools
Install:
- Visual Studio Code
- Node.js (LTS)
- Git

Open a terminal and verify:
```bash
node --version
npm --version
git --version
```

Set your Git identity (use the name/email associated with your GitHub account):
```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## 2. Create a GitHub Hello World repository
1. Sign in to GitHub and create a public repository named `hello-world`.
2. Add a README file.
3. Clone it:
```bash
git clone https://github.com/YOUR-USERNAME/hello-world.git
cd hello-world
```
4. Create `hello.py` containing:
```python
print("Hello, World!")
```
5. Commit and push:
```bash
git add .
git commit -m "Add Hello World example"
git push origin main
```

## 3. Git workflow for this Week 1 submission
From the folder containing the three task folders:
```bash
git init
git add README.md
git commit -m "Add Week 1 submission overview"

git add Task-1-Portfolio
git commit -m "Build responsive HTML CSS portfolio"

git add Task-2-JavaScript-Basics
git commit -m "Add ten JavaScript fundamentals exercises"

git add Task-3-Setup-and-Git-Workflow
git commit -m "Document development setup and Git workflow"

git add .
git commit -m "Polish Week 1 task documentation"
```

Connect to your own empty GitHub repository and push:
```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## 4. Five-commit checklist
The commands above create five meaningful commits. Run `git log --oneline` to verify the commit history. Do not claim the commits are complete until you have actually run the commands and pushed them.

## 5. Submission checklist
- [ ] Node.js, npm, VS Code and Git installed
- [ ] Version commands run successfully
- [ ] GitHub Hello World repository created and pushed
- [ ] Week 1 project pushed to GitHub
- [ ] Five meaningful commits visible in repository history
- [ ] Portfolio opened and checked on desktop and mobile
- [ ] Live portfolio URL added to the submission form
