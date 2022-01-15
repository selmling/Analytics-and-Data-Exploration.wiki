#### First initialization of a repo

The repo in this case is local and already exists, and you just want to put it on github

First create a repo on github.com

Within the local project folder, remove git:

```bash
rm .git /S/Q
```

Then, initialize a new git repo:

```bash
git init
```

Add all the files in your project to the repo:

```bash
git add .
```

Add a commit with comment:

```bash
git commit -m "initial commit"
```

Upload to repo:

```bash
git remote add origin URL
```

```bash
git push -u origin master
```
----

#### Pull repo

This is where a repo already exists on github.com but you want it on your local machine

First time:
```bash
git clone /path/to/repository
```

Thereafter:
```bash
git pull
```

----

#### Push repo

This is where you have a version of the repo locally, but need to push the updated files to github.com

```bash
git add .
```

```bash
git commit -m "Commit message"
```

```bash
git remote add origin <server url>
```

```bash
git push origin master
```

----

[https://rogerdudler.github.io/git-guide/](https://rogerdudler.github.io/git-guide/)

