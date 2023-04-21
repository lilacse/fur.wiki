The list of commands available in `fur`. Commands might have their own dedicated wiki pages to tell more information about them. **Note**: This page is not very quickly updated - always refer to the `help` command in `fur` for the latest list!

<br>

#### **open-remote**

Usage: `fur open-remote [--branch=branch_override]`

Opens the repository's remote URL in the right branch, when applicable. A branch override can be used to open a specific branch instead. 

<br>

#### **recommit**

Usage: `fur recommit [git commit options]`

Soft-resets the last commit and make another commit including the currently staged changes.

<br>

#### **nuke**

Usage: `fur nuke`

Fully return the state of the files in the repo to the last commit.

<br>

#### **create-snapshot**

Usage: `fur create-snapshot`

Creates a branch for the current state of the repo, then soft resets back to the original branch.

<br>

#### **issue**

Usage: `[fur <issues | tasks | bugs | work-items>](usage: fur <issue | task | bug | work-item> <issue_number>)`

Opens the issue page for the given issue number for the repository on the remote's website.

<br>

#### **issues**

Usage: `fur issues`

Opens the issues page for the repository on the remote's website.

<br>

#### **pull-request**

Usage: `fur pull-request | pr> <pull_request_number>`

Opens the pull request page for the given pull request number for the repository on the remote's website.

<br>

#### **pull-requests**

Usage: `fur pull-requests`

Opens the pull requests page for the repository on the remote's website.

<br>

#### **create-pull-request**

Usage: `fur create-pull-request [--from source_repo] [--to target_repo]` 

Opens the create pull request page for the repository on the remote's website.

<br>

#### **commits**

Usage: `fur commits [--branch branch_override]` 

Opens the commits page for the specified branch of the repository on the remote's website.

<br>

#### **help**

Usage: `fur help [command]` 

Lists the available commands, or the command's help entry.

(The contents printed by this command is generally the same as what you can find on this wiki page.)