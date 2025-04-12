Having issues? Don't worry, it happens! Here are some common troubleshooting steps:

## "Command not found"

This usually means you're not using the development shell.
This shell provides you access to necessary commands and packages for the project.

How-to: [Starting the Development Environment](https://github.com/openstreetmap-ng/openstreetmap-ng/wiki/Contributing:-Getting-Started#2-starting-the-development-environment)

## "No such file or directory" + uvloop, during application startup

If you see this error when starting the application and you're in the main folder, it might mean some helper services aren't running yet.

The application talks to a database through a special unix socket in the `data/postgres_unix` folder. If the database isn't running, this socket won't be there, resulting in the FileNotFoundError.

How-to: [Starting the Services](https://github.com/openstreetmap-ng/openstreetmap-ng/wiki/Contributing:-Getting-Started#3-starting-the-services)

## JavaScript files don't refresh in the browser

There might be a compilation error in the JavaScript code.
Check the `data/supervisor/watch-js.log` file or run the `dev-logs-watch-js` command for details.

## Can't commit changes

We use [pre-commit](https://pre-commit.com/) to ensure proper formatting of code whenever committing a change. Pre-commit only considers files that have been staged. Whenever an automatic code fix is applied, it will be stored in unstaged changes, meaning that it won't be included by default in the commit. You need to stage the fixes so they become a part of the commit.

## VSCode on Windows (WSL): no such file or directory, command not found

This error occurs when VSCode runs in the Windows space instead of the WSL space.

To resolve this issue, you will first need to install the [WSL extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl). Then, reopen the editor using the `code .` command in the WSL terminal. To make commits, you will need to [configure Git](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) and [set up the Git credential helper](https://code.visualstudio.com/docs/remote/troubleshooting#_sharing-git-credentials-between-windows-and-wsl).

```sh
# in Windows:
git config --global credential.helper wincred

# in WSL:
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager-core.exe"
```

## Other problems

If you're still having trouble, check the log files in the `data/supervisor` folder for clues about what might be going wrong.

## Need more help?

Feel free to [ask questions](https://github.com/openstreetmap-ng/openstreetmap-ng/issues)! We're a friendly community and happy to help you get started 😊.
