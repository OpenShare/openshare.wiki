## 👋👋 Hello! Looking to contribute to OpenShare?

We're always looking to improve OpenShare.  This guide should help you get started.


### making changes

We provide two npm scripts that should make creating changes to OpenShare easier.

1. `npm run dev`:  Run this command when you will be making changes. This will start a static file server on port 8080, start watchify to automatically compile JavaScript changes, and open your browser window to the [test page](http://localhost:8080/test.html).  The test page should always have functioning share counts, share buttons, and working integrations.

2. `npm run build`: Run this command after you've made your changes and checked them out on the [test page](http://localhost:8080/test.html).  If everything seems to be working well then feel free to submit a pull request!

### creating pull request

1. [Fork](http://help.github.com/fork-a-repo/) the project, clone your fork,
   and configure the remotes:

   ```bash
   # Clone your fork of the repo into the current directory
   git clone https://github.com/<your-username>/<repo-name>
   # Navigate to the newly cloned directory
   cd <repo-name>
   # Assign the original repo to a remote called "upstream"
   git remote add upstream https://github.com/OpenShare/openshare
   ```

2. If you cloned a while ago, get the latest changes from upstream:

   ```bash
   git checkout master
   git pull upstream master
   ```

3. Create a new topic branch (off the main project development branch) to
   contain your feature, change, or fix:

   ```bash
   git checkout -b <topic-branch-name>
   ```

7. Locally merge (or rebase) the upstream development branch into your topic branch:

   ```bash
   git pull [--rebase] upstream master
   ```

8. Push your topic branch up to your fork:

   ```bash
   git push origin <topic-branch-name>
   ```

9. [Open a Pull Request](https://help.github.com/articles/using-pull-requests/)
    with a clear title and description.
