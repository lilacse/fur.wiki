`fur` is consisted of pure shell scripts, so there isn't a lot to do to start using it. 

### Dependencies

`fur` requires a POSIX-compatible shell and GNU versions of some extremely common command line tools such as `getopt`, `sed`, `grep`, `realpath`, `cut`, and some others. Functionality is mostly checked on Bash on Fedora and Git Bash on Windows, but other shells and environments should also work as long as the dependencies are fulfilled. You might be able to use `fur` without GNU versions of those command line tools, but some functions might not work as expected (mainly a problem with `getopt`). Currently there are no plans to break free from this dependency, because... well, it's pain. 

On Linux, you also need `xdg-open`. `fur` likely doesn't work on WSL because of this, but if you can workaround it and make `xdg-open` a thing on your setup, then it should be fine. This dependency might be dropped in the future when `fur` becomes configurable and you can set a default browser to be used with `fur` manually, but for now, you need it. 

### Setup

1. Clone the repository. You can also download a zip and extract it to a location you prefer, but cloning will allow easy updating via `git pull` after the initial setup. 

After that, 

#### On Windows

You should be able to directly call `fur.sh` in Git Bash or other shells after adding the repository's folder into PATH. That is basically it - the only optional step after this is to [add an alias to it](https://stackoverflow.com/a/37104593) so you can type `fur open-remote` instead of `fur.sh open-remote`. 

#### On Linux

You can do it similarly as the instructions for Windows. Alternatively (and preferably), you can create a soft symlink of `fur.sh` to a folder that is already in PATH, such as `~/.local/bin`. You can directly name the symlink file as `fur` to skip creating an alias for it. 

You might need to `chmod +x` the main `fur.sh` file in the repository's folder and the symlink file for it to executable. 

I would imagine that the steps for macOS are similar to the ones for Linux, but I don't have a Mac myself to try around. If you can contribute to this section, [create an issue](https://github.com/lilacse/fur/issues).