## Setup

Getting my system setup for work on Windows:

1. Install [Chocolatey](https://chocolatey.org/) (a package manager)
2. Install [Anaconda (Python 3.5)](http://continuum.io/downloads)
3. Install Python packages via `conda` packages (TODO: add these)
4. Install Python packages via `pip` (TODO: add these)
3. Install necessary packages via Chocolatey (run in command prompt with admin privs):

    ```
    choco install googlechrome git jabref miktex texstudio gimp inkscape sumatrapdf virtualbox
    ```

4. Install Insync or Google Drive
5. Install [Atom](https://atom.io)
6. [Setup SSH keys for GitHub](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)
7. Copy Linux Mint virtual machine image and disk over to `~/VirtualBox VMs/` (hopefully won't be necessary once Linux subsystem for Windows is done)
8. [Configure Git](http://swcarpentry.github.io/git-novice/02-setup.html)
9. Install SolidWorks once needed
10. Install MS Office if absolutely necessary (try to use online versions if possible)


## Getting started on a project

1. Open a Git Bash terminal
2. `cd` to the project directory (create it first if necessary)
3. Open Atom there with `atom .`
4. If this is a Python project, open a Jupyter QtConsole instance in a new command prompt with `start jupyter qtconsole`
5. If any Python code will be edited, execute

    ```
    %load_ext autoreload
    %autoreload 2
    ```

6. If any plots will be generated, use `%matplotlib inline`
7. For other tasks, write some scripts and/or a `Makefile` and execute these from the terminal