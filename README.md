# Beginner's Guide to GitHub Codespaces & DevContainers

This guide explains what a **DevContainer** is and walks you through setting up your assignment.

## 1. What is a DevContainer? (ELI15)
Imagine you're trying to bake a cake (write code), but your kitchen (your computer) is missing some tools. You have a spoon, but no whisk. You have an oven, but it's the wrong temperature.

A **DevContainer** is like a magically portable, fully-equipped kitchen that you can summon instantly.
- It comes with **exactly** the right tools (Python, specific libraries).
- It doesn't mess up your actual kitchen (your personal computer).
- Everyone who uses this "recipe" gets the *exact same* kitchen, so the cake turns out the same way every time.

In technical terms: It uses **Docker** to create a consistent coding environment defined by a simple text file (`devcontainer.json`).

## 2. Setup Guide

I have automatically created the necessary files for you in this folder.

### Step 1: Push to GitHub
For Codespaces to work, this code needs to be on GitHub.
1. Initialize a git repository if you haven't: `git init`
2. Add files: `git add .`
3. Commit: `git commit -m "Setup devcontainer for GA2"`
4. Push this folder to a **new public GitHub repository**.

### Step 2: Launch Codespaces
1. Go to your new repository page on GitHub.com.
2. Click the green **Code** button.
3. Click on the **Codespaces** tab.
4. Click **Create codespace on main**.

GitHub will now build your "magic kitchen." It will read the `.devcontainer/devcontainer.json` file I created, install Python, install the extensions (like `uv`), and run the setup command.

### Step 3: Get the Token
Once the Codespace is running (you'll see VS Code in your browser):
1. Look for the **Terminal** window at the bottom.
2. Run this command exactly:
   ```bash
   echo $GITHUB_REPOSITORY $GITHUB_TOKEN
   ```
3. Copy the output (it will be two things separated by a space: your repo name and a long secret code).
4. Paste that output into your assignment answer box.

## 3. FAQ

### What about my AI Pipe Token?
Your AI Pipe token is a secret key for using AI services.
- **Do NOT** paste your AI Pipe token into the terminal command above or the assignment box unless specifically asked for *that* token. The assignment asks for `$GITHUB_TOKEN`, which is different.
- **Safety**: I have created a `.gitignore` file that ignores `.env` files. If you need to store your AI token, create a file named `.env` and put it there. Git will ignore it, so it won't be pushed to the public world.

### Why `uv`?
`uv` is a very fast tool for installing Python packages (like a super-charged version of `pip`). We use it here because the assignment requested it!
