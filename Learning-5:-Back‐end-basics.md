# Introduction

In this homework, we will be moving towards the back-end of software development. At this point you might be in one of three states of mind:

- **Front-end fanatic** - after going through the last few homework assignments, you might be feeling like the front-end stuff is _really for you_. Perhaps the more creative, design aspects really appeal to you and you're not really interested in any of this coding nonsense. This is a perfectly reasonable attitude and it might end up that you become a developer focused highly on the front-end. Nevertheless, I'd strongly recommend that you try to still follow along with the rest of this homework series. Regardless of how close to the front-end your specialism ends up being, it will be of benefit for you to at least have a passing understanding of back-end development so that you can effectively communicate with those working in these areas. Also, even in the back-end, you may still find concepts that appeal to you as a front-end focused developer, such as _conditional formatting_ that we will discuss in this assignment.

- **Back-end buff** - perhaps all this front-end stuff is starting to get on your nerves and you are more in this for the coding, problem solving, data analysis and so on. As a person who isn't very aesthetically minded and has no real creative ability or eye for design, I fully understand how you feel. We're going to dive into a lot more of the coding, logic and so on in the next few assignments, so there will be something to appeal to you.

- **Confusion and/or apathy** - perhaps you are feeling complete confusion or a lack of interest so far as you have just dragged yourself through the homework assignments so far out of a sense of duty or guilt. This too is a reasonable state of mind, especially if this is your first experience with software development and coding. It might all feel a bit weird and alien to you: this is perfectly normal. Like learning any deep skill, there's a lot to take in and early on you might be doing stuff that doesn't really seem to make sense. I'd encourage you to stick it out. Discuss with me privately, post an [issue](https://github.com/Project-Vulcan/Express-Accounts-React-Native/issues) or look for help on [Stack Overflow](https://stackoverflow.com/). If apathy and a lack of interest/enjoyment of this work is what you are feeling then try to just see software development as a _means to an end_. Like creating a great artwork or running a marathon, the _getting there_ can be a real struggle, but the achievement at the end can be extremely rewarding.

In this assignment, we will cover two concepts:

1. **State** - this is a means of temporarily storing user data with the app. This could be things like user preferences and other details. I like to this of _state_ as like the short-term memory of the app.
2. **Conditional styling** - changing the formatting and appearance of the components within the app depending on how the user interacts with it, or their preferences. So far, the style of our app has been _static_: we define it and it stays that way.

