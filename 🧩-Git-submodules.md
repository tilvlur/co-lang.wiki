This section describes how to add `co-lang` library to the main project as a `git submodule`.

### ➕ Add submodule to the main project
This command adds the `co-lang` library as a submodule to the folder where you are located:
```
git submodule add https://gitlab.com/venuitisolutions/co-lang
```
You can change the submodule directory by specifying the path to it at the end of the command (ex.: `git submodule add <MODULE_REPO> src/some-directory`).  
`.gitmodules` - this is a configuration file that stores the correspondence between the URL of the project and the local subdirectory to which you downloaded it.

### 💾 Clone a project containing submodules
When you clone a project containing submodules, by default you will get directories containing submodules, but these directories will be empty. In order to solve this problem, you need to run two commands:
* `git submodule init` — to initialize a local configuration file;
* `git submodule update` — to get all the data of this project and extract the corresponding commit specified in the main project.

An easier option is to do the same:
```
git clone --recurse-submodules <MODULE_REPO>
```
If you have already cloned the project, but forgot to specify `--recurse-submodules`, you can combine the `git submodule init` and `git submodule update` steps by running:
```
git submodule update --init
```
You can also use a secure command to initialize, retrieve, and extract all existing nested submodules:
```
git submodule update --init --recursive
```

### 🧲 Getting submodule changes from a remote repository
The simplest way to use submodules in a project is that you just get a subproject and want to receive updates periodically, while you do not change anything in your copy of the project. In this case, in order to update the subproject, you need to:
* go to the submodule directory;
* `git fetch`;
* `git merge` - to update the local version of the monitored branch.

An easier way - `git submodule update --remote` - Git will go to all submodules, get the changes and update them. By default, this command assumes that you want to update the local copy to the state of the master branch from the submodule repository.

### 🔄 Getting changes to the main project from a remote repository
Now let's put ourselves in the place of our colleague who has his own copy of the MainProject repository. Simply running the `git pull` command to get the latest changes is no longer enough.
By default, the git pull command recursively receives changes for submodules, but does not update submodules. To complete the update, run the command:
```
git submodule update --init --recursive
```
To automate this process, you can run:
```
git pull --recurse-submodules
```
In order for Git to always add the `--recurse-submodules` parameter to the `git pull` command, you can set the `submodule.recurse` configuration parameter to `true`. If this configuration parameter is set, Git will always add `--recurse-submodules` to all commands that support it (except `clone`).

### 🛠️ Changing the submodule code while working on the main project
When executing the git submodule update command to extract changes from the submodule repository, Git will receive the changes and update the files in the subdirectory, but the nested repository will be in a state called "detached HEAD". This means that there is no local working branch (such as master) that tracks changes. The absence of a tracking branch means that even if you commit changes to a submodule, those changes will most likely be lost the next time you run git submodule update. In order for the changes in the submodule to be tracked, you need to do 2 things:
1) Go to each submodule and extract the branch in which we will work:
    ```
    git checkout master
    ```
2) Then you need to tell Git what to do if you have made your changes, and then get new changes from the remote repository with the `git submodule update --remote` command. There are two possible options — you can `merge` them into your local version or try to `rebase` your local developments on top of the new changes.
   ```
    git submodule update --remote --merge
   ```
   or
   ```
    git submodule update --remote --rebase
   ```
If you forget to specify the `--rebase` or `--merge parameters`, then Git will simply update the submodule to the repository state on the server and set it to the disconnected HEAD state.
If this happens, don't worry, you can always go to the submodule directory, switch to your branch (which will still contain your developments) and manually `merge` the origin/master branch or `rebase` your changes relative to it (or any other remote branch).

### 📢 Publishing submodule changes
If we create a commit in the main project and send it to the server without sending the changes to the submodule, then other people who try to use our changes will face a problem, since they will not be able to get the required changes to the submodule. These changes will only be present in our local copy.
To guarantee to avoid such a problem, you can ask Git to check whether the changes of all submodules have been sent before sending the changes of the main repository to the server. The `git push` command accepts the `--recurse-submodules` argument, which can take either `check` or `on-demand` values. Using the `check` value will cause the push to simply fail if one of the submodules has not been sent to the server.
```
git push --recurse-submodules=check
```
If you want to use the `check` behavior every time `git push` is executed, then you can set it to the default behavior by running the `git config push.recurseSubmodules check` command.
Другой вариант — это использовать значение «on-demand», тогда Git попытается сделать всё вышеописанное за вас.

Another option is to use the `on—demand` value, then Git will try to do all of the above for you.
```
git push --recurse-submodules=on-demand
```
You can set this default behavior using the `git config push.recurseSubmodules on-demand` command.

### 🏷️ Useful aliases
You might want to set up aliases for some of these commands, as they can be quite long and you can't set default values for most of them.
```
$ git config alias.spush 'push --recurse-submodules=on-demand'
$ git config alias.supdate 'submodule update --remote --merge'
```
Thus, to update submodules, it is enough to execute the `git supdate` command, and to send all changes taking into account submodules, the `git spush` command.

## 🔗 Useful links
* [Git Tools - Submodules](https://git-scm.herokuapp.com/book/en/v2/Git-Tools-Submodules)
* [Working with git submodules](https://medium.com/fiverr-engineering/working-with-git-submodules-ec6210801e07)
