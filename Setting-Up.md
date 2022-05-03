Hello! In this section we are going to learn how to download and set up our project in a local machine! 

## Pre-requisites 

- Have [git](https://git-scm.com/) installed in our computer.
- Have [node](https://nodejs.org/en/) installed in our computer.
- Open a terminal instance and locate yourself in the directory you wish the project to be located in.

## Downloading our project

Once you have all our pre-requisites, we can start downloading the project into our local machine. 

- Initialize git
    
    As said in the pre-requisites, locate yourself in the directory you wish your project to be downloaded in and type this command:

    - ``` git init ```

- Connecting to github

    Once git is initialized in our directory, we can connect to our github repo by executing this command:

    - ``` git remote add origin https://github.com/SynCallServices/AmazonSolutionTC3005B ```

- Downloading the project

    Now that we have git initialized and established a connection to our remote repo, we can download the code following by pulling our code from our remote repo.

    - ``` git pull origin main ```

    One tip I can give you for not having to constantly write ``` origin <branch> ``` is setting up our git to track a remote branch. You can do this by executing this command:

    - ``` git branch --set-upstream-to=origin/<remote-branch> <local-branch> ```

    This will tell your git that the current local branch that you are on should track the changes that happen in a certain remote branch. You can achieve the same functionality if you are on a local branch and want to push some code into the remote repo by executing this command:

    - ``` git push -u origin <remote-branch> ``` 

    Note that if the remote branch does not exist it will create it for you.

Perfect! Now you have the project's code install in your machine and can start contributing! 😁

## Downloading project dependencies

Once you have the project in your local machine, we can start downloading the dependencies necessary for the project to run smoothly. 

Thankfully this is super easy and can be done in two simple commands.

- Changing directory

    To start we must place ourselves in the amazon-solution folder.

    - ``` cd amazon-solution ```

- NPM magic

    Being in this directory we can simply tell the Node package manager to install all our projects dependencies.

    - ``` npm install ```

Awesome! After a couple of minutes all our project dependencies are going to be installed! Although all might seem ready to go, we still have one crucial dependency we need to install, Amplify CLI. To install it and learn a little bit how it works follow the [Amplify CLI](Amplify) wiki page.

After installing Amplify and setting up our cloud project, we are ready to see it live in our machines! We can do this by following this command:

- ``` npm start ```


Perfect! Now you have a working version of our project in you local machine! 🥳

Any questions, suggestions or feedback feel free to contact [me](https://github.com/mateoglzc).




