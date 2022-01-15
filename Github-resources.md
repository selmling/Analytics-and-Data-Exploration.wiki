#### First initialization of a repo

The repo in this case is local and already exists, and you just want to put it on github.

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

first time:
```bash
git clone /path/to/repository
```

thereafter:
```bash
git pull
```

----

#### Push repo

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

