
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
