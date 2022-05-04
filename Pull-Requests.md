Making Pull requests is a crucial step in contributing to a project. So let's say you have been working on a feature for some while and are ready to implement it into the main project. As you might have heard, we can't simply merge our branch into the main branch. We need to make a pull request.

## How can I make a pull request? 

Thankfully making pull requests is super easy! 

There's three main ways we can make them. They can be done using our terminal, the Github website or Github Desktop. In this document we are going to learn how to make a pull request in all this platforms, but we encourage you to learn how to make a pull request using the terminal.

A pre-requisite for making a pull request regardless of the platform you do it in is having your project locally set up. For this you can follow the [Setting up guide](Setting-Up) 

## Terminal

### Pre-requisites

- Open a terminal instance and locate yourself in the directory the project is located in.
- Make sure you are located in your feature branch.
- Make sure you have pushed your changes into your remote feature branch.
- Have the [Github CLI](https://cli.github.com/) installed in your machine.

### Configuring Github CLI

Once you have install all the pre-requisites, we need to configure the Github CLI. We can do this executing one simple command and following some instructions. 

- ``` gh auth login ```

After this command your terminal should look like this:

```
? What account do you want to log into?  [Use arrows to move, type to filter]
> GitHub.com
  GitHub Enterprise Server
```

Using your arrow keys select **Github.com** and press Enter. Then your screen should look something like this:

```
? What is your preferred protocol for Git operations?  [Use arrows to move, type to filter]
> HTTPS
  SSH
```
Choose your preferred protocol (for me it's HTTPS), and press enter. Then your it should ask you if you want to authenticate git with your github credentials, type "Y" or press enter.

```
? Authenticate Git with your GitHub credentials? (Y/n)
```

At last, it will ask you to choose how to authenticate Github CLI. 

```
? How would you like to authenticate GitHub CLI?  [Use arrows to move, type to filter]
> Login with a web browser
  Paste an authentication token
```

Choose the **Login with a web browser** option and login to your github account using your browser.

Perfect! You have successfully installed Github CLI! 😁

### Creating a pull request

Now that we have installed and configured Github CLI we are all set to create a pull request!

So imagine I've been working on new design for our app in the branch ***feature/new-design*** and I'm ready to push my changes to the ***main*** branch. 

Firstly I have to make sure my changes are already in the remote repo. I can use ```git push``` to confirm this. If my changes are not yet in the remote repo, this command should push them.

Made sure of this we can create our pull request using this command:

- ```gh pr create -B <base-branch> -H <head-branch>```

Ok..., but what does "base branch" and "head=branch" mean? 🤔 Don't worry!

- "Base branch" is the branch into which you want your code merged. In this case the main branch.
- "Head branch" is the branch that contains commits for your pull request. In this case the branch that has all the new design. (If you are located in the branch you want to merge into main, you can skip declaring this argument)

Perfect! So knowing this, my command looks something like this:

- ```gh pr create -B main -H feature/design```

Or if I'm already located in the feature/design branch, I can just run ```gh pr create -B main``` and it will have the same effect.

Excellent! Now our terminal will ask us to specify a title and a body for our pull request. Don't forget to give a descriptive title and a small description of the changes you are pushing. In my case it looks something like this:
 
```
? Title Design Changes
```

```
? Body [(e) to launch notepad, enter to skip]

> notepad
    
   Improved the landing page design to a more modern look! :)

```

After entering the title and the body, this should show up:

```
> Submit
  Continue in browser
  Add metadata
  Cancel
```

Select **Submit** and press enter.


Excellent! Our pull request is now ready review! 🥳
 

## Github Website

### Pre-requisites 

- Have a github a account.
- Be a project collaborator. (Most of you are already collaborators, so don't worry about this)

### Creating a pull request

Just as creating a pull request in the terminal, imagine I've been working on new design for our app in the branch ***feature/new-design*** and I'm ready to push my changes to the ***main*** branch. 

Firstly I have to make sure my changes are already in the remote repo. I can go into my branch and check that the last commit matches the last commit made in my local machine.

I can check the last commit in the remote repo here:
 
![image](https://user-images.githubusercontent.com/61241231/166822167-5b0051ee-dd60-4584-a202-8bbac8376702.png)

As you can see, my last commit is named "Design Changes", so now I can go into my terminal and check the last commit I made. I can check this by running this command:

- ``` git show -q ```

After, your terminal should look a little bit like this:

![image](https://user-images.githubusercontent.com/61241231/166822932-f08e85b2-9d53-4e73-8619-af0ef14ba2a0.png)

Perfect! My last local commit matches the commit that is in the local repo! Now I'm ready to make the pull request! 

Thankfully! Creating a pull request in the github website is super easy!

Firstly we go into the pull request tab. You can find it in this nav bar:

![image](https://user-images.githubusercontent.com/61241231/166827872-c4290a34-b6c2-47f8-8450-1afed350a357.png)

Now that we are in this page, we can click the "New pull request" button. A bar similar to this one will appear.

![image](https://user-images.githubusercontent.com/61241231/166828601-18f754e0-8384-402b-8b58-fe919e9317b7.png)

Here we can change what branch we want to merge into another branch. In this case I want to merge the **feature/new-desing** branch into the **main** branch. Changing this values our page should look like this:

![image](https://user-images.githubusercontent.com/61241231/166828907-41f6a84f-8d20-44e3-a723-5f1f8b36a3f4.png)

We can click the "Create pull request" button and a page to add the title and the body of our pull request should appear. Don't forget to give a descriptive title and a small description of the changes you are pushing. 

![image](https://user-images.githubusercontent.com/61241231/166829774-8433a8ad-4f7d-4178-b131-3bd7106d63a5.png)


Once completed we can click the "Create pull request".

Perfect! We have now created a pull request and our changes are ready to be reviewed! 🥳

Any questions, suggestions or feedback feel free to contact [me](https://github.com/mateoglzc).

