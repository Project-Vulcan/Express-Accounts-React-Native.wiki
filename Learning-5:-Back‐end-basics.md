# Introduction

In this homework, we will be moving towards the back-end of software development. At this point you might be in one of three states of mind:

- **Front-end fanatic** - after going through the last few homework assignments, you might be feeling like the front-end stuff is _really for you_. Perhaps the more creative, design aspects really appeal to you and you're not really interested in any of this coding nonsense. This is a perfectly reasonable attitude and it might end up that you become a developer focused highly on the front-end. Nevertheless, I'd strongly recommend that you try to still follow along with the rest of this homework series. Regardless of how close to the front-end your specialism ends up being, it will be of benefit for you to at least have a passing understanding of back-end development so that you can effectively communicate with those working in these areas. Also, even in the back-end, you may still find concepts that appeal to you as a front-end focused developer, such as _conditional formatting_ that we will discuss in this assignment.

- **Back-end buff** - perhaps all this front-end stuff is starting to get on your nerves and you are more in this for the coding, problem solving, data analysis and so on. As a person who isn't very aesthetically minded and has no real creative ability or eye for design, I fully understand how you feel. We're going to dive into a lot more of the coding, logic and so on in the next few assignments, so there will be something to appeal to you.

- **Confusion and/or apathy** - perhaps you are feeling complete confusion or a lack of interest so far as you have just dragged yourself through the homework assignments so far out of a sense of duty or guilt. This too is a reasonable state of mind, especially if this is your first experience with software development and coding. It might all feel a bit weird and alien to you: this is perfectly normal. Like learning any deep skill, there's a lot to take in and early on you might be doing stuff that doesn't really seem to make sense. I'd encourage you to stick it out. Discuss with me privately, post an [issue](https://github.com/Project-Vulcan/Express-Accounts-React-Native/issues) or look for help on [Stack Overflow](https://stackoverflow.com/). If apathy and a lack of interest/enjoyment of this work is what you are feeling then try to just see software development as a _means to an end_. Like creating a great artwork or running a marathon, the _getting there_ can be a real struggle, but the achievement at the end can be extremely rewarding.

In this assignment, we will cover two concepts:

1. **State** - this is a means of temporarily storing user data with the app. This could be things like user preferences and other details. I like to this of _state_ as like the short-term memory of the app.
2. **Conditional styling** - changing the formatting and appearance of the components within the app depending on how the user interacts with it, or their preferences. So far, the style of our app has been _static_: we define it and it stays that way.

As you can imagine, these two concepts are very related. In fact, the latter is largely dependent on the existence of the first. In this assignment we will go through them sequentially.

# Git Checkout

In the first few homework assignments, we developed a simple app and made some changes before you committed these changes to the remote repository. In [assignment 4](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-4:-Placement,-margins-and-padding) we overwrote most of those changes and made a very different app. As I recommended in the [summary of the last assignment](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-4:-Placement,-margins-and-padding#summary), I strongly recommend saving your charges at this point by making a [Git commit](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-3:-More-on-the-front%E2%80%90end-(and-more)#git-commit) as we discussed how to do in homework assignment 3. Once you've done that, we need to go back to how the app was at the [end of homework assignment 3](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-3:-More-on-the-front%E2%80%90end-(and-more)#summary). Don't worry if you didn't do the Advanced bit. Now, we could just go and copy & paste some code from the repository pages, but this is actually a great opportunity to learn how to _checkout_ an earlier commit. So lets do that.

Start by loading up your Codespace and then entering the following command into the terminal:

`git log`

This should give you a summary of the git history of your branch. If you've been following my recommendations of when to make commits, your summary should look something like this:

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/28f0479b-1ed3-43d6-a2c4-feb8eafa6a37)

You should see three or four commit summaries: 

1. The _Initial commit_ of this branch which I have highlighted in yellow. All branches have this, it just signifies their start. Highlighted in green. 
2. The _first commit_ you made during [homework assignment 3](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-3:-More-on-the-front%E2%80%90end-(and-more)#git-commit). Highlighted in yellow. 
3. Hopefully you made a _second commit_ after moving the style definitions to a [separate file](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-3:-More-on-the-front%E2%80%90end-(and-more)#using-the-stylesheet). Highlighted in blue.
4. A _third commit_ made at the end of the [last homework](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-4:-Placement,-margins-and-padding). Highlighted in red.

We want to go back to the second commit. Every commit has a unique code which I have underlined here in purple. You need to copy this to your clipboard. BTW if you have missed this commit, don't worry - just copy the code for the first commit instead. Now, type the following command into the terminal:

`git checkout <commit code>`

Replace `<commit code>` with your copy & pasted commit code as explained above. Once you have entered this, you should see a message explaining what has just happened. Take a look at `App.js` and you'll see it looks exactly as it did back in homework assignment 3. Well done, you just learned a very important skill
