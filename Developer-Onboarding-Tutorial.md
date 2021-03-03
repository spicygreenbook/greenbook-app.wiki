A special thank you to [Christian Garza](https://github.com/C-Garza) for putting this document together as well as the video.
[Available as a video here](https://youtu.be/WA54qPafeRU)

This document will teach you how to contribute to the greenbook-app repository on GitHub. You will need to have git installed on your computer, which can be installed from this link here:
https://git-scm.com/downloads

## 1. Fork Repository
Fork the repository by clicking on the fork button on the top right of the greenbook-app page. Choose your account and this will create a copy of the repository on your account.

![Fork Repo Image](https://images.prismic.io/spicygreenbook/11d52119-d423-48ca-bd0e-eb53a27e73c2_Selection_999%28066%29.png?auto=compress,format)

## 2. Clone Repository
Go to your forked repository and click the green “Code” button and copy the HTTPS link shown there. 

![Clone Repo Image](https://images.prismic.io/spicygreenbook/ec7dc79d-1d1f-4703-99f6-76aac8a7a00e_Selection_999%28067%29.png?auto=compress,format)

Now navigate to a new folder on your computer where you want to clone the repository files to.
Open a terminal in this folder with the git terminal or one in your code editor and type the command with the link you copied:
git clone https://github.com/YOUR_ACCOUNT_NAME/greenbook-app.git .

This will copy all the files from the forked repository to the folder you ran this command in and create a local git repository.

## 3. Install Dependencies
 Next we need to install the libraries and packages that this project depends on. We start by running:
`npm install`

This will install the node modules that this project needs. After that is finished installing, we will run the command:
`npm install expo-cli --global`
This will install the Expo CLI needed for mobile development. 

## 4. Create a Branch
Next we need to create a git branch to make our changes to. It’s always good practice to make changes on branches and then merge them into master when they are ready. To create a branch, we use the command:
`git checkout -b branch-name`

where branch-name can be whatever you want to name the branch. Try to make the branch name related to the issue or feature you are working on. This command will create that branch and switch your workspace to that branch. You can always check what branch you are with the command:
`git branch`
* branch-name
  master

git branch is the command, and it’ll output a list of branches like so, with the asterisk (*) being what branch you are currently on. You’re ready to start making changes!

## 5. Testing on Web
To see live changes we make in our code on the web, we need to run the command:
`npx next dev`

which will run Next.js on our browser at the address http://localhost:3000. Now when we save in our editor, the browser should refresh with the new changes. Use this to test your web changes on desktop and mobile sized devices.

## 6. Testing on Mobile
To test on our mobile devices we need to run Expo with the command:
`expo start`

which will start and open Expo in our browser. To use your own mobile device, install the Expo Go App from your respective app store and choose one of the various ways to connect your device. For instance, I use an Android device and connect it to my PC with a USB cable and use the “Local” connection on Expo Dev Tools that opened in the browser and then “Run on Android device/emulator”. Make sure your changes don’t stop functionality of the mobile app.

## 7. Commit Changes
You can see what files you have changed with the command:
`git status`

which will show you all files you have edited and saved. When you are ready to finalize and add your changes to the branch, you will run the command:
`git add .`

which will add all the files you edited to the stage, ready to be committed. To commit a file, you will run the command:
`git commit -m "Talk about changes made here"`

which will add the changes to the branch. You can add whatever message you want in between the quotes, but try to be short and concise with these commit messages.

## 8. Push Changes to Fork
Now that you’ve committed your changes, you can push them to your forked repository. To do that, we run the command:
`git push origin branch-name`

where branch-name is what you named your branch. This will push your changes from your branch to your master branch in the forked repository.

## 9. Create Pull Request
When you push your changes to your fork, go back to your forked repository over on GitHub and at the top will be a green “Compare & pull request” button.

![Create PR Image](https://images.prismic.io/spicygreenbook/b61a14e3-5271-4dba-95ab-8aae129782dc_Selection_999%28068%29.png?auto=compress,format)

Click that button to compare your changes before making a pull request. It will take you to a page where you can review the files you’ve changed and title and comment your pull request. Try to comment on what devices you’ve tested the changes on, such as Android or iOS and Web. When you are ready, click the green “Create pull request” button and that’s it. Someone will review it and ask any questions if they are needed and hopefully merge the request.

## 10. Keeping Fork Up To Date
You may notice that your forked repository falls behind the original greenbook-app. On your forked repository, you might notice a message at the top like, “This branch is 19 commits behind spicygreenbook:master.” To keep your fork up to date, we need to head back to our local repository on our machine. Open your terminal and run the command:
`git remote add upstream https://github.com/spicygreenbook/greenbook-app.git`

which will add another remote where we can pull changes directly from the original greenbook-app repository. If you’re wondering where I got the link from, it’s the same green “Code” button from Step 2 except for the original repository and not our fork. Now, to pull changes from the greenbook-app repository master branch, we have to make sure we are on our master branch. To do that, we run the command:
`git checkout master`

which will switch us to the master branch. And then to pull changes we run the command:
`git pull upstream master`

which will pull changes from the greenbook-app master branch and merge them with our master branch. Now that we have the updated changes on our local repository, we can push them to our forked branch using the same command from Step 8:
`git push origin master`

where we are pushing the master branch this time. Now if we head back to our forked repository on GitHub, we can see that the master branch is now even and up to date. Make sure your repository is up to date when you decide to make future contributions.