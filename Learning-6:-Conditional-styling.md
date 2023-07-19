# Style dependent on state

In the [last homework](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-5:-Back%E2%80%90end-basics) we learned how to change the state within an app. We are now able to to store information and dynamically change things accordingly.

How about we use **state*  for something more exciting? Lets change the style definition based on state. Lets start by making another style definition within `styles.js`. Copy & paste the following:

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
Refresh the app and you should see the _off_ button highlighted in red. At this point, you could try changing `useState(offText)` to `useState(onText)` and seeing what affect that has on the app. What we want is the ability to toggle between the _on_ and _off_ states by a touch of the text - essentially a toggle button.

# The if statement

To be able to do _conditional_ processes such as what we intend to do, we must introduce the _if statement_. In the words of Seymour Skinner from the Simpsons, an _if_ statement simply means to do something if a condition is met. 

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/00b03ee1-1bbf-48f9-ade0-f05561bdd561)

If we want to add the function of switching the style of the text button between _on_ and _off_ styling, we have two situations (or states) the app could be in:

1. The text button is set to _off_. Pressing the button should switch it to _on_ (this is the default state of the app currently) 
2. The text button is set to _on_. Pressing the button should switch it to _off_ (the condition that should follow pressing the button in 1.)

I've represented these two states in the two screenshots below. State `1` is on the left, state `2` is on the right. Pressing either "button" should switch to the other. I place "button" in inverted commas because it is not _technically_ a [button](https://reactnative.dev/docs/button) in an official sense (we'll talk about this more in a later homework).

<img src="https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/dfcaac6c-557e-4ff2-9171-98a3ce05de67" width="550" height="400">

So how are we going to represent this in code? Take a look at the code block below:

```
  const toggleButton = (val) => {

    
    if (val === 1) {

      setButton(onText)
 
    } 
    else {

      setButton(offText)

    }

  }

```
Place this chuck of code after what we added above and before the `return` statement. Lets break-down what it all means:

1. It's a _const_ that acts like a _function_ (don't worry about this). It takes a single argument (`val`)
2. There's then an _if statement_ that tests **True** if our argument (`val`) is equal to `1` 
3. Upon a **True** condition, the state property `button` is changed to onText
4. If `val` has any other value to `1`, then it tests false
