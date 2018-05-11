When contributing to BISE - or any related project - the way to go is by using git. Git provides the structure for projects and  allows us to track changes. This means that, you are encourage to contribute!


## Step 1: Setting up Git
For this tutorial, it is assumed that you already [created a GitHub account](https://github.com/join?source=header-home). If not, do it now! It's free!

## Step 2: Setting up a working copy in your computer

Each repository is basically a folder containing all files of a certain project. You need to copy the source to your account. This is called `fork` and you just need to click on it!

1. On GitHub, navigate to the [Bise repository](https://github.com/NeuBIAS/bise/).
2. Click on `Fork`
[[/images/to_fork.png]]
3. After this, you should have a copy on your Github account!

[[/images/forked.png]]

4. Now you can copy it to your machine. On your **Terminal**:

```sh
$ git clone https://github.com/USER-NAME/bise.git
```

Make sure to replace `USER-NAME` with your actual Github username.


5. You can now navigate to the folder

```sh
$ cd bise
```

    You now have your own copy of the Bise repository in your account. Everything you modify will not change the Bise repository. So, feel free to explore and test!


## Step 3:  Stay up-to-date!

Projects on Github, like Bise, change fast! In this section you will learn how to make sure your own copy is always up-to-date!

1. You need to point your copy to the original source. On your **Terminal**:

```sh
$ git remote add upstream git@github.com:neubias/bise.git
```

You now have two remotes for this project on disk:

1a. `origin` which points to your GitHub fork of the project. You can read and write to this remote.
1b. `upstream` which points to the Neubias/Bise project's GitHub repository. You can only read from this remote.

To fetch all the last updates, simply type:
```sh
$ git pull
```

## Step 3:  Do some work!

If you are starting, we recommend you to fix simple bugs. Check the [list of open issues](https://github.com/NeuBIAS/bise/issues). Also,
feel free to add issues to that list!

The main rule for collaborative projects is: **EACH PIECE OF WORK ON ITS OWN BRANCH**.

	The general rule is that if you are bug fixing, then branch from master and if you are adding a new feature then branch from develop. 


For example, let's assume you are going to fix a bug in Bise, so, we branch from `master`:

1. Go to the branch:
```sh
$ git checkout master
```	

2. 
```sh
$ git pull upstream master && git push origin master
```
This commands make sure you get all the updates from the bise repository and updade your own copy. You never now when changes will happen, so, do it frequently!

3. Create a branch to organize your work

```sh
git checkout -b readme-update
```

We don't have yet a naming convetion. Be concise and clear. 

To read more about how to propper write commits, [check this page](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)

Now you are ready to modify.

** DO NOT FIX MORE THAN YOU PLAN TO ** 
If you keep the fixes concise, chances are that all the proccess goes smooth. If you start modifying to many things in different places, it's likelly that your contribution will face problems to merge.


## Step 4: Did my work, and now?

After finishing the corrections you plan, now it's time to submit a `pull request`

1. Add your modifications 
```sh
$ git add . && git commit -m "MY MESSAGE"
```

2. Push the modifications to your own repository:
```sh
$ git push -u origin readme-update
```

3. On your browser, navigate to the repository and you should see something similar:

[[/images/pull-request-1.png]]


Go, click on the Green Button, and let us know about your contribution!











