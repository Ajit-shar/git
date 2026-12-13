Git & GitHub Task

Welcome! This short hands-on exercise will walk you through cloning a repository, creating a branch, making a commit, and pushing your work to GitHub.

Prerequisites

Git installed on your computer

A GitHub account

Git configured with your name and email:

git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"


Your Tasks

1. Clone the Repository

Open your terminal and run:

git clone https://github.com/Ajit-shar/git.git
cd git


2. Create Your Own Branch

Create and switch to a branch using your own name (no spaces, use hyphens):

git checkout -b your-name


Example: git checkout -b aarav-sharma

3. Add Your File

Inside the repository folder, create a new Markdown file named after yourself (for example, aarav-sharma.md) and add the following details:

# Aarav Sharma

- **GitHub Username:** @aaravsharma
- **Currently Learning:** Git, GitHub, and Web Development
- **One Goal for This Month:** Build and deploy my first project


4. Check Status, Stage, and Commit

Check which files have changed:

git status


Stage your new file and commit it with a clear message:

git add your-name.md
git commit -m "Add submission for Your Name"


5. Push Your Branch to GitHub

Push your branch to the remote repository:

git push -u origin your-name


6. (Bonus) Open a Pull Request

Go to https://github.com/Ajit-shar/git in your browser.

Click Compare & pull request next to your branch notification.

Add a short title (e.g., Add submission: Your Name) and click Create pull request.

Submission Checklist

[ ] Cloned the repository locally

[ ] Created a branch with your name

[ ] Added your-name.md with your details

[ ] Committed your changes with a clear message

[ ] Pushed your branch to GitHub
