When working on a shared code base with other developers, it's important to agree on a shared **code style**. As defined on wikipedia, a *"programming style, also known as code style, is a set of rules or guidelines used when writing the source code for a computer program. It is often claimed that following a particular programming style will help programmers read and understand source code conforming to the style, and help to avoid introducing errors."* ([wikipeida](https://en.wikipedia.org/wiki/Programming_style)) There are lots of opinions on the Internet regarding what the *best* JavaScript coding style is ([this article](https://codeburst.io/5-javascript-style-guides-including-airbnb-github-google-88cbc6b2b7aa) covers some of the more popular styles if you're curious). We'll be using the [StandardJS](https://standardjs.com/) coding style.

You can reference the most common [rules of this style here](https://standardjs.com/rules.html) but the easiest way to get acquainted with it is to install a [StandardJS plugin](https://standardjs.com/#are-there-text-editor-plugins) for your preferred editor. These plugins will insert red-marks in your code when there's a syntax error as well as whenever you're not conforming to the style. Here's how to install the plugin...

##### installing StandardJS in Atom

- Open the Atom preferences by using the shortcut (Command+Comma on Mac, or Ctrl+Comma on Windows/Linux) or by navigating to it in the menu (Atom > Preferences on Mac, or Edit > Preferences on Windows/Linux) and choose the "Install" tab on the left.
- Then search for "linter-js-standard" (by ricardofbarros) and Install it (you may need to restart Atom to see it take effect)

##### installing StandardJS in VSCode

- Click on the Extensions icon in the left tool bar (the icon which looks like a bunch of squares)
- Then search for "StandardJS" (by Standard) and install it.
- *if* we choose to all use the same editor (VSCode) we can install StandardJS as a local dependency by running `npm install standard`, but to avoid git conflicts it's best that only 1 of us does this and the rest of the class pull those changes. (you may need to restart VSCode to see it take effect). Alternatively...
- ...you can install `standard` globally on your system, `sudo npm install standard -g` (you'll need to enter your system password to run this with 'sudo'), and then you'll also need to...
- ...go to the Extension's settings (by clicking it's gear icon) and check the checkbox next to "Standard: Enable Globally". (you may need to restart VSCode to see it take effect)
