The DOM is a browser's internal representation of a Web Page.

The Browser exposes some APIs using which we can interact with the DOM. The 2 main objects by the DOM API that we use to interact the most are `document` and `window`.

#### The Window object

The `window` object represents the window that contains the DOM document. `window` is a global object. These are the properties of the `window` element -
* `console` - We can use this to log like so - window.console.log("LOG"); OR console.log("LOG");
* `document` - This is the `document` object, key to all the DOM interactions that we perform.
* `history` - Gives access to the History API, using this we can do `history.forward()`, `history.back()` etc. etc.
* `location` - Gives access to the Location Interface, using which we can get the URL, protocol, hash etc. etc.
* `localStorage` - Reference to Web Storage API
* `sessionStorage` - Session Storage, goes away when the browser window closes.

There are some methods to the window object -
* `alert()`
* `postMessage()`
* `setInterval()/clearInterval()`
* `setTimeout()`
* `setImmediate()`
* `addEventListener()`
* `removeEventListener()`
* `requestAnimationFrame()`


#### The `document` object

The `document` object looks like this -

    Document
        --> <html> root element
        --> <head> element
            --> ...
                --> ...
                --> ...
        --> <body> element
            --> ...
                --> ...
                --> ...

These are the properties of the document object -
* `document.documentElement`
* `document.body`
* `document.head`
* `document.title`
* `document.URL`
* `document.domain`
etc. etc.

These are the methods of the document object -
* `document.getElementById()`
* `document.getElementByTagName()`
* `document.getElementByClassName()`
* `document.querySelector()`
* `document.querySelectorAll()`

The methods - `document.querySelector()` and `document.querySelectorAll()` are a part of Selectors API that were recently added. Example: 

> var special = document.querySelectorAll( "p.warning, p.note" );

Here `special` would be a `Array[Element]`.

**NOTE:** Look more into the `Selectors` for jQuery.

**NOTE:** Most of these things come from - https://flaviocopes.com/dom/

#### Editing the DOM

There are DOM apis that we can use to edit the DOM i.e. add/remove elements from the DOM like -
* `document.createElement()`
* `document.createTextNode()`
* `document.appendChild()`

Note that these methods are not just for the Document object but for every Node object, like so -
* `element.appendChild()`
* `element.removeChild(child)`
* `element.replaceChild(newChild, oldChild)` etc. etc.

#### Other helpful things

* Getting the parent - `Node.parentNode()`, `Node.parentElement()`
* Getting the children - `Node.hasChildNodes()`, `Node.childNodes`, `Node.firstElementChild`, `Node.lastElementChild`
