Whether you are starting a new project for yourself, or want to collaborate on a project with others, git provides the tools you'll need to keep track of your changes and ensure that every addition and change is accounted for.

As a beginner, you will be using git in one of three ways:
* To keep track of your progress locally on your computer, and allow you to keep a history of what your code looked like at any moment.
* To access and submit changes on other people's projects.
* To back up your own project on GitHub, allowing you to access and work on it from multiple computers.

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

