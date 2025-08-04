# 🚀 Git & GitHub Guide & Exercises

-------------------------------------


## 🧐 What is GitHub?

GitHub is a platform that lets you:

- 🤝 Collaborate effectively online using Git
- 🌍 Contribute to open-source projects
- ⭐ Follow developers, discover, and star repositories
- 📢 Showcase your work and invite collaboration
- 📈 Demonstrate your active projects and skills
- 📚 Learn by exploring others’ code
Learn more:
Watch this video introduction to Git & GitHub:
[![Watch the video](https://img.youtube.com/vi/EVe3UBGEc_s/0.jpg)](https://www.youtube.com/watch?v=EVe3UBGEc_s)




# 🚀 Git & GitHub Guide & Exercises

## 📝 Exercise 1: Using Git with a Remote Repository

- 🆕 Create and clone a new repository on your local machine
- 🌿 Create a new branch
- 💾 Commit and push changes to the new branch
- 📬 Open a Pull Request (PR)
- 👀 Review code and approve the pull request
- 🔀 Merge the branch into the main branch
    - ⚠️ Handle merge conflicts if they occur
- 🔄 Synchronize branches (make sure everything is up to date)
- 🔁 Open, approve, and merge pull requests as needed


## 🤝 Exercise 2: Let’s Work in Pairs

### Step 1: New Repository Setup

- 👤 **ONE:** Creates a new public repo on GitHub with:
    - 📄 README.md
    - 🚫 .gitignore
    - 📜 MIT License
- 🙋 Invites partner as collaborator
- 👥 **BOTH:** Clone the repo to your machines

### Step 2: Working with Branches

- 🔧 **BOTH:** Create and switch to a new branch locally:
    
    ```bash
    git switch -c <new_branch>
    ```
    
- ✍️ **BOTH:** Make some changes! Create a new file, then add and commit your change:
    
    ```bash
    git add .
    git commit -m "Your commit message"
    ```
    
- 📤 **BOTH:** Push your local branch to a new remote branch:
    
    ```bash
    git push --set-upstream origin <branch_name>
    ```
    

### Step 3: Pull Request & Code Review

- 👤 **ONE:** Opens a pull request and adds partner as a reviewer
- 👥 **TWO:** Reviews the changes and approves the pull request

### Step 4: Merge Branch

- 👤 **ONE:** Merges the approved pull request into the main branch and deletes the remote branch

### Step 5: Syncing Branches Locally

- 🔄 The branch of **TWO** will now be behind the main branch
- 🔄 Sync changes:
    
    ```bash
    git switch main
    git pull
    git switch <branch_name>
    git merge main
    
    ```
    
- 📝 Add a commit message if necessary (vim will open automatically) and push changes again:
    
    ```bash
    git push -u origin <branch_name>
    ```
    

> ⚠️ Note: Merging should be done by the person who opened the pull request.
> 

---

## 🔄 Exercise 3: Second Pull Request (Role Swap)

- 👤 **TWO:** Opens a pull request for their branch
- 👤 **ONE:** Reviews and approves the pull request
- 👤 **TWO:** Merges the approved pull request into the main branch and deletes the remote branch
- 👥 **BOTH:** Switch to the main branch locally and pull the latest changes

---

## 🤔 Reflection Questions

- What challenges did you encounter while collaborating using Git and GitHub?
- How did you resolve any merge conflicts?
- What did you learn from reviewing your partner’s code?
- How do branches help improve collaboration?
- What best practices will you adopt when working with Git and GitHub?

---

## 📚 Resources

- 🎥 Git Basics Video: https://www.youtube.com/watch?v=_OZVJpLHUaI
- 📖 Official Git Reference Manual: https://www.git-scm.com/docs
- 📘 Pro Git Book (Online): https://www.git-scm.com/book/en/v2
