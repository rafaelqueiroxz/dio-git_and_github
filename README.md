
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
