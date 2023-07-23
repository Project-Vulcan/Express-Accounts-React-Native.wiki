# Introduction

This is the first in what will be a series of homework assignments which will teach you to develop a mobile app using [React Native](https://reactnative.dev/). Through this series, you will learn all of the tools you need to produce a functional app that runs on Android, Apple and as a website. In other words, it'll run _natively_ on each of those device types.

# Setting up your mobile device

Eventually, we will deploy our app to the Android or Apple store and you'll be able to download it as you would any other app. For now, we need a way of testing out the app during it's development to see how various features are working. To do that, we need an intermediatory app called [Expo Go](https://expo.dev/client). If you are reading this on your mobile device, you can download the Android app [here](https://play.google.com/store/apps/details?id=host.exp.exponent&fbclid=IwAR2bq--U66BZLlbD0oRlVypcZ4rSB5hA97pRIOi3_BmJ7C5PmHJha5WFwRs) or for Apple devices [here](https://itunes.apple.com/app/apple-store/id982107779). Once it is installed, there's nothing to do until we come back to use it later in this tutorial.

# Create your Branch

Like most [Git](https://en.wikipedia.org/wiki/Git) projects, this one will be split into multiple parallel [branches](https://en.wikipedia.org/wiki/Branching_(version_control)). More on branches [here](https://github.com/dubway420/express-accounts-native/issues/7). You now need to create your own branch to work on during this tutorial. Head over to the [branches page](https://github.com/Project-Vulcan/Express-Accounts-React-Native/branches) page for this repository and click the green**New Branch** button in the top right hand corner (highted in red). Put something memorable as the branch name (your own name is fine) and ensure that _Homework_ is the source, then click **create new branch**.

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

## The Terminal

Below the editor panel is the terminal (yellow) which allows us to interact with the virtual computer that is behind our Codespace. This computer is running the [Ubuntu Linux](https://www.howtogeek.com/763775/what-is-ubuntu/) and you can interact with the terminal as you would with the [command line on most other Linux computers](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview). 

The terminal allows us to enter instructions to the computer, but also allows the computer to output information to us. The bottom line of the terminal is called the command prompt and allows us to enter instructions which are executed by the operating system. If you are unfamiliar with a command line interface, you might want to have a mess around with it for a bit. Here are some commands which are commonly used:

`ls` - list the files in the current directory

`pwd` - return the current directory

`mkdir <dir_name>` - make a directory with the name _<dir_name>_

`cd <dir_name>` - change to a directory with the name _<dir_name>_

# Installing The Software we Need

We're going to install some software on our Codespace virtual computer which will allow us to develop and test our app. If you have been experimenting with the commands above, you might be in another directory to the one we started in. If so, go back there by entering the following command in the prompt:

`cd /workspaces/Express-Accounts-React-Native`

Now, to install the software we need, we are going to use a [package manager](https://en.wikipedia.org/wiki/Package_manager) called [npm](https://www.npmjs.com/). A package manager is just a piece of software which allows us to manage the installation of other software and npm is specialised around JavaScript packages (which we will be using a lot in this project).

The software package which we will install here is called [create-react-native-app](https://www.npmjs.com/package/create-react-native-app) and as the name suggests allows us to make a simple app using the react native framework. Enter the following line in the command prompt to install it:

`npm install create-react-native-app`

When that's done, move onto the next section.

# Creating our First App

With the aforementioned software installed, we can actually make a simple app from a template very easily. Enter the following command into the prompt:

`npx create-react-native-app`

You should now see a prompt asking you to enter a name for your app. Lets call it **homework1**.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/6ded881a-c025-44e7-a9b3-3d6e658a44ca)

Next, you should select the option to create an app from template.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/505775f5-3d08-44c1-98f1-57d194f31d31)

Scroll down to the _with-tab-navigation_ option and select it. 

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/8cfa6a66-0b65-4dd8-a233-4f768dc83578)

Once you press enter, you might want to go get a cup of tea or coffee, because this takes a while. When it is done, a message similar to the following should appear:

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/1c8b613f-1e03-403e-9ecd-2b14081a5bb9)

# Testing our App

Now that we have created the app, let's test it out on our devices. The first thing we want to do is move into the folder that we just created our app in. On the terminal command prompt, enter the following:

`cd homework1`

Now we are in the app directory, we can start a testing server by entering the following command:

`yarn start --tunnel`

If a message pops up asking you to install something to use tunnels, press the Y key to accept. Eventually you should see a message as follows which includes a QR code:

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/789006ad-e6fd-4686-b821-d2c3db6c4bcf)


Now how do we load the app up on our mobile devices? It depends:

- If you are using an Android device, load the Expo Go app that we installed at the start of this tutorial. There should be a **scan QR code** option on the main page. Press this and then scan the QR code that's now on the terminal.
- If you are using an Apple device, simply open your camera app and scan the QR code.

Once you've done one of these, you should see the app load up on your phone. If it looks anything like this, then congratulations! You have created your first app!

<img src="https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/ec1ba43c-1a7d-4515-b6ad-ed8e79cf020a" width="250" height="400" align = "center">

There's not much to do or look at - just two buttons at the bottom which changes the page between the _Home_ and _Settings_ pages. That's it for this lesson! 




