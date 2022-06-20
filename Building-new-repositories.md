## Purpose

The following list details processes and required files for new repositories, mainly licensing and .gitignore requirements. We pursue this for sane repository building and so that we have a baseline standard to build from with open licensure and permissions at all stages.

## Process

1. All repositories which are _not_ `term-hub` contain the `CC-BY-4.0` license, available [here](https://raw.githubusercontent.com/term-world/world-building/main/LICENSE).

The above license should appear in a file named `LICENSE` (no extension) included in the main directory of the repository. You may either copy and paste the text from the above link or issue a `wget` command for the file in entire:

```bash
wget https://raw.githubusercontent.com/term-world/world-building/main/LICENSE
```

2. Repositories should contain `.gitignore` files appropriate to all languages contained within the repository. Allegheny-specific build includes a couple of extra directories in most of these files to exclude [GatorGrader](https://github.com/GatorEducator/gatorgrade)-related files. Given that `node` and `Python` are our typical languages for this work, the `.gitignore` files are included here.

If a repository contains _both_ languages (or more) integrate all `.gitignore` directives _into a single file_ title `.gitignore`. Templates for our common languages:

* [Node](https://raw.githubusercontent.com/term-world/world-building/main/node.gitignore)
* [Python](https://raw.githubusercontent.com/term-world/world-building/main/python.gitignore)

Retrieve either of the above through a `wget` command and rename the file.

3. Our build processes follow GitHub best practices for branch naming and creation. The process for creating a new repository:

- Begin working locally or on `term-hub` in a container
- When ready to `commit`: navigate to the [term-world](https://github.com/term-world) organization; locate the `New` button
- Name the repository using appropriate naming prefix protocol:
  - Prefix items affecting the entire "world" `world-`
  - Prefix items living _in_ the world `term-`
  - Assignments and other narrative-focused content may be exempt from this rule (e.g. `house` instead of `week-0-configuration`)
- Use the following workflow for linking work completed locally to its corresponding GitHub Repository:
  - In the folder to commit:
    - `git init`
    - `git add -A`
    - `git commit -m "Initial commit"
    - `git branch -M main`
    - `git add remote origin` (paste the `ssh` link generated on the new repository page)
    - `git push origin main`