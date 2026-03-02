# Lesson 1: Introduction to Git & GitHub

---

## What You Will Learn

By the end of this lesson, you will be able to:

- Understand what Git is and why we use it
- Understand what GitHub is
- Set up Git on your computer
- Initialize a Git repository
- Track and stage changes
- Commit your work
- Connect your local project to GitHub
- Push your work to GitHub

---

## 1. What is Git?

Imagine you are writing a long document. You save it as `essay.docx`. Then you make changes and save again. Then more changes. Now, if something goes wrong, how do you go back to an older version?

**Git** solves this problem for code. Git is a tool that tracks every change you make to your files over time. It is like a save history for your project. You can always go back to an earlier version
if something breaks.

Git runs on **your computer** (locally). It does not need the internet to work.

**Key idea:** Git keeps a full history of all your changes.

---

## 2. What is GitHub?

**GitHub** is a website where you can store your Git projects online.

Think of it like this:

- **Git** = the tool on your computer that tracks changes
- **GitHub** = the online storage where you upload your project

GitHub is useful because:

- Your code is safely backed up online
- Other developers can see your work
- You can work on the same project with a team

> Think of Git as your notebook and GitHub as a locker where you store copies of your notebook online.

Website: [https://github.com](https://github.com)

---

## 3. Basic Concepts You Need to Know

Before we start using Git, understand these three areas:

```

[ Working Directory ]  →  [ Staging Area ]  →  [ Repository (History) ]
```

| Term                  | What it means                                                 |
| --------------------- | ------------------------------------------------------------- |
| **Working Directory** | The folder on your computer where you write your code         |
| **Staging Area**      | A temporary hold where you place changes before saving them   |
| **Repository (Repo)** | The Git database that stores all your saved history (commits) |
| **Commit**            | A saved snapshot of your project at a point in time           |
| **Remote**            | A version of your project stored online (e.g. on GitHub)      |
| **Origin**            | The default nickname Git gives to your GitHub remote link     |
| **Master / Main**     | The default main branch of your project                       |

---

## 4. Setting Up Git

### Step 1 — Install Git

Download and install Git from: [https://git-scm.com](https://git-scm.com)

To check if Git is installed, open your terminal and run:

```bash
git --version
```

You should see something like: `git version 2.x.x`

---

### Step 2 — Configure Git (Do this once)

Tell Git your name and email. This gets attached to every commit you make.

```bash
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"
```

To confirm your settings:

```bash
git config --list
```

---

## 5. Starting a Git Project

### Step 3 — Initialize Git in your project folder

Navigate into your project folder in the terminal, then run:

```bash
git init
```

This creates a hidden `.git` folder inside your project. That folder is where Git stores all the history. **Do not delete it.**

You should see: `Initialized empty Git repository in ...`

---

## 6. Checking the Status of Your Files

At any time, you can ask Git: "What is going on in my project?"

```bash
git status
```

Git will tell you:

- Which files are new (untracked)
- Which files have been changed
- Which files are staged (ready to commit)

Run `git status` often. It is your best friend when working with Git.

---

## 7. Staging Changes

When you make changes to your files, Git sees them but does not save them yet. You first need to **stage** the changes.

Staging means: "I am selecting these changes to be included in my next save."

### Stage a specific file:

```bash
git add filename.html
```

### Stage all changed files at once:

```bash
git add .
```

The `.` means "add everything that has changed."

After staging, run `git status` again. You will see the files listed under "Changes to be committed" — they are now in the **staging area**.

---

## 8. Committing Changes

A **commit** is a permanent save of your staged changes. Every commit gets a message that describes what you did.

```bash
git commit -m "Your message here"
```

**Example:**

```bash
git commit -m "Add homepage HTML structure"
```

**Tips for writing good commit messages:**

- Keep it short and clear
- Write in present tense: "Add", "Fix", "Update" — not "Added" or "Fixed"
- Describe **what** you did, not **how**

After committing, run `git status` — you should see "nothing to commit, working tree clean."

---

## 9. Viewing Your Commit History

To see all the commits you have made:

```bash
git log
```

Each commit shows:

- A unique ID (long string of letters and numbers)
- The author name and email
- The date
- The commit message

Press `q` to exit the log view.

---

## 10. Connecting to GitHub

So far everything has been on your local machine. Now let us connect to GitHub so we can push our work online.

### Step 1 — Create a GitHub Account

Go to [https://github.com](https://github.com) and sign up for a free account.

### Step 2 — Create a New Repository on GitHub

1. Click the **+** button at the top right and select **New repository**
2. Give it a name (e.g. `my-project`)
3. Leave it as **Public** or choose **Private**
4. **Do NOT** check "Add a README file" (since we already have local files)
5. Click **Create repository**

GitHub will now show you a page with setup instructions. Copy the URL of your repository — it will look like:

```
https://github.com/your-username/my-project.git
```

### Step 3 — Link Your Local Project to GitHub

In your terminal, inside your project folder, run:

```bash
git remote add origin https://github.com/your-username/my-project.git
```

This command tells Git: "The online location called `origin` is at this GitHub URL."

To confirm the remote was added:

```bash
git remote -v
```

You should see your GitHub URL listed twice (fetch and push).

---

## 11. Pushing to GitHub

Now that your local project is linked to GitHub, you can push (upload) your commits.

### First push — set the upstream link:

```bash
git push -u origin master
```

- `push` = upload your commits to GitHub
- `-u` = link your local `master` branch to the remote `master` branch (you only need `-u` the first time)
- `origin` = the nickname for your GitHub remote
- `master` = the branch you are pushing

After the first push, for all future pushes you only need to type:

```bash
git push
```

Go to your GitHub repository page and refresh — you should now see your files there!

---

## 12. The Full Workflow (Summary)

Here is the full process from start to finish:

```
1. Make changes to your files
         ↓
2. git status          (see what changed)
         ↓
3. git add .           (stage the changes)
         ↓
4. git commit -m "..."  (save a snapshot)
         ↓
5. git push            (upload to GitHub)
```

---

## Quick Reference — Commands Learned in Lesson 1

| Command                                  | What it does                              |
| ---------------------------------------- | ----------------------------------------- |
| `git --version`                          | Check if Git is installed                 |
| `git config --global user.name "Name"`   | Set your name                             |
| `git config --global user.email "email"` | Set your email                            |
| `git init`                               | Initialize Git in a folder                |
| `git status`                             | See the current state of your files       |
| `git add filename`                       | Stage a specific file                     |
| `git add .`                              | Stage all changed files                   |
| `git commit -m "message"`                | Save a commit with a message              |
| `git log`                                | View commit history                       |
| `git remote add origin <url>`            | Link local project to GitHub              |
| `git remote -v`                          | View remote connections                   |
| `git push -u origin master`              | Push and link local to remote master      |
| `git push`                               | Push commits to GitHub (after first push) |

---

## Practice Exercise

1. Create a new folder called `git-practice` on your computer
2. Open the terminal inside that folder
3. Run `git init`
4. Create a file called `index.html` and write any basic HTML inside it
5. Run `git status` — what do you see?
6. Stage the file with `git add .`
7. Commit with a message: `"Add index.html"`
8. Create a repository on GitHub
9. Link your local project to the GitHub repo
10. Push your commit to GitHub
11. Go to GitHub and confirm your file is there


## Videos

1. [Git lesson](https://youtu.be/hwP7WQkmECE?si=OKv7i54qWvJuwqIl)
2. [Github lesson](https://youtu.be/a9u2yZvsqHA?si=zePM2aeea6MZcdfH)
