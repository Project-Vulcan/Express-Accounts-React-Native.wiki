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

# How do we change things?