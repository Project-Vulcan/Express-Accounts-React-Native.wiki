# Introduction

In this assignment, we are going to do some more work on the front-end of our app. We're going to create a new JavaScript file called `styles.js` which will store stylistic parameters which we can use throughout the app. 

Any problems, give me a shout on WhatsApp or create an [issue](https://github.com/Project-Vulcan/Express-Accounts-React-Native/issues) linking here.

# Git commit
Before we get started with this homework, we are going to commit out work from the [previous session](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-2:-Front%E2%80%90end-vs-Back%E2%80%90end). It is good practice to make a commit after reaching a significant milestone or segment of progress (like completely a homework). You can make them as often or as infrequently as you like, but it's good to keep a regular schedule.

A commit is like a milestone involving several files of our choice. In the future, once we have made several subsequent commits involving these files, we will have the ability to return to (or 'checkout') any earlier commit at any time, just like loading up an old save game. It's like time travel, but for code.

The first thing to do is to look at the Source Control panel. You can switch to this clicking on the button the left (highlighted in red) or by pressing Ctrl+Shift+G. We should see some files which have been identified as having uncommitted changes. Importantly, we want to include the App.js file in this commit: click the plus (+) button next to it (highlighted in yellow) to 'stage' these changes. Do the same for the package.json file also.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/b3519253-ed48-44e1-8cba-a1127a0c281a)

Files which are staged are part of a 'package' ready to be committed. I give an example of App.js staged in the below image. I've also entered an commit message: this should always be something meaningful to the changes you have made. Once you have added a commit message, hit the `✔ Commit` button.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/effb1b26-a1a8-4b3c-be4a-87dc3fc868f2)

The final thing we need to do is sync our "local" changes (i.e. those on our Codespace) with those on the "remote" side i.e. the GitHub server. To do this, simply click the _sync_ button which is at the bottom of the Codespace screen. A message will pop up saying that you are about to push & pull all changes (click OK).

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/6ff2388e-ec07-40fa-82a5-ef89d2068fe6)

At this point, you can pop over to the GitHub page for your branch and see the changes there. Should you ever wish to come back to this point in your progress, you can _checkout_ the commit you just made. In addition, you can click the _Discard Changes_ button on any file to revert it to the latest commit, essentially resetting any progress. 

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/a2938c20-76f5-4d19-b26b-8e966dcd1362)


# Creating a stylesheet

In the [previous homework](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-2:-Front%E2%80%90end-vs-Back%E2%80%90end#so-how-do-we-change-things), we made some stylistic changes by altering lines `8` and `16` of `App.js`. In that example, the style was defined within the element definition as per something like:

`<View style={{ flex: 1, justifyContent: "center", alignItems: "center", backgroundColor: "red"}}>`

and 

`<View style={{ flex: 1, justifyContent: "center", alignItems: "center", backgroundColor: "yellow"}}>`

What if instead of defining the _style_ inside the element, [we define it elsewhere and just make reference to it here](https://medium.com/mindorks/everything-to-know-about-styling-in-react-native-7e30aed53ad)? We could define our _styles_ in a [block here](https://reactnative.dev/docs/stylesheet) in `App.js` or we could put them in a separate file. Lets do the latter - create a file in the folder of your app called `styles.js` (it should be right along App.js). Copy & paste the following into this file:

```
import {StyleSheet} from "react-native"

export const styles = StyleSheet.create({


})
```
This creates a blank stylesheet file, we now need to populate it with some styles. Luckily we have two ready made which we can place straight in. Highlight and copy the style definition within the `HomeScreen` function. Include everything within the first set of curly brackets `{}`.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/8647da27-d3c3-4b7f-a5bf-fcc0c46d5bb0)

Now head over to `styles.js` and pick an empty line between `export const styles = StyleSheet.create({` and `})`. On this line, enter a name for our style: I recommend `homeSscreen`. Make a space, then a colon (`:`) then another space, then paste the style definition you copied from `App.js`. Place a comma (`,`), make a few more empty lines below this, then repeat the process for the style definition within the `SettingsScreen` function - I recommend calling it `settingsScreen`.

I wanted you to try doing this yourself without just copy & pasted something I have done. However, you can check if you have done it correctly by comparing against my version [here](https://github.com/Project-Vulcan/Express-Accounts-React-Native/blob/HomeworkFiles/Learning3/styles.js). Do you see how I style my style file? I break each term into a different line and use regular indentation. This is just to make it easier to read and edit. You can style your stylesheet anyway you want, but try your best to be *clear* and *consistent* especially with indentation.

# Using the stylesheet

Now lets use our style sheet in our app. Head back over to `App.js` and _import_ the stylesheet by adding the following line of code after the existing import statements (should be around line 5).

`import { styles } from "./styles"`

Now, replace the style definition you copy & pasted with the `HomeScreen` function with the following:

`styles.homeScreen` 

If you called the style something different, then replace `homeScreen` with that. After you type `styles.` it should give you suggestions. Repeat the same process for the `SettingsPage`. If all has gone to plan, the app on your device should not change in appearance at all, as all you have done is move the style definition to another file. If you want to double check you are on the right track, you can see my version [here](https://github.com/Project-Vulcan/Express-Accounts-React-Native/blob/HomeworkFiles/Learning3/App.js).

It would certainly be worth making another git commit at this point. You've added one file (`styles.js`) and edited another (`App.js`) so make sure they are both _staged_, write another Commit message, hit the `✔ Commit` button and then Sync. At this point, you could have a mess around with the styles defined within `styles.js` to change some things. You could even define another style and assign it to one of the `<Text>` elements perhaps. Remember that now you have committed your changes, you can revert them at any time as explained previously in this assignment. 

# Advanced challenge

Make the Home screen look like the following image. Hint: you need to make a _style_ definition within the `<Text>` element. You might find some help on what to put in the style definition [here](https://reactnative.dev/docs/stylesheet).

<img src="https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/66f0bc46-c61b-413f-a164-10d641e48c1a" width="250" height="400">



# Summary

In this assignment, you have learned to move style definitions to a a separate, dedicated file. You might also have been introduced to making commits using Git.

So what's the point for all this? Why move styles to a different file? Well there are several reasons:

- **Tidiness** - App.js looks a bit cleaner and less cluttered now. Now image this file when we have maybe tens or hundreds of styles. It makes both our app file and style file easier to read and edit.

- **Reusability** - we might want to use the same style definition in several elements. For example, we might want several screens or text components to look similar. By defining a common style in `styles.js` we can make reference to it in several components throughout or app.

- **Collaboration** - we might get to a stage where several team members are working closely on an app. Having our overall _app functionality_ and _styles_ separated allows them to be worked on in parallel without conflict.

See you in the next assignment.


