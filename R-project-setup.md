## Prerequisites

1. [Computer set up](OS-setup) with working python and R installations.
2. GitHub set up (ideally with [SSH](OS-setup#ssh-setup)).

## Starting a project from a template

1. Create a new environment with `mamba create --name cookiecutter-env cookiecutter pre-commit`. Activate this environment with `mamba activate cookiecutter-env`.
2. In the folder you want the project, run `cookiecutter gh:sparklabnyc/cookiecutter-r-project`. You will be prompted to answer a series of questions about your project, which will help fill out the template.
3. `cd` into the project and run `git init` for version control.
4. Run `pre-commit install` to set up the hooks. This has helpful controls to help you format R files, remove excess whitespace and prevents you tracking very large files which bloat git folders.

### Setting up GitHub as a remote

Instructions taken from [GitHub docs](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github#adding-a-local-repository-to-github-using-git).

5. Create a new repository on GitHub (probably through `sparklabnyc`, but from your personal account if needed). Try and use the same name as the local project folder name for simplicity (although not strictly necessary). __Do not__ initialise the new repository with README, license, or gitignore files because these will clash with the template.
6. From the project folder, run `git remote add origin REMOTE-URL` where `REMOTE-URL` matches the GitHub project, something like `git@github.com/sparklabnyc/projectname.git`. Verify the remote is set up correctly `git remote -v`.
7. Push local changes to the GitHub remote with `git push -u origin main`.

