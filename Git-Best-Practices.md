In order to work efficiently, it is important to follow the best practices of the tools you are using. Below are a collection of tips and tricks to ensure that git remains a tool that helps you rather than something that gets in your way.

## Communication is Key

Just because you are using git, does not mean that you don't need to communicate with your team. If anything, it is more important than ever to communicate your intentions, so that no one end up with a surprise of a merge conflict when they were least expecting it! Meet and communicate often to decide not only which features you'll be working on, but also how you'll be implementing them.

If you are using Xcode and Storyboards, always confirm before starting work when you want to add new files, remove files, rename files or move files around. Each one of these will modify the Xcode Project file, which may not be obvious to fix if a merge conflict occurs within it. The best strategy here is to let your team know before you want to manipulate files in your project, make sure no one is working on those files, make commits per-change (don't just commit 10 file changes all at once), and create a pull request as soon as possible so everyone can get the same changes.

The same goes with Storyboards, but to a lesser extent. Let your team members know before you start editing it so they don't make any edits to the file at the same time. Let them know when the pull request is ready, and get it merged in before passing the baton to someone else to make additional changes.

## One Developer Per Branch

If there could be a #1 rule in git, it would be that no two people should work on the same branch. Unfortunately, git makes this all to easy of an offense to commit, and it usually ends in disappointment. The obvious exception to this is the `master` branch, since everyone's work eventually ends up there. However, the `master` branch can easily be protected on GitHub to prevent anyone from committing to it directly, forcing everyone to create pull requests as a safe alternative.

Another occasion for two people to develop on the same branch may occur if the responsibility for that feature passess from person A to person B. In that scenario, although rare, person B would take full responsibility for the branch, and person A would make no further changes. It would however be preferred for person B to create their own branch based off of the progress person A has already made.

If two people absolutely need to work on a shared feature that might not be ready for prime time, then they should create a shared feature branch, and they should each create their own branches off of it, and submit pull requests regularly to it. One member will periodically need to re-base the feature branch off of the latest commit from master, but they should get everyone's approval before doing so, since it would likely mess everyone's local branches up if they weren't finished with their work (remember, **Communication is Key!**)

To drive this in as much as possible, I recommend that each branch be named with the developer's initials or name, followed by the feature that it aims to work towards, all lowercase, and separated by dashes: `db-bug-fixes`, or `dimitri-new-detail-vc` (Note that there are plenty of other good conventions for branch naming, as long as you are consistent).

## No Branch Re-Use

Once a branch has been submitted as a pull request, it should never be re-used. Specifically, after a PR has been merged, a branch should be deleted both on GitHub, and on anyone's local machines, and a new branch from `master` should be made.

Although the *branch name* can be reused **if** you are careful to delete it from everywhere before reusing it, it is not recommended.

## Great Commit Messages

In order to use git to it's full capacity, it is important to write informative commit messages. The general rules I suggest are the following:

1. Be concise
  * Don't write a paragraph describing what you changed as the title for your commit message.
2. Be specific
  * Don't commit many different changes all at once.
3. Be consistent
  * Either always use punctuation, or never use it.
  * Always stick to one commit message style, preferably the one your team already uses.
4. The first line/sentence is typically a *title*
  * Describe what it is that you aimed to change rather than describing the code itself (code comments are better for this).
5. A *description* can be added by inserting two new lines after the title, and typing a description
  * The description can be as long as you want.
  * GitHub will show these slightly differently in their own user interface.

for iOS development, prefer the past tense, and describe the "Feature" that is being added, not what the code does. If you restrict yourself to the following verbs, your commit messages will also make fairly good release notes: `Added …`, `Fixed …`, `Changed …`, `Removed …`, `Updated …`:
> Added a button to access your profile to the About screen

> Fixed an issue where the app would not be responsive when checking the status of an order

> Changed the color of the icon to reflect the holidays

> Removed the option to use emoji since the iOS keyboard did a better job at it

> Updated the descriptions on the settings screen to better explain why the options aren't always available

The following verbs could be used for code related features that don't have any user-facing changes: `Refactored …`, `Renamed …`, `Created …`:
> Refactored the detail view controller into separate view controllers

> Renamed DetailViewController.swift to PersonDetailViewController.swift

> Created Xcode project configuration

You can also use commits as markers in your code for big changes. For instance, imagine you just shipped your Version 1.0, are are ready to work on Version 1.0.1 with some minor bug fixes. Go ahead and create a commit (one that changes the version string and nothing else) **before** you start working on those fixes, and all the progress you make will implicitly be part of that new version. A good commit for these markers looks like this:
> Version 1.0.1 (14)

… where `1.0.1` is your short version string, and `14` is your build number. Using this strategy makes it easy to tell which version a set of commits belong to (the previous commit that starts with `Version`), and being consistent with this makes it exceptionally easy to submit new builds to TestFlight, for instance (updating only the build number for every submission) and keeping track of what changed since the last version.

You should also tag the last commit before a new version with the last version number, so it can be easily found:
* `Initial Commit`
* _Change A_
* _Change B_ (sent to TestFlight, and tagged `1.0-1`)
* `Version 1.0 (2)`
* _Change C_
* _Change D_
* _Change E_ (sent to TestFlight, and tagged `1.0-2`)
* `Version 1.0 (3)`
* _Change F_
* _Change G_ (sent to App Store, and tagged `1.0-3`)
* `Version 1.0.1 (4)`

## Git is Not Compatible with iCloud

Git repositories will generally not be compatible with sync services like iCloud or Dropbox, and it is highly discouraged to save your projects in folders controlled by these sync services, such as your Desktop or your Documents folder. To work around this, you can create a special Development folder by following the instructions in the [Git for Beginners](Git-for-Beginners#project-location) guide.

