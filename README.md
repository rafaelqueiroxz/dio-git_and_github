
# 💻 DIO | Git and GitHub

Repository created to store all the knowledge acquired during the Git and GitHub course from [Digital Innovation One (DIO)](https://dio.me/).

## 📖 Documentation

- [Documentation of Git](https://git-scm.com/docs/git).
- [Documentation of GitHub](https://docs.github.com/pt).

## 📝 Summary of the Course Lessons

|Lesson Title | Brief
|-----------|---------|
|Creating and cloning repositories | Key commands to get a Git repository on your machine|
|Saving changes to the local repository | Essential commands for saving changes using Git|
|Undoing changes in your local repository | Commands to undo changes using Git|
|Pushing and pulling changes with the remote repository | Exchange of information between local and remote repositories|
|Working with Branches – Creating, Merging, Deleting, and Handling Conflicts| The title speaks for itself.|
|Working with Branches – Useful day-to-day commands | Other commands available in Git|


# Creating and Cloning Repositories (Lesson 1)

**There are two ways to get a Git repository on your machine:**

- Transforming a standard directory that is not under version control into a Git repository;

- Cloning an existing Git repository.

### First option – Create a directory that will be turned into a Git repository.

To do this, we first create a folder using the command below in the Git Bash terminal.

```
mkdir folder-name
```

After that, enter the created folder using the command:

```
cd folder-name/
```
To turn the created directory into a local repository, we use the command:

```
git init
```
Next, create a repository with a README.md on GitHub, click the green "<> Code" button, and copy the HTTPS URL that appears on your screen.

With the URL copied, return to the Git Bash terminal and use the following command to connect your newly created local repository to a remote repository on GitHub:

```
git remote add origin https-url-of-repository-on-github
```

### Second option – clone an existing repository to your machine.

In the selected public repository, click the green "<> Code" button and then copy the HTTPS URL that appears.

Next, open the folder that will receive the cloned repository using Git Bash and type the following command:

```
git clone https-url-of-the-chosen-repository
```
* If you want the cloned repository folder to have a different name, simply type your preferred name after the HTTPS URL, as shown in the example below:

```
git clone https-url-of-the-chosen-repository creative_name
```

# Saving changes to the local repository (Lesson 2)

After turning a directory into a local repository, you can now add files to that repository and version-control it using Git.

A good example for understanding how this version control works is the README.md file, which can be created in your repository with the following command:

```
touch README.md
```

Now that the file has been created, you can customize it however you like. Consult the [GitHub documentation](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github) to learn how to write a good README using Markdown, and use tools like [readme.so](https://readme.so/) to preview your work. Once finished, open your .md file in a text editor and paste your Markdown code into it. That’s it! It’s that simple, you’ve created your README and can start version-controlling it.

Use the command below to view the status of your working tree and the files being managed in your repository.

```
git status
```
With the README.md ready, we can move it to the staging area, where the file waits to be committed. To do this, we use the command:

```
git add README.md
```

- If you have more than one modified file and want to add all changes to the staging area at once, do not run the command with each individual filename. Use the command below to add everything in a single step:

```
git add .
```
In the staging area, the files haven't been saved yet! They are waiting to be saved in a commit. To do this, we use the command:

```
git commit -m "message briefly describing the changes made"
```

You can access your commit history using the command below:

```
git log
```

- Git does not recognize empty directories in your repository.
Add a .gitkeep file to these directories so that they are recognized by Git!
- Not all files in your project need to be saved in a commit. To prevent them from being saved, add their names to the .gitignore file.

```
echo .env > .gitignore
```

# Undoing changes in your local repository (Lesson 3)

In day-to-day work, we might accidentally initialize a Git repository in the wrong folder or include an unwanted message or file in a commit.

So, before pushing the changes to the remote repository, we can go back and undo some changes in our project!

If you initialize a Git repository in the wrong directory, you can delete the `.git` file from that folder directly within Git Bash. Just run this command while inside the folder in question (the one that accidentally became a repository).

```
rm -rf .git
```
However, if you accidentally delete the content of your README and save the empty file, you can use this command to restore it.

```
git restore README.md
```

- Important: ensure that, when executing this command, you do not wish to save any of the changes made previously.

If you want to change the message of your last commit, use this command:

```
git commit --amend -m "new commit message"
```

Now, imagine you don't just want to modify the last commit, but rather undo it, reverting the project to a previous commit. To do this, we have three options for the `git reset` command:

### Git reset --soft

- First, use the `git log` command to access the commit history. Next, identify the commit you want the project to revert to and copy its hash code.

- After that, use the command below to restore the project:

```
git reset --soft *commit-hash-code*
```

- Once this is done, all files saved in commits subsequent to the selected commit are redirected to the staging area, awaiting a save via a new commit. You can see this by using the `git status` command in your Git Bash terminal.

### Git reset --mixed

- `git reset --mixed` is the default behavior of the `git reset` command, so you do not need to add the `--mixed` flag, as the `git reset` command alone is sufficient to perform a mixed reset.

- Using the command below, Git takes all files added in commits subsequent to the one specified by the hash code and adds them to your working tree, labeling them as "Untracked Files"—files that Git does not yet recognize and that need to be added to the staging area:

```
git reset --mixed *commit-hash-code*
```

- Now, to save the files created after the specified commit, you must first add them to the staging area using the command below:

```
git add .
```

- Next, use the command below to commit all changes made:

```
git commit -m "message-that-best-describes-your-changes"
```

### Git reset --hard

- Finally, there is the `--hard` option, which reverts the entire project to the commit specified by the hash code, permanently deleting all subsequently saved files.

- To do this, use the command below:

```
git reset --hard *commit-hash-code*
```

**Important**: Use the correct command depending on the change you wish to make to the project! Pay attention to the available options and use the one that best suits your needs!


If you use the `git log` command, you will have access to your project's valid commits (deleted commits will not be visible!). To access a more detailed history of the changes made to the project, use the following command:

```
git reflog
```

If you want to remove files from your staging area, you can use the command:

```
git reset *file-name*
```

Or this command:

```
git restore --staged *file-name*
```


# Pushing and pulling changes with the remote repository (Lesson 4)

In this part of the course, we learn how to push changes from our local repository to the remote repository, as well as how to modify files in the remote repository and pull those changes down locally.

After connecting your local project to a remote repository (use the command `git remote add origin *repository-https-address*`) and committing all local changes, use the following command to push all changes made to the project to the remote repository on GitHub:

```
git push -u origin main
```

- You can modify your files directly in the remote GitHub repository and commit those changes on the platform. Use the `edit file` button—marked with a pencil icon—located in the top-right corner of the file preview within the repository.

- Additionally, there is another way to edit your project directly on GitHub. Log in to your account on the platform and navigate to the repository containing the project you wish to modify. Then, press the `.` key on your keyboard; the site will switch to a layout identical to Visual Studio Code, allowing you to make changes to your project directly within the GitHub platform.

Finally, if you want to download the changes made in the repository (via the GitHub interface) to your local repository, use the command below:

```
git pull
```

# Working with Branches – Creating, Merging, Deleting, and Handling Conflicts (Lesson 5)

Simply put, a branch is a fork of your project.

- It is a movable pointer to a commit in the repository's history.
- When you create a new branch from an existing one, the new branch starts by pointing to the same commit as the branch you were on when it was created.

Imagine you want to add a new feature to your project but aren't sure if it will work. You create a new branch—essentially a parallel universe of your project—and test the new feature independently, without affecting the main branch or the current state of your project!

To create a new branch in your project, use the command:

```
git checkout -b *branch-name*
```

At the moment the branch is created, it points to the same commit as the branch it originated from (if it was the first time you created a branch in your project, it will likely point to the latest commit on the main branch).

Create a new commit on your new branch, and you will see that your new branch now points to this new commit, while the `main` branch continues to point to the same commit it was pointing to previously.

You can see this again by using the `git log` command in your Git Bash.

To return to your project's main branch, use the command below:

```
git checkout main
```

If you want the changes made in the new branch to be saved to your main branch, you will need to merge them. To do this, use this command while on your main branch:

```
git merge *branch-name*
```

After pushing all changes made in your new branch to the main branch, you can delete your new branch (now empty) with the following command:

```
git branch -d *branch-name*
```

- Use the `git branch` command to access all the branches in your project!

If you are modifying a project locally while a colleague pushes changes to the remote repository, conflicts will arise when you attempt to run `git push origin main`. To resolve this, run `git pull` on your Git Bash, open your local project, and choose which version you want to send to the remote repository. Once you have decided, delete the other version and use the commands `git add .` and `git commit -m ""` to save these changes. Finally, push the changes to the remote repository using the command `git push origin main`.


# Working with Branches – Useful day-to-day commands (Lesson 6)

In the conflict scenario seen earlier, we used the `git pull` command to trigger a merge conflict, allowing us to subsequently choose the best option and save it to the remote repository. This command is simply a combination of `git fetch` (which downloads the changes) and `git merge` (which merges those changes).

- To download changes made in the remote repository to your local repository without merging them into your local main branch, use the command:

```
git fetch origin main
```

- To compare your local main branch with the main branch of your remote repository, use the following command.

```
git diff main origin/main
```

- And finally, if you want to bring the changes from the remote `main` branch into your local `main` branch, use the following command:

```
git merge origin/main
```

If you are working with a repository that has many branches and, for some reason, want to clone only a specific branch to your local repository, use the command below:

```
git clone *repository-https-address* --branch *branch-name* --single-branch
```

If you are working on a branch and need to create another branch from it, but do not want your previous changes carried over to the new branch, you can temporarily stash the changes made in the parent branch so that the child branch does not inherit them. Use the command below to stash the modifications:

```
git stash
```

To access the changes stashed in your branch, use the command:

```
git stash list
```

Suppose you have finished working on the child branch and returned to the parent branch to complete your work. You have two options for retrieving the stashed changes. The first option restores the stashed changes and removes that entry from the `git stash list`. If this is your intention, use the command below:

```
git stash pop
```

However, if this change recurs during your work, you can bring it back and keep it in your list of archived changes using the command:

```
git stash apply
```
