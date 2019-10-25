# Github workflow

Contributed by Victor Caldas



Github provides a great visualization of the workflow of development:

https://guides.github.com/introduction/flow/

Now, we will see the codes and specific comments for our project:

## 1. Create a branch from DEV

Unless you know what you are doing :wink:, you will create a branch from the most updated version of the code, i.e branch `dev`:

```sh 
$ git checkout -b MY-BRANCH-NAME
```

Now you have a copy of the branch `dev` and you can make all the modifications you want!

## 2. Commit the changes

When you finish a modification, you need to tell what you did. Each contribution should be contained. For example:
​    - Add a file that didn't exist before 
​    - update a piece of code in one or several places, but all related to the same function

For this example, you will add your name to the list of contributors.
​    

1. Open the file: contrib.md
2. Add your name following the format in the file
3. Save your modifications by git add and git commit as shown below:

```sh
git add . 
git commit -m "Added info about YOUR NAME"
```

4. Submit your modifications to the server. WAIT! In big projects like this, it's is common that people might have dome some work while you were doing.

**Always check if someone modified something before you push. This avoids several problems.**

```sh
git remote add upstream https://github.com/neubias/bise.git
git pull upstream dev
git push --set-upstream origin YOUR-BRANCH
```

5. Go to the online Github repository and you should see that:

![](images/pull-request-2.PNG)

and if you go to the NEUBIAS/bise, you should see:

![](images/pull-request-3.PNG)

6. Great! Now we know you did something!

7. After the pull-request being accepted, it will be erased from the server. You may delete your local branch now.

```sh
git branch -d YOUR-BRANCH
```
