# Introduction

In this assignment, we are going to do some more work on the front-end of our app - we're going to be making a button which can be toggled "on" and "off". This will involve taking a step back from the very front-end of our app and will involve a bit of coding logic. We're also going to create a new JavaScript file called `styles.js` which will store stylistic parameters for us which we can use throughout the app. Finally, we will introduce a more back-end concept called "state" which acts like the short-term memory of the app.

There's a lot in this homework and it can be a lot to take in. I've broken it down into segments which can be done in isolation. If you feel a bit overwhelmed, take a break and try the next segment. Any problems, give me a shout on WhatsApp or create an [issue](https://github.com/Project-Vulcan/Express-Accounts-React-Native/issues) linking here.

# Git commit
Before we get started with this homework, we are going to commit out work from the [previous session](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-2:-Front%E2%80%90end-vs-Back%E2%80%90end). It is good practice to make a commit after reaching a significant milestone or segment of progress (like completely a homework). You can make them as often or as infrequently as you like, but it's good to keep a regular schedule.

A commit is like a milestone involving several files of our choice. In the future, once we have made several subsequent commits involving these files, we will have the ability to return to (or 'checkout') any earlier commit at any time, just like loading up an old save game. It's like time travel, but for code.

The first thing to do is to look at the Source Control panel. You can switch to this clicking on the button the left (highlighted in red) or by pressing Ctrl+Shift+G. We should see some files which have been identified as having uncommitted changes. Importantly, we want to include the App.js file in this commit: click the plus (+) button next to it (highlighted in yellow) to 'stage' these changes. Do the same for the package.json file also.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/b3519253-ed48-44e1-8cba-a1127a0c281a)

Files which are staged are part of a 'package' ready to be committed. I give an example of App.js staged in the below image. I've also entered an commit message: this should always be something meaningful to the changes you have made. Once you have added a commit message, hit the `✔ Commit` button.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/effb1b26-a1a8-4b3c-be4a-87dc3fc868f2)

The final thing we need to do is sync our "local" changes (i.e. those on our Codespace) with those on the "remote" side i.e. the GitHub server. To do this, simply click the _sync_ button which is at the bottom of the Codespace screen. A message will pop up saying that you are about to push & pull all changes (click OK).

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/6ff2388e-ec07-40fa-82a5-ef89d2068fe6)

At this point, you can pop over to the GitHub page for your branch and see the changes there. Should you ever wish to come back to this point in your progress, you can _checkout_ the commit you just made.

# Creating a stylesheet

In the [previous homework](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-2:-Front%E2%80%90end-vs-Back%E2%80%90end#so-how-do-we-change-things), we made some stylistic changes by altering lines `8` and `16` of `App.js`. In that example, the style was defined within the element definition as per something like:

`<View style={{ flex: 1, justifyContent: "center", alignItems: "center", backgroundColor: "red"}}>`

and 

`<View style={{ flex: 1, justifyContent: "center", alignItems: "center", backgroundColor: "yellow"}}>`

What if instead of defining the _style_ inside the element, we define it elsewhere and just make reference to it here? We could define our _styles_ in a block here in `App.js` or we could put them in a separate file. What's 


