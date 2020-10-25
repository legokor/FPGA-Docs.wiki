# Installation

### Windows

Download it from [here](https://git-scm.com/downloads). It includes Git BASH, Git Gui, and gitk.

### Linux

I guess you know what to do. 

If not:
```
sudo apt install git gitk git-cola
```
Or use your favorite package manager instead of `apt`. `gitk` is a simple git tree viewer. I also like to use `git-cola` to stage things. It's very similar to Git Gui on Windows.

### Configuration
Start Git BASH in Windows or open a terminal in Linux. Set your username and email address with these two commands:
```
git config --global user.name "myusername"
git config --global user.email "myemail@gmail.com"
```
These will be visible in your commits. It doesn't have to be the same one that you use on GitHub, but it's better to do that, because your commits will be linked to your user profile. 



# Usage examples

Let's imagine that you are working on a module that has a GitHub repository already set up. The first step is to make a local copy of the repo. This is called _cloning_.

When you click on the `Code` button on a repo page, you can choose between using HTTPS, SSH and GitHub CLI. We will not discuss the latter this time. 

<p align="center">
  <img src="images/gitclone.png">
</p>

When using HTTPS you will have to enter your username and password every time you _push_ (upload) changes to GitHub. If that's annoying, you can generate and add an SSH key to your user profile as described [here](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh). I couldn't relly get HTTPS working on Ubuntu, but IIRC it works fine on Windows.






