# Introduction

In the [first homework](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-1:-Creating-a-Basic-React-Native-JS-App), we created a simple app using React Native and loaded it up on our devices using Expo Go. In this homework assignment, we will start to familiarise ourselves with how the code for the app is structured. Then we will start to make some simple changes, namely we will change some front-end attributes - colours, layouts etc.

# The development stack: front-end vs back-end

Many people in the world of web design or app development will tell you that there are two types of roles within the field: front-end and back-end. Let's quickly break down what people usually mean by these terms:

- **Front-end** - this is everything to do with how the app _looks_. This includes the layouts of each screen: where the buttons, text and graphics are. What colours are used for each element, what images are used and so on.

- **Back-end** - this is everything to do with how the app _works_. This includes everything from storing data, in-app navigation and all other functions of the app.

Some people will refer to themselves as front-end or back-end developers depending on their speciality. In my opinion, the front-end and back-end can be broken down even further: 

- **Very-front** - there are developers who work on conceptual aspects of the app, storyboarding the layout and flow of the app, selecting colour-schemes an so on. These developers might not do any coding at all with this being perhaps the most "creative" rolls. They might use anything from pen-and-paper to online tools like [Canva](https://www.canva.com/en_gb/).

- **Front-centre** - these might be developers who take the conceptual designs mentioned above and incorporate them into the functioning app. This involves writing code to correctly place the buttons, text and graphics within the app.

- **Back-centre** - this includes in-app navigation and everything to do with making the app have the functionality it should. This involves writing code to store or access data, or access some cloud based services.

- **Very-back** - this includes everything to do with storing and accessing data, usually stored on an online database. This role will specialise in the use of services such as [Google Cloud](https://cloud.google.com/), [Firebase](https://firebase.google.com/) or [Amazon Web Services](https://aws.amazon.com/).

Individual developers might be highly specialised into one of these roles, or they might find that they overlap between them. Ideally, there would be enough overlap to allow developers of various roles to effectively communicate and work together. Reading over these roles, which one appeals to you?

For now, we will all be working on each of these roles, then perhaps later we will discuss who is going to specialise into which roles (or perhaps we will naturally fall into them).

# Colours

Let's first think about perhaps the simplest aspect of the front-end of development: the colours. I say simple only in the sense that they are simple to define and specify within the app. The selection of appropriate colour-schemes is both an art and a science: it requires both an eye for aesthetics and even knowledge of psychology ([how colours make us feel](https://www.mountainvistapsychology.com/color-psychology-the-effects-of-color/#:~:text=Colors%20close%20to%20the%20red,calm%2C%20sadness%2C%20or%20indifference.)). Open any app (or website) and take a look at the colours: what colours are usually used for the text, the backgrounds, logos, banners, buttons and so on?

Now lets take a look at the app we made in the [first homework](https://github.com/Project-Vulcan/Express-Accounts-React-Native/wiki/Learning-1:-Creating-a-Basic-React-Native-JS-App). Open up your Codespace, change directory into the folder of your app by using the **cd** command:

`cd <app_folder>`

Replace <app_folder> with the name of your app. The start the development server for your app by entering the following command:

`yarn start --tunnel`

After a short while you should see a QR code pop up which can be scanned with your camera app (iOS) or with the Expo Go app (Android). If all has gone correctly, you should see the app load up on your device.

<img src="https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/ee7c2c08-3581-4002-a793-1469522a41fe" width="250" height="400">

It's a bit dull isn't it? Mostly plain white with some black text. Do you think we change chose some better colours?

# How does the app actually work?

Take a look at the file tree on the left and select the **App.js** file. You should see it open in the editor pane to the right. This file contains the guts of our application and defines what it does and how it looks. Later on we might expand our app over several files, but right now this is the main one.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/07b0186b-a961-4113-8ee4-51dd95bd5564)

This file might look extremely confusing at this point but don't worry - we'll go through it all and you don't have to understand it completely at this point. App.js roughly broken down as follows:

- **Import statements (top/blue)** - this is where we bring in any tools that are available in the React Native ecosystem. For example, a textbox exists in thousands of apps that already exist, we don't need to implement it from scratch. There are thousands of tools out there that we can import.

- **Screen functions (middle/yellow)** - have you noticed that our app has two screens (or pages) called _Home_ and _Settings_? You can switch between them by pressing the tabs at the bottom of app screen. Currently, they are both a single word with black text on a black background. They are defined by the two blocks of code that start with the _function_ keyword.

- **Navigator and app export (bottom/red)** - this block of code has a dual function. Firstly, it bundles the two screens defined above into a system that the user can use for navigation i.e. pressing the buttons at the bottom of screen. Secondly, it packages the app as a whole and _exports_ it so that it can be turned into a functioning application (don't worry about this!).

# So how do we change things?

Right, so we said earlier on we are going to focus on the front-end in this session, namely our colour-scheme. So lets change some colours in our app. Currently the background colour is the default (white), shall we change it to something else? Take a look at line 8 in App.js: this is where we define a _View_ element (which is just a box that encapsulates the screen). Within the opening statement there is the _style_ definition: this is everything after the **style={{...** keywords and bracket. Currently this line should read:

`<View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>`

Don't worry about `flex` is all about at the moment. The `justifyContent` and `alignItems` definitions are just saying that we want the contents of this View to be centrally placed.

Lets say we want the background to be red instead of white. In that case, we'd add `backgroundColor: "red"` to the end of the statement within the double curly brackets. Make sure you add a comma after the last declaration. The line should now be as follows:

`<View style={{ flex: 1, justifyContent: "center", alignItems: "center", backgroundColor: "red" }}>`

If you have the app loaded on your device and you are on the Home tab, you should see the background colour change to a bright red (you might need to press a refresh button on the drop down screen of your device).

<img src="https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/76ef17ba-90a2-44d2-8244-a5b35470c111" width="1200" height="250">

Congratulations! You have just made your first edit to an app! This is really quite an impressive milestone. Now, shall we make another? Your challenge now is to change the `backgroundColor` of the Settings screen to `"yellow"`. Can you figure out how to do it? If you get stuck, you take a look at the screenshot of my Codespace above.

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/91210c8c-796a-412e-84f8-e60d8c720b24)

If the screens of your app now look like that above image, then good job! You are well on your way to becoming a front-end developer.

# A word about colours in JavaScript

In the above example, we changed the colours of the background of two screens using named colours (red and yellow). We can change the colour of everything in our app and we have a wide range of colours to choose from. I've included a few that we can define by name in the image below:

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/c2f4ed06-dbe2-4871-8448-edfb2cc84c43)

There are over 16 million colours to chose from in JavaScript, but most of them do not have names. For most of them, we need to use a Hex code. You can generate a Hex code for any colour you want using the tool [here](https://casesandberg.github.io/react-color/). To use a Hex code to define a colour in our app, simply replace the name, for e.g. `"red"` with `"#ff0000"`.

Have a mess around try changing the colours around for the screens.

# Advanced challenges (optional)
  
If you are looking for another challenge, you could try one of the following:

- Change the colour of the text. 
- Add another screen.

See you in the next assignment!
