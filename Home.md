# Welcome to the Javascript-call-methods-with-call- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-dictonary-object-and-hasOwnProperty-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-use-of-apply-/wiki)
***

Javascript has the method [_**call**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call) which allows the user to give an object temporarily a method. 
An example could look like as follows:

```javascript
function method(a,b)
{
    return alert(a + b);
}

//Receiver object
var Receiver = {};

//Custom receiver - outputs "Hello World!"
method.call(Receiver,"Hello ", "World!");

//Uses the global object as receiver - outputs "Second Hello!"
method.call(this,"Second ", "Hello!");
```

The object which gets temporarily a method(function) is also known as the receiver object. 
It receives the function call or calls the function.

Javascript has a range of inbound methods which could be overwritten, if a developer desires so by intention or accident. 
The challenge here is that the lack of knowledge, of those method names, rises the risk of overwritting them.

To counteract this, Javascript offers the method _**call**_.

Also with _**call**_, a method could call the properties of the receiver object, like the following
code example should explain: 

```javascript
function method()
{
    //"this" means "Receiver" and "Property" 
    //is the specific property name of the receiver object "Receiver"
    return this.Property;
}

var Receiver = 
{
    Property: "Hello World!"
};


//Outputs - "Hello World!"
method.call(Receiver);

```

The method _**call**_ could also be used for [higher-order functions](https://github.com/Incrementis/Javascript-higher-order-functions-/wiki). An example should be found in the file
"**call.js**". 

In that file the _**Shelf**_ object`s method _**giveAll**_ is defined as a higher-order function.

## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-call-methods-with-call-/blob/master/wiki_images/Figure1.jpg)

* By using the left mouse 🅱️utton on the objects in the shelf picture, the objects are put into the cart.

* 🅱️ utton "_TAKE ALL_" puts all the seen objects into the cart at once

* 🅱️ utton "_RESET_" deletes all objects which could be found in the cart

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.