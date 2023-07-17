# Introduction

This is one more homework focusing on the front-end before we move only other things. We will mainly be learning about _padding_ and _margins_ within elements such as `<Text>` or `<View>` components. I have to admit that defining _styles_ is far from my forte and I struggle with app front end stuff in general. You might find that front-end development and the aesthetics of the app is absolutely **your thing** and you end up specialising in this aspect. I certainly hope someone does! I can see how it could certainly be the most _fun_ and _creative_ aspect of development: you could really put your creativity and passion into it. Me on the other hand, I have no creative spark at all...

So what will we be learning about in this homework? We're going to be learning about what is probably the most technical aspect of front-end development. We're going to be looking at three things in particular:

1. **Placement** - how items are placed within the space of the app i.e. left, right, centre, top and bottom etc.
2. **Margins** - a sort of empty space around components
3. **Padding** - often confused with margins, this is an empty space _within_ components

Lets tackle them one by one.

# Placement

As the name suggests, this is all about how components are placed in relation to one another in our app. The placement of items in a view are controlled with a number of style parameters with the main ones listed below:
<br/>
<br/>

```
flexDirection: 'row'/'row-reverse'/'column'/'column-reverse',
justifyContent: 'flex-start'/'flex-end'/'center'/'space-between'/'space-around'/'space-evenly',
alignItems: 'flex-start'/'flex-end'/'center'/'stretch'/'baseline',
direction: 'inherit', 'ltr', 'rtl',
flexWrap: 'nowrap'/'wrap'/'wrap-reverse'
```

For each of `flexDirection`, `justifyContent`, `alignItems`, `direction` and `flexWrap`, I have listed the options you can specify for it delineated by a forward-slash (`/`). What do they all do/mean? Well, it would be too much to explain them all here and to be honest I can never remember (neither should you be expected to). It would be best instead to demonstrate what they do through a mock-up app. At this point, it is worth ensuring you have done a [Git Commit](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-3:-More-on-the-front%E2%80%90end-(and-more)#git-commit) following homework assignment 3.

With your Codespace up and running and after [navigating to the directory of your app, start the development server with the appropriate command](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-1:-Creating-a-Basic-React-Native-JS-App#testing-our-app). Now, open up `App.js` and replace the contents of it with the contents of [this file](https://github.com/Project-Vulcan/Express-Accounts-React-Native/blob/HomeworkFiles/Learning4/PlacementApp.js). (If you want to make it easy to copy & paste, click the _Raw_ button to get the plain text). Don't worry about losing your work or it being overwritten - it's saved on GitHub, remember?

[Load up the app on your device](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-1:-Creating-a-Basic-React-Native-JS-App#testing-our-app) and you should now see a very different display to before. If it doesn't quite work on your device, you can also simulate this app in your browser [here](https://reactnative.dev/docs/layout-props?language=javascript).

<img src="https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/fe1f4df0-66d8-44f3-b324-bc6625f87aee" width="250" height="400">

What you are seeing is a screen split into two main components:

- The **top-half** shows a `<View>` component with three squares inside, each representing a sub-component. You can see this component defined from about [line 63](https://github.com/Project-Vulcan/Express-Accounts-React-Native/blob/edb6a51e24e8ce63a64a535b79d1b951fbd2cb96/Learning4/PlacementApp.js#L63C3-L63C61) to [line 71](https://github.com/Project-Vulcan/Express-Accounts-React-Native/blob/edb6a51e24e8ce63a64a535b79d1b951fbd2cb96/Learning4/PlacementApp.js#L71).
- The **bottom-half** gives a series of five buttons which allow us to cycle through the possible options for each of the parameters mentioned above. There's also buttons allowing us to add or remove squares.

Have a mess around with these buttons and see what effect it has on the placement of the squares in the above `<View>`. Try and understand how each option for each parameter works. I have had a mess with it for a while and I still don't really understand what most of them do. I really hope someone can! Ultimately, it doesn't really matter if we fully understand it, what matters is that we can **get what we want**. For example, what if we want the components in a vertical column, horizontally centred with some space between each one?

<img src="https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/c6e8017b-def8-4e6d-af1f-9026300f4e38" width="250" height="400">

From the settings shown in the image, if we wanted our style to look like this we'd set the definition as:
<br/>
<br/>
```
flexDirection: 'column',
justifyContent: 'space-around',
alignItems: 'center',
direction: 'inherit',
flexWrap: 'nowrap'
```

We should keep this demonstration app as reference and come back to it any time we need a specific placement layout. It might be also worth bookmarking [this page](https://reactnative.dev/docs/layout-props?language=javascript). 

# Margins and Padding

These options are closely related so we will discuss them together. Lets demonstrate how it works by modifying our demonstration app that we've created. In `App.js`, head to where we define the `Square` components - it starts around [line 184](https://github.com/Project-Vulcan/Express-Accounts-React-Native/blob/edb6a51e24e8ce63a64a535b79d1b951fbd2cb96/Learning4/PlacementApp.js#L184). Start by adding a `<Text>`component within the `<View>` as shown in the code snippet below. The only style parameter we are defining for the [text component](https://reactnative.dev/docs/text) is a _fontSize_ of 50. This text component will just consist of the letter A as shown. Then proceed by changing the style definition of our `<View>` component: begin by commenting out lines 187 & 188 (the fixed _height_ and _width_ of the square) then add a _margin_ of 15 and a _padding_ in the _horizonal_ direction of 20. We also want to ensure that our letter A will be centrally positioned within the square, so set the _alignItems_ parameter to 'centre'.

```
const Square = () => (
  <View
    style={{
      // width: 100,
      // height: 100,
      margin: 15, 
      paddingHorizontal: 20,
      alignItems: 'center',
      backgroundColor: randomHexColor()
    }}>

    <Text style={{fontSize: 50}}>A</Text>
  </View>
);

```

Hopefully, your app should now look similar to the image below:

<img src="https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/ace95f1a-2181-4c1d-bb52-1dac4d0b8b82" width="250" height="400">

It would be worth at this point **exploring** and **experimenting** with modifying the code you just added. Try commenting out some of the parameters or changing their value or type. You could change the _padding_ or _margin_ to _Horizontal_ or _Vertical_, or just on one side as shown in the image below. You could change the _fontSize_ or even change the text _A_ to something else/more.  Remember that altering these values changes the layout of the contents of the `Square` (i.e. the text), not the placement of the squares themselves. To change that, we can press the buttons on the app or more permanently change the placement of the squares by overwriting the options in `hookedStyles` (see [lines 40 to 46](https://github.com/Project-Vulcan/Express-Accounts-React-Native/blob/edb6a51e24e8ce63a64a535b79d1b951fbd2cb96/Learning4/PlacementApp.js#L40C9-L40C22)).

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/4e90ab33-f5d3-496f-afef-fbef6a3377b1)

# Summary 

You've learned a lot about the front-end of app development in this homework. You've learned how to control the placement of components within **parent** component (such as a `<View>`). You've also learned about _margin_ and _padding_ as a way of changing the size and shape of components. I highly recommend making a git commit at this point with a clear commit message. If we ever get stuck with layouts in the future, we can always checkout this stage to do some experimentation and figure out what set of parameters we need.

We're just about done with the front-end for this series of homework assignments. Obviously, there is lots more we could consider and perhaps you could explore it more elsewhere on the internet, but I think we have the fundamentals covered here. In the next few homework assignments, we will explore some topics more on the back-end of app development.

See you in the next one!
