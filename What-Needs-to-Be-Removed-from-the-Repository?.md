In this lesson, we’ll talk about what should **not** be stored in a repository.

First, let’s consider a classic scenario that I see all the time in training projects. A student creates a new project, then connects it to a repository and makes the first commit. Next, they see that the following folders appear in the repository:

```
target
.idea
```

At first glance, that might not seem like a big deal. But now, every time, IDE settings get reset, and merge conflicts occur periodically—even if only one person is working on the training project. The reason is that there are several rules worth following when working with a repository.

---

## What Needs to Be Removed from the Repository

### Automatically Generated Files and Junk
Compiled binary files, build artifacts, temporary files that can be recreated from the source code.

### IDE or Build System Files
For example, `.idea`, `.vscode`, `node_modules` — if they are not needed for the project itself.

These files are generated automatically when importing a project into an IDE or when building the project. Also, IDE files uploaded to Git can affect your local settings. If this is a team project, the problems become even more significant.

---

### How to Remove These Files?

Simply deleting the `.idea` folder is not an option because it would cause the project to be recreated. Therefore, you need to mark it for removal in the repository but keep it locally:

```
git rm -rf --cached .idea
```

Let’s break down this command:

- **git rm** – removes files from the index (the staging area), and by default from the working directory unless additional options are specified.
- **-r (recursive)** – tells Git to recurse into directories; otherwise, Git won’t remove contents of nested folders.
- **-f (force)** – enforces removal. This flag helps bypass safety restrictions, confirming that you really want to remove these files from the index.
- **--cached** – tells Git: “Remove from the index, but leave the file(s) in the working directory.” Physically, the files (for example, `.idea`) remain in your system but are no longer tracked by Git.
- **.idea** – path or directory name (a hidden folder of the IDE, usually IntelliJ IDEA).

---

### System Files and Logs
Application and server logs, which may contain sensitive information (addresses, sessions, tokens).  
Environment configuration files (for example, `.env` with passwords).

To remove these, use the same command **without** the `--cached` flag:

```
git rm -rf logs
```

---

### Confidential Data and Secrets
Passwords, private SSH keys, API tokens, JWT keys, etc.  
Personal user data (PII — Personally Identifiable Information).

Here we touch on an interesting topic: we store environment settings in the `application.properties` file. This file should be in the repository because it contains default environment settings. But it **must not** contain real access keys—leave them empty or specify obvious placeholder keys (e.g., `secret`).

---

## What to Do Next

You need to configure the `.gitignore` file.  
`.gitignore` is a special file in a Git repository that specifies a list of files or directories that should **not** be tracked (committed). This helps avoid cluttering the repository with temporary, automatically generated, secret, or unnecessary files.

---

### How .gitignore Works
- Git will not track files and folders listed in `.gitignore`. That is, when you run `git status` or `git add .`, these files will not be added to the repository.
- The `.gitignore` file is usually located at the root of the repository (or in a desired directory for more flexible organization).
- The ignore rules in `.gitignore` are applied recursively to the folders where the `.gitignore` itself is located.
- Ignoring does not affect files that have **already** been added to the repository. If a file has already been committed, adding a line to `.gitignore` will not automatically remove it—you have to remove it manually (`git rm --cached <filename>`).
- You can set up global ignore rules so you don’t have to specify commonly ignored files (like system files) in every project.

---

### Format and Examples
Key points of .gitignore syntax:

1. Each line is a separate instruction.
2. The “#” symbol is used for comments.
3. Empty lines are ignored by Git.
4. Wildcards (glob patterns):
   - `*` matches any number of characters (except “/”).
   - `?` matches exactly one character (except “/”).
   - `**` matches any number of nested directories.
5. If a line ends with “/”, it means a **directory** is ignored.
6. If a path starts with “!`, that path is **not** ignored, even if it falls under a previous rule.

Here’s an example `.gitignore` for C++ or Java projects using CMake/Gradle:

```
# Ignore compiled binary files
*.o
*.so
*.exe
*.dll
*.class

# Ignore build directories
build/
bin/
out/

# CMake files (if not needed)
CMakeCache.txt
CMakeFiles/

# Ignore logs and temporary files
*.log
*.tmp

# IDE / editors
.idea/
.vscode/
*.iml

# System files
.DS_Store
Thumbs.db
```

**Explanations:**
- Compiled files and temporary build directories (`build/`, `bin/`, `out/`) are unnecessary in the repository.
- CMake files (like `CMakeCache.txt`) or Gradle files (like `*.iml`) can also be ignored if you don’t need to store them in the project.

---

### Using Exceptions in .gitignore
Sometimes you need to ignore an entire directory except for a specific file. In that case, you use “!”:

```
# Ignore everything in config/
config/*

# But do not ignore config/README.md
!config/README.md
```

As a result, no files from the `config/` folder will be tracked except for `README.md`.

---

It’s also worth mentioning the `git update-index` command:

```
git update-index --assume-unchanged /path/to/file
```

It lets you stop tracking changes in a specific file. Git will behave as if this file has not changed, even if you have local modifications.

This is a local setting that does not affect the repository as a whole and is not shared with other team members. Essentially, Git stops showing changes to that file on your machine, and when you run `git status` or `git diff`, you won’t see any differences.

**When might you need this?**  
- Temporarily making local changes to a file (for example, a configuration file) that you don’t want to commit to the shared repository.  
- Experimenting with a file already under version control without cluttering the commit history and without having to constantly revert changes.

**Important note:**  
`assume-unchanged` is just a local Git flag. If you run `git pull` and there are new changes to this file from others, conflicts may arise. To resume tracking changes in a file:

```
git update-index --no-assume-unchanged /path/to/file
```
