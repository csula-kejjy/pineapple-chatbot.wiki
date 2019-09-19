## Issue #1: 'Unhashable type: list' error and Git

If you are using Git to clone the repository, spaCy run into an issue due to Windows automatically converting Unix-style end-of-line characters to Windows-style ones during file checkout or committing. You can read more [here](https://spacy.io/usage#troubleshooting). 

A fix has been issued however, if you are still encountering this issue do the following:

* Open a Git Bash terminal
* Enter the command: `git config --global core.autocrlf false`
* Delete and Re-clone the repository