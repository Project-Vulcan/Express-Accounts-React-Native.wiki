Placeholder for inputs and outputs

# The if statement

To be able to do _conditional_ processes such as what we intend to do, we must introduce the _if statement_. In the words of Seymour Skinner from the Simpsons, an _if_ statement simply means to do something if a condition is met. 

![image](https://github.com/Project-Vulcan/Express-Accounts-React-Native/assets/137906658/00b03ee1-1bbf-48f9-ade0-f05561bdd561)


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