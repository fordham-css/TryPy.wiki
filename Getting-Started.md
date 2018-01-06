This tutorial will cover getting the code from our TryPy repository onto your computer. There's a simple way to download a zip archive of the files in the repository, like a snapshot of the current state of the repo. This is suitable for people who are just starting out, as it's the easiest way to download our code. You can fork the repository and clone that snapshot onto your machine, which would track the state of the repo and allow you to easily stay up-to-date with the timeline of the project. This is suitable for developers who would like to contribute to our project as well as users who would like to stay current with the various tutorials we will offer.

# 1. Downloading the zip archive

### Step One
Navigate to the repository on [Github](https://github.com/fordham-css/TryPy)

### Step Two
Make sure you're on the master branch. You can click the button on the left-hand side to see what branch you are currently on. The `master` branch should have a checkmark next to it.

[[https://github.com/fordham-css/TryPy/blob/master/images/branch.png]]

### Step Three
Click the clone or download button to bring up the widget to download a zip archive of the repository. Click the Download Zip button and specify a directory to save the archive file to.

[[https://github.com/fordham-css/TryPy/blob/master/images/download.png]]

### Step Four
Extract the zip archive to your computer. [Windows users](https://support.microsoft.com/en-us/help/14200/windows-compress-uncompress-zip-files) and [Mac users](http://smallbusiness.chron.com/open-zip-files-mac-53966.html) can follow their guides, while Linux users should have a sense of that already ;)

### Step Five
Navigate to wherever you extracted the files and get cracking! The README offers a guide for how to run the various programs in the repo and how to install the proper dependencies.

# 2. Forking & Cloning the repo

### Step One
You'll start by "forking" the repo, which will basically create a copy of this repository in your Github account. Click the fork button in the top right corner of the repository to begin the fork.
[[https://github.com/fordham-css/TryPy/blob/master/images/fork.png]]

Once you've forked the repo, you'll then clone the forked repo onto your machine through Git.
[[https://github.com/fordham-css/TryPy/blob/master/images/clone1.png]]

[[https://github.com/fordham-css/TryPy/blob/master/images/clone2.png]]

### Step Two
Right now your .git file points to only your snapped repository on Github. If you'd like to continue to receive updates when new tutorials are added, you'll need to add an `upstream` ref to the TryPy repo. To do so, enter the following git command.

[[https://github.com/fordham-css/TryPy/blob/master/images/upstream2.png]]

Then if you want to update your fork with any changes made to the main TryPy repo you can enter the git command.

[[https://github.com/fordham-css/TryPy/blob/master/images/upstream1.png]]