### THIS CAN SEEM TRICKY AND STRANGE AT FIRST, BUT WITH PRACTICE, YOU WILL BE SET FOR THE REST OF YOUR DEV DAYS<BR>

# 0. have a Unity project
- it's OK if it's a brand new Unity project
- make sure you know the folder's location on your hard drive

# 1. download and install SourceTree
- go to https://www.sourcetreeapp.com/ and download and install it for free

# 2. create a Git folder ("repository") for your Unity project folder

![](https://i.imgur.com/GeZlsNd.png)
***
![](https://cosmodmusic.com/pub/test%20project%20for%20git.gif)
***
# 3 ADD .GITIGNORE FILE (VERY IMPORTANT)
DOWNLOAD THIS .GITIGNORE FILE AND PUT IT IN THE ROOT OF YOUR PROJECT DIRECTORY.**
**https://cosmodmusic.com/pub/.gitignore**
**- IT WILL TELL SOURCETREE TO IGNORE UNDER-THE-HOOD PARTS OF YOUR UNITY PROJECT THAT DON'T REQUIRE VERSION CONTROL**
***
![](https://i.imgur.com/Oz36Kpx.png)
***
## double-check: if you see over 1000 untracked files then you did not do step 3 correctly
	 
# 4. save a backup / snapshot (a "commit") in Git
Git is only useful if you make **commits** -- a commit is a snapshot / backup of all the files in your folder
- in the 'Message' area of your Commit panel, type a good message to describe your changes
     - good example: "initial commit" or "added new script for level 3, changed rock model to look more orange"
     - bad example: "blah" or "rat salad" or "I hate git"
- to commit a file, you must "stage" it first
     Typically you'll want to `Stage` each file you want to comment(hint: all of them)
- Once you've staged all your files and written a Commit message, click the ``Commit`` button
![](https://cosmodmusic.com/pub/test%20project%20for%20git%202.gif)
***
## double-check: you should now see your new commit in the 'Master' timeline... if you don't, repeat step 3

# 5. create a "remote" repo on GitHub
So far, we have done this only on your own "local" computer. We need to create your repo's twin on GitHub, the "remote" repo
![](https://i.imgur.com/kxVyuWy.png)
- go to GitHub.com, log-in, click the ``+`` button in upper-right corner, and select ``New Repository``
- name your GitHub repository
     - ignore GitHub.com's bad name suggestion
	 - type in a good descriptive name, like "gamedev_midterm", or whatever your game concept is
	 - (optional) type in a description too
- Click the green ``Create repository`` button! **DO NOT CLICK OR EDIT ANYTHING ELSE**
     - DO NOT "INITIALIZE THIS REPOSITORY WITH A README"
	 - DO NOT ADD A GITIGNORE (we already did that in step 2)
	 - DO NOT ADD A LICENSE (you can do that later if you want)
- Now on your empty GitHub repo page, copy the URL underneath "Quick setup"...
     - it should start with "https"
	 - it should end with ".git"


# 6. link your "remote" repo
We need to tell your "local" repo about the "remote" repo on GitHub
***
![](https://i.imgur.com/G8xOTKE.png)
***
![](https://i.imgur.com/fafNCEp.png)
***
![](https://i.imgur.com/phWY1uD.png)
***
![](https://i.imgur.com/idLQQEo.jpg)
**and... CONNECTION!?**

# 7. push your files
To upload your files to GitHub, you need to "push" your commits
- click the ``Push`` button to push all commits to GitHub.  You can do this at any point in your work session.  
- if it asks you to login with your password, then do that
![](https://cosmodmusic.com/pub/test%20project%20for%20git%203.gif)
## double-check: you should now see "origin/master" in the left sidebar
## triple-check: refresh your GitHub repo page... you should now see your files there!

<br />

# NICE... BUT WHAT NOW?
- work on your game as usual
- every now and then, you should **commit** and **push** to **save your progress**
- you already setup everything, so now you just need to repeat step 3 and 6
***
**TYPICAL GIT WORKFLOW**
![](https://cosmodmusic.com/pub/test%20project%20for%20git4%20.gif)
***
# 8. save a backup / snapshot (a "commit") in Git
Git is only useful if you make **commits** -- a commit is a snapshot / backup of all the files in your folder
- in the 'Message' area of your Commit panel, type a good message to describe your changes
     - good example: "initial commit" or "added new script for level 3, changed rock model to look more orange"
     - bad example: "blah" or "rat salad" or "I hate git"
- to commit a file, you must "stage" it first
     Typically you'll want to `Stage` each file you want to comment(hint: all of them)
- Once you've staged all your files and written a Commit message, click the ``Commit`` button
![](https://cosmodmusic.com/pub/test%20project%20for%20git%202.gif)
***
## double-check: you should now see your new commit in the 'Master' timeline... if you don't, repeat step 3

# 9. push your files
To upload your files to GitHub, you need to "push" your commits
- click the ``Push`` button to push all commits to GitHub.  You can do this at any point in your work session.  
- if it asks you to login with your password, then do that
![](https://cosmodmusic.com/pub/test%20project%20for%20git%203.gif)
## double-check: you should now see "origin/master" in the left sidebar
## triple-check: refresh your GitHub repo page... you should now see your files there!
