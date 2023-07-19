# Introduction

In the [last homework](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-5:-Back%E2%80%90end-basics) we learned how to change the state within an app. We are now able to to store information and dynamically change things accordingly.

How about we use **state*  for something more exciting? Lets change the style definition based on state. 

# Style dependent on state

Lets start by making another style definition within `styles.js`. Copy & paste the following:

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
  const offText = <Text style={styles.textboxOff} onPress={() => setButton(onText)}>Off</Text>
  const onText = <Text style={styles.textboxOn} onPress={() => setButton(offText)}>On</Text>
```
You can see the _onPress_ condition that we discussed previously. In this case, we are saying that we want a function called `setButton` to be called with an argument of either `onText` or `offText`. You'll notice that these arguments are the actual names of these two _constants_ we have just defined.

We then want to do a couple of things using the following line of code which you should add after the definitions above. We are defining a 

`const [button, setButton] = useState(offText);`



You then want to replace the `<Text>` component definition with the property we just defined (`button`). Remove the corresponding line (`<Text style={styles.textboxOn}>Home!</Text>`) and replace it with `{button}` as shown below:

```
  return (
    <View style={styles.homeScreen}>
      {button}
    </View>
  );

```
Refresh the app and you should see the _off_ button highlighted in red. Pressing the "button" should switch to the _on_ style, which if pressed returns us to the _off_ configuration. I place "button" in inverted commas because it is not _technically_ a [button](https://reactnative.dev/docs/button) in an official sense (we'll talk about this more in a later homework).

<img src="https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/dfcaac6c-557e-4ff2-9171-98a3ce05de67" width="550" height="400">

# Summary

Congratulations! You have just created an _interactive_ app. I am going to make my usual reminder to *make a git commit* here. 

At this point, you are on the cusp of gaining the skills needed to make a fully-fledged app. In fact, you could probably make a fairly simple app with the skills you have right now. If you have an idea in mind, why not go ahead and give it a try? Make a new branch in the repository (or even create a repository of your own) and follow the steps from [homework assignment 1](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-1:-Creating-a-Basic-React-Native-JS-App). Then, just try out some various things you've learned during the series. Don't forget to make regular commits so you can always _checkout_ and earlier commit if something goes wrong.

In the next assignment we will use **state* for something more involved. See you there!
