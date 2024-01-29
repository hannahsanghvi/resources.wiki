## Prerequisites

1. [Computer set up](OS-setup) with working python and R installations.
2. GitHub set up (ideally with [SSH](OS-setup#ssh-setup)).

## Starting a project from a template

We will use the [`sparklabnyc/cookiecutter-r-project`](https://github.com/sparklabnyc/cookiecutter-r-project) template.

1. Create a new environment with `mamba create --name cookiecutter-env cookiecutter pre-commit`. Activate this environment with `mamba activate cookiecutter-env`.
2. In the folder you want the project, run `cookiecutter gh:sparklabnyc/cookiecutter-r-project`. You will be prompted to answer a series of questions about your project, which will help fill out the template.
    - You'll have to fill out the `README.md` yourself. The table of files should be filled out manually. The file tree can be done manually or using [tree](https://formulae.brew.sh/formula/tree) with the command `tree -L 2`.

Note, in the background, `git init` and `pre-commit install` have been called.
This hooks have helpful controls to help you format R files, remove excess whitespace and prevents you tracking very large files which bloat git folders.
You can remove the hooks at any time using `rm -rf .git/hooks`.
The same goes for the GitHub workflow that tests the pre-commit checks `rm -rf .github/workflows`.

3. `cd` into and open up an `R` session (probably through `analysis/analysis.qmd`, but also you can create an `FILE_NAME.R` file in the `R` folder and run from there). [`renv`](https://rstudio.github.io/renv/articles/renv.html) is used for package dependency management and reproducibility. Run `renv::restore()` before running the scripts (you will need to run `install.packages('renv')` in your base `R` distribution). It's also worth running `pre-commit run --all-files` to make sure `pre-commit` is working as expected.

### Setting up GitHub as a remote

Instructions taken from [GitHub docs](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github#adding-a-local-repository-to-github-using-git).

4. Create a new repository on GitHub (probably through `sparklabnyc`, but from your personal account if needed). Try and use the same name as the local project folder name for simplicity (although not strictly necessary). __Do not__ initialise the new repository with README, license, or gitignore files because these will clash with the template.
5. From the project folder, run `git remote add origin REMOTE-URL` where `REMOTE-URL` matches the GitHub project, something like `git@github.com/sparklabnyc/projectname.git`. Verify the remote is set up correctly `git remote -v`.
6. Push local changes to the GitHub remote with `git push -u origin main`.

