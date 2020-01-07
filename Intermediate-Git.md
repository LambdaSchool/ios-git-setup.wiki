When working with others, it's important to be mindful how one uses git in order for conflicts to not arise between team members. As stated in the [Git Best Practices](Git-Best-Practices), using git does not absolve you from communicating with your colleagues, but there are certain workflows you can abide to to keep friction at a minimum.

Using git at an intermediate level will ensure that you know how to use most of it's features. Repeated practice will make sure you know which of these tools are right for the job at hand, ensuring fluency in the moment that they are required. This assumes you will doing the following:
* Working with others in a collaborative setting, where many branches are active at once,
* Regularly context switching between fixing bugs and implementing features,
* Implementing fixes on more than one branch.

**Note:** Be sure to familiarize yourself with the [Git for Beginners](Git-for-Beginners) guide, which introduces terminology for most of the topics covered in this guide.


## Table of Contents

* [Making Backups](#making-backups)
* [Working Collaboratively](#working-collaboratively)
* [Context Switching](#context-switching)
* [Moving Commits](#moving-commits)


## Making Backups

Many of the processes here may be destructive if they aren't followed carefully. When in doubt, however, you can always duplicate or create an archive of your repository to snapshot the state that it was in before trying out a new command. Doing so will enable you to go back to a backup if things don't go the way you plan. Make sure you perform these operations on the *entire* repository, so your git history and branches will be backed up as well.

To duplicate a repository, hold down the **control** key while clicking it in the Finder, and choose **Duplicate** from the contextual menu. To create an archive, hold down the **control** key while clicking it in the Finder, and choose **Compress** from the contextual menu.

Duplicating will create an identical repository you can experiment in first, while archiving will create a compressed zip file that saves everything as is in a single file. In either case, I recommend appending `Backup 2020-01-14`, or something similar, so they are easy to clean up after the fact.


## Working Collaboratively

Working collaboratively can happen in one of two contexts — you either have direct access to write to a remote repository, or you only have read access to it. Being unable to write to a remote repository will only add a few extra steps, but the overall process you should follow will be largely the same.

As an overview, you will typically:
1. Clone a repository locally.
2. Create a new branch for the changes you plan on working on.
3. Commit as usual.
4. Periodically ensure the `master` branch is up to date.
5. Rebase your branch off of `master` to incorporate any new changes others have made.
6. Push to the remote repository and create a PR for review.


If you **don't** have write access to a remote repository, you will typically create a fork first:
1. **[New]** Fork the repository to your account first.
2. *Clone a repository locally.*
3. **[New]** Create an `upstream` remote to the original remote repository.
4. *Create a new branch for the changes you plan on working on.*
5. *Commit as usual.*
6. **[New]** Periodically ensure the `master` branch is up to date with `upstream`.
7. *Rebase your branch off of `master` to incorporate any new changes others have made.*
8. **[New]** Push to **your** remote repository and create a PR for review.


## Context Switching



## Moving Commits


