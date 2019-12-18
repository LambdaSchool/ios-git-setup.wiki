Whether you are starting a new project for yourself, or want to collaborate on a project with others, git provides the tools you'll need to keep track of your changes and ensure that every addition and change is accounted for.

As a beginner, you will be using git in one of three ways:
* To keep track of your progress locally on your computer, and allow you to keep a history of what your code looked like at any moment.
* To access and submit changes on other people's projects.
* To back up your own project on GitHub, allowing you to access and work on it from multiple computers.

## Table of Contents

* [Getting Started](#getting-started)
  * [Project Location](#project-location)
  * [Terminology](#terminology)
* [Working Locally with Git](#working-locally-with-git)
* [Forking Repositories](#forking-repositories)
* [Working Remotely with Git](#working-remotely-with-git)

## Getting Started

Before getting starting, it's recommended that you follow the steps in [this repository](https://github.com/LambdaSchool/ios-git-setup#installation-instructions) to ensure that your computer is prepared to use git effectively. You'll have access to two new tools in the process, TextMate and GitHub Desktop, which will allow you to learn and get comfortable with git in a visual way before diving into how the command line works.

**Note:** If you have multiple computers, or are setting up a new user on another computer, you should follow the same steps before working on any project.

### Project Location

I highly suggest that before you start using git, you should set up a `Development` folder in your home directory, and save all your projects there. This will ensure that your projects aren't synced with iCloud, which is incompatible with git.

To do this, follow the steps below:
1. Navigate to the **Finder** by clicking the icon below in the Dock:

[[/images/Git-for-Beginners/project-location-finder-icon.png|Finder Icon in the Dock]]

2. From the **Go** menu, choose **Home**:

[[/images/Git-for-Beginners/go-home-menu.png|Go ➙ Home]]

3. Create a new folder in the window that opens by going to the **File** menu, and choosing **New Folder**:

[[/images/Git-for-Beginners/file-new-folder-menu.png|File ➙ New Folder]]

4. Name the folder `Development`, and press the return key to confirm your choice:

[[/images/Git-for-Beginners/rename-folder.png|Rename the new Folder to "Development"]]

5. To make it easy to access your new Development folder, drag it to the sidebar:

[[/images/Git-for-Beginners/drag-to-sidebar.png|Drag the Development folder to your Sidebar]]

From this point forward, you are free to organize your projects however you like! As a bonus, from the command line, this folder can easily be accessed from anywhere by typing:

```
$ cd ~/Development
```

### Terminology

Below are some terms that you will run into quite often when developing with git.

#### Repo

Short for repository, this refers to the folder that is managed by git. Your *local repo* can be linked to a *repo* online for backups and collaboration, and can contain your Xcode project, a readme, your design files, and many other things.

#### Maintainers

The developers that are in charge of a project and its repository.

#### Contributors

The developers that have added and made changes to the code of a repository, even if they don't generally have access to that repository.

#### Commit

A set of changes, which can include new, renamed, or removed files, or specific lines of code, that all work together to represent a concrete change that you made within your project. *Commits* are saved in the order that they are made, and have a special identifier that they can be referred by, along with a commit message that describes that the commit aims to fix.

#### History

Also referred to as the *log*; the series of commits that have been made up until now, along with their commit messages or summaries.

#### Branch

A specific set of commits that typically represent a complete feature, or the work in progress fot one. A *branch* will typically diverge and branch out from (or be based on) another base *branch*, and then be merged or re-based when the feature it represents is complete.

The verb *to branch* refers to the action of creating a new branch based off of the current one.

#### Master

`master` is the name given to the main branch that all other branches are based off of.

#### Merge

The action of bringing the changes from one branch into another, and resolving any inconsistencies in a single commit. Branches are typically merged into the master branch.

#### Clone

The action of making a local copy of an online repo.

#### Remote

The repository that is located on a server such as GitHub that tracks progress from multiple local repos. You can add multiple *remotes* to represent multiple servers or online repositories that you wish to sync with. The default remote for the online repo that the local repo was cloned from is called `origin`.

#### Fork

The action of copying an online repo that you don't control into your account, so you can make changes without impacting the progress of the main developers working on the original repository. When cloned locally, a forked repo might refer to the original repository with a remote called `upstream`.

#### Checkout

The action of switching between branches.

#### Pull

The action of bringing other code into your repo. This can refer to when you pull code from a remote repo to your local repo, or when someone requests that you pull code from their fork to the online repo that you control.

#### Push

The action of sending your changes from your local repo up to a remote that you control.

#### Pull Request

A branch, along with a description and subsequent discussion, that is submitted to be reviewed and merged by the maintainers of the project.

#### Stash

The action of setting asside a set of changes that are being worked on, usually so you can perform another action in git, without committing them.

#### Rebase

The action of taking the base of a set of commits (usually all contained within a single branch), and moving them all to a new base, usually to incorporate changes that others have made into your work-in-progress branch.

A rebase can also refer to a set of actions a developer can take to rename commits, delete and squash multiple commits into a single commit, or otherwise edit the contents of a commit that was already made.

#### Cherry Pick

The action of selecting specific commits, and re-committing them to a different branch that might have a different history or commits.

#### Submodule

Another repository that has been included as a part of a larger one, without duplicating code between the two of them.


## Working Locally with Git

When you are creating a quick project, and don't necessarily want to upload it to a site like GitHub, but would still like to keep a history of your changes as you work, it can be useful to create a **local git repository**.

The general flow is quite simple:
1. Create a git repo with an existing project folder, or create the at the same time using Xcode.
2. Create a branch for what you plan to work on.
3. Commit your changes as you make them.
4. (Optionally) Create a new branch as you switch to a new topic you are working on.


TODO: Instructions using Xcode, GitHub Desktop, and Terminal for working locally with Git


## Forking Repositories

Typically, when you want to work on a repository that you are not a direct team member of, you will find yourself **forking** the repo, and **submitting a pull request** when you are done.

The general flow is quite simple:
1. Fork a repo you are interested in contributing to on GitHub.
2. Clone your fork locally so you can have a copy of all the code to work with.
3. Create a branch for what you plan to work on.
4. Commit your changes as you make them.
5. Push your changes back up to your fork online.
6. Submit a pull request when you are ready to contribute your changes and have them be reviewed.


TODO: Instructions using Xcode, GitHub Desktop, and Terminal for working with Forks


## Working Remotely with Git

When your project with a local repo grows, and you wish to keep a better backup of it, or wish to work on it from multiple computers, you can **push it to a remote repository** you control.

To get it set up:
1. Create a remote repo.
2. Push your changes back up to your online remote.
3. Clone the repo on your other machines.

Then the general flow will be familiar:
1. Create a branch for what you plan to work on.
2. Commit your changes as you make them.
3. Push your changes back up to your online remote.
4. Pull your changes on your other computer.
5. Continue committing changes.


TODO: Instructions using Xcode, GitHub Desktop, and Terminal for working with your own remotes
