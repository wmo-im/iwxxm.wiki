For contributing to IWXXM the following practices should be used.

## Git configuration
### Configure your name and GitHub email address

`git config --global user.name "Mona Lisa"`

`git config --global user.email "monalisa@example.com"`

### Configure cross-platform line endings
The value “input” essentially tells git to respect whatever line ending form is present in the git repository:

`git config --global core.autocrlf input`

Additionally, on Windows machines, prevent commits that may potentially modify file line endings:

`git config --global core.safecrlf true`