As you can imagine, these two concepts are very related. In fact, the latter is largely dependent on the existence of the first. In this assignment we will go through them sequentially. If you spent some time looking at the [code from the last assignment](https://github.com/Project-Vulcan/Express-Accounts-React-Native/blob/HomeworkFiles/Learning4/PlacementApp.js), you might recognise a few of the features from this homework.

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

Replace `<commit code>` with your copy & pasted commit code as explained above. Once you have entered this, you should see a message explaining what has just happened. Take a look at `App.js` and you'll see it looks exactly as it did back in homework assignment 3. Well done, you just learned a very important skill!

# Adding style to the text box

If you completed the [advanced challenge](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-3:-More-on-the-front%E2%80%90end-(and-more)#advanced-challenge) in homework assignment 3, you can skip to the next session. If not, read on. 

Go into `styles.js` and add the following style definition:

```
     textboxOn: {
      marginTop: 16,
      paddingVertical: 8,
      borderWidth: 4,
      borderColor: '#20232a',
      borderRadius: 6,
      backgroundColor: '#00FF00',
      color: '#20232a',
      textAlign: 'center',
      fontSize: 30,
      fontWeight: 'bold',
    },
```
Remember that each style definition block needs to be separated by a comma (`,`). Now go back to `App.js` and take a look at the `<Text>` component definition within the `HomeScreen` function that should be around line 10. We need to add a reference to the style definition we just made in `styles.js`. See if you can figure out how to do this yourself, but you can check against line 10 of my version [here](https://github.com/Project-Vulcan/Express-Accounts-React-Native/blob/2605f51bfbf3d57cfafa89e48657ebecb4b815b7/Learning5/App.js#L10). If all has gone well, your app should now look like this.

<img src="https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/2a0cb2e4-d054-41fc-b2c2-4b8a124fb5ad" width="250" height="400">

Don't worry if it isn't exactly the same, as long as you can clearly see the difference between the `<Text>` component and the surrounding `<View>`.

# Defining the initial state

As I mentioned in the introduction, [state](https://www.geeksforgeeks.org/react-native-state/) is kinda like the short-term memory of our app. In most apps that we use day-to-day, rarely do they remain static. We might enter information, press buttons and so on. We want to store this information so it can have a persistent effect. This is where state comes in.

The first thing we need to do is import the _useState_ function which we'll add to our import statements. Add the following as the last line of your imports (should be around line 6):

`import { useState } from 'react';`

Next, we need to add the following line of code within the `HomeScreen` function:

`const [message, setMessage] = useState("Hello!");`

It should be on a blank line after the `{` opening the `HomeScreen` function and before the line containing the `return` statement. In this line of code we are defining a _constant_ (`const`) called _message_ and a function to change this called _setMessage_. We are setting the initial state to a value of "Hello!". 

Do you see words between the opening (`<Text>`) and closing (`</Text>`) statements?

`<Text style={styles.textboxOn}>Home!</Text>`

It currently has a value of `Home!`. Lets instead use the `message` _constant_ to define the value that the `<Text>` component displays. Change this line to as follows:

`<Text style={styles.textboxOn}>{message}</Text>`

Here, the curly brackets (`{}`) indicate that we want to use a value defined within our app's code. Refresh the app on your device and you should see that the text in the box at the centre of the screen has now changed. You could now change the text within your `useState` to change the text. Have a mess around with it!

# Changing the state

So far, we have defined the initial state of one _constant_ of our app. How do we dynamically change it within the app? To do this, we must define an `onPress` condition for our `<Text>` component. In effect, we are saying what we want to happen when an user presses the text. We want to tell it to change the value of `message` to something else - in this case, lets set it to "Goodbye!" (but you can choose whatever you want). Your `<Text>` component should look like this:

`<Text style={styles.textboxOn} onPress={() => setMessage("Goodbye!")}>{message}</Text>`

Now, refresh your app on your device and try pressing the textbox - you should see it change! You've officially stored data within the app and dynamically changed it. 

# Style dependent on state

So now you're able to change the state within your app, how about we use it for something more exciting? Lets change the style definition based on state. Lets start by making another style definition within `styles.js`. Copy & paste the following:

```
textboxOff: {
      marginTop: 16,
      paddingVertical: 8,
      paddingHorizontal: 5,
      borderWidth: 2,
      borderColor: '#000000',
      borderRadius: 6,
      backgroundColor: '#ff6347',
      color: '#C0F20A',
      textAlign: 'center',
      fontSize: 30,
      fontWeight: 'bold',
    },

```

As you can see, there are only a few small changes from `textboxOn`.

Now, we are going to define two constants that represent alternate versions of our `<Text>` component. Put these two lines of code just below the `function HomeScreen() {` declaration:

```
const offText = <Text style={styles.textboxOff} onPress={() => toggleButton(0)}>Off</Text>
const onText = <Text style={styles.textboxOn} onPress={() => toggleButton(1)}>On</Text>
```
You can see the _onPress_ condition that we discussed previously. In this case, we are saying that we want a function called `toggleButton` to be called with an argument of either `0` or `1`.

We want to set a _default_ selection of these two values in our app _state_ by placing this line of code below the two above:

`const [button, setButton] = useState(offText);`

As you can see, we have set the initial state to `offText` in a property we are calling `button`. We can change this using the `setButton` function.

 You then want to replace the `<Text>` component definition with the property we just defined (`button`). Remove the corresponding line (`<Text style={styles.textboxOn}>Home!</Text>`) and replace it with `{button}` as shown below:

```
  return (
    <View style={styles.homeScreen}>
      {button}
    </View>
  );

```
Refresh the app and you should see the _off_ button highlighted in red. At this point, you could try changing `useState(offText)` to `useState(onText)` and seeing what affect that has on the app. What we want is the ability to toggle between the _on_ and _off_ states by a touch of the text - essentially a toggle button.

# The if statement

To be able to do _conditional_ processes such as what we intend to do, we must introduce the _if statement_. In the words of Seymour Skinner from the Simpsons, an _if_ statement simply means to do something if a condition is met. 

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/00b03ee1-1bbf-48f9-ade0-f05561bdd561)



 

 





 