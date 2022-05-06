#### First initialization of a repo

The repo in this case is local and already exists, and you just want to put it on github

1. Create a repo on github.com

2. Within the local project folder, remove git:

    ```bash
    rm .git /S/Q
    ```

3. Initialize a new git repo:

    ```bash
    git init
    ```

4. Add all the files in your project to the repo:

    ```bash
    git add .
    ```

5. Add a commit with comment:

    ```bash
    git commit -m "initial commit"
    ```

6. Upload to repo:

    ```bash
    git remote add origin URL
    ```

    ```bash
    git push -u origin master
    ```

    \* Note that github will need a personal access token instead of a password -- see [github docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) on the matter to resolve.
----

#### Pull repo

This is where a repo already exists on github.com but you want it on your local machine

- First time:

    ```bash
    git clone /path/to/repository
    ```

- Thereafter:

    ```bash
    git pull
    ```

----

#### Push repo

This is where you have a version of the repo locally, but need to push the updated files to github.com

1. Add the new files:
    ```bash
    git add .
    ```

2. Commit new files with a message:
    ```bash
    git commit -m "Commit message"
    ```

3. Point to target github repo (only run this on first push):
    ```bash
    git remote add origin <server url>
    ```

4. Push your commit to the repo:
    ```bash
    git push origin master
    ```
    \* Note that if this command hangs after the `Total` line, see [this](https://stackoverflow.com/a/68711337) SO post. 
----
#### Resources:

[https://rogerdudler.github.io/git-guide/](https://rogerdudler.github.io/git-guide/)

