# Introduction

This is the first in what will be a series of homework assignments which will teach you to develop a mobile app using [React Native](https://reactnative.dev/). Through this series, you will learn all of the tools you need to produce a functional app that runs on Android, Apple and as a website. In other words, it'll run _natively_ on each of those device types.

# Setting up your mobile device

Eventually, we will deploy our app to the Android or Apple store and you'll be able to download it as you would any other app. For now, we need a way of testing out the app during it's development to see how various features are working. To do that, we need an intermediatory app called [Expo Go](https://expo.dev/client). If you are reading this on your mobile device, you can download the Android app [here](https://play.google.com/store/apps/details?id=host.exp.exponent&fbclid=IwAR2bq--U66BZLlbD0oRlVypcZ4rSB5hA97pRIOi3_BmJ7C5PmHJha5WFwRs) or for Apple devices [here](https://itunes.apple.com/app/apple-store/id982107779). Once it is installed, there's nothing to do until we come back to use it later in this tutorial.

# Create your Branch

Like most [Git](https://en.wikipedia.org/wiki/Git) projects, this one will be split into multiple parallel [branches](https://en.wikipedia.org/wiki/Branching_(version_control)). More on branches [here](https://github.com/dubway420/express-accounts-native/issues/7). You now need to create your own branch to work on during this tutorial. Head over to the [branches page(https://github.com/Project-Vulcan/Express-Accounts-React-Native/branches) page for this repository and click the green**New Branch** button in the top right hand corner (highted in red). Put something memorable as the branch name (your own name is fine) and ensure that _Homework_ is the source, then click **create new branch**.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/43721202/8daa3ab5-d5e0-4802-ad66-005095ed9296)

You should now see your branch appear in the list. Great job!

# Create your own Virtual Computer with Codespaces

You're now going to set up a virtual computer which will provide you with a development environment to create your app. We will do this with the cloud computing platform provided by GitHub called [Codespaces](https://docs.github.com/en/codespaces/overview). This will allow you to work on development of your app from anywhere, with any computer logged into your GitHub account. 

To create your Codespace, head back over to the [main page](https://github.com/Project-Vulcan/Express-Accounts-React-Native/) for this repository. Ensure you are on your own branch (circled in red) and click the green **<> Code** button in the top right hand corner. Then click the plus (+) button to create your Codespace which should open up a new tab. When it is loaded, move on to the next section.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/43721202/000da2af-52b5-4106-bb34-27c5d10b29dc)

# Codespaces Familiarisation

What you should now be presented with is called an [integrated development environment](https://en.wikipedia.org/wiki/Integrated_development_environment) (IDE) which provides all of the tools we need to read, write and edit our [source code](https://www.ionos.co.uk/digitalguide/websites/web-development/source-code-explained-definition-examples/) which allows our app to work. 

The IDE is split into several panels. On the left is the navigation pane (red) which has several buttons which control the panel to the right (green) which by default displays the file tree. This contains all of the files and folders within our project, but currently there is only one - the licence file - which if clicked on will be displayed in the editor panel (blue). This panel is where will be doing most a large part of our work.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/f9ad4b7a-c171-456a-a8c9-82d8cfd46365)

Below the editor panel is the terminal which allows us to interact with the virtual computer that is behind our Codespace. This computer is running the [Ubuntu Linux](https://www.howtogeek.com/763775/what-is-ubuntu/) and you can interact with the terminal as you would with the [command line on most other Linux computers](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview). 

