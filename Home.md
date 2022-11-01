# Collaborative Artware Wiki
**MAAD 23655 (Autumn 2022)**

In this course we'll be working together as an open source arts collective. We'll produce an online app which explores the expressive space between software as a tool and software as art. We'll learn the processes and tools that professional creative technologists use when working together to produce "software art" projects. This is an intermediate level coding course with work being predominantly written in JavaScript (server side and client side). While proficiency in JavaScript is not required, it's recommended that students have a background in basic programming concepts (data types, variables, functions, conditions, loops, etc) as this course will build on those to introduce more intermediate level concepts and programming paradigms.

On this Wiki you'll find a collection of class notes, references and documentation. This will be updated throughout the quarter.

- [class syllabus](https://netart.rocks/uchicago/artware/syllabus.pdf) + [prerequisites](prerequisites) + [required materials](class-materials)
- [A Brief Introduction to Artware (Software Art)](artware)
---
## process / workflow
- [Setting up your local project](project-setup)
- [Running a Local Web Server](web-servers)
- ["feature branch" workflow](feature-branch-workflow)
---
## misc dev notes
- [coding-style](coding-style.md)
- [datasets](datasets)
- [The Myth of Writing Code from "Scratch"](js-libraries)
---
## video tutorials

### [the DOM API](https://www.youtube.com/watch?v=2hAc4xiiMwI) (front-end)

The DOM (document object model) API is the most fundamental browser API, it's how we manipulate our page's HTML/CSS through JavaScript and forms the foundation of any web application.

- [setting up the repo](https://youtu.be/2hAc4xiiMwI?t=200)
- [the document object](https://youtu.be/2hAc4xiiMwI?t=724)
- [referencing HTML elements](https://youtu.be/2hAc4xiiMwI?t=1312)
- [changing/mutating HTML elements](https://youtu.be/2hAc4xiiMwI?t=1895)
- [changing/mutating CSS (style) of an HTML element](https://youtu.be/2hAc4xiiMwI?t=2504)
- [random style/color function](https://youtu.be/2hAc4xiiMwI?t=2884) (an example)

### [DOM Events](https://www.youtube.com/watch?v=xdvlxUK3ZwI) (front-end)

"event-driven programming is a programming paradigm in which the flow of the program is determined by events such as user actions, sensor outputs, or message passing from other programs or threads", the DOM provides us with an API for doing just that in the browser.

- [script tags](https://youtu.be/xdvlxUK3ZwI?t=174) (code structure/patterns)
- [Event Based Programming](https://youtu.be/xdvlxUK3ZwI?t=320) (programming paradigms)
- [creating mouse Event Listeners](https://youtu.be/xdvlxUK3ZwI?t=504)
- [callback function syntax](https://youtu.be/xdvlxUK3ZwI?t=960) (code structure/patterns)
- [event objects](https://youtu.be/xdvlxUK3ZwI?t=1424)
- [creating keyboard Event Listeners](https://youtu.be/xdvlxUK3ZwI?t=1695)
- [modular callback functions](https://youtu.be/xdvlxUK3ZwI?t=2181) (code structure/patterns)
- [creating new HTML elements w/the DOM API](https://youtu.be/xdvlxUK3ZwI?t=2369)
- [Interface Painter](https://youtu.be/xdvlxUK3ZwI?t=2770) (an example)

### [the Fetch API](https://www.youtube.com/watch?v=MbbGJAGLSU0) (front-end)
*intro to AJAX (Asynchronous JavaScript)*

When we visit a website our browser makes an HTTP request for that HTML as well as an subsequent HTTP requests for loading any assets (fonts, images, videos, etc). The difference between a web "page" and a web "app" is the ability to dynamically change the content of our site through user interaction and other events, which often requires the ability to make our own HTTP requests.

- [synchronous vs asynchronous](https://youtu.be/MbbGJAGLSU0?t=45) (code structure/patterns)
- [AJAX: when web pages became web apps](https://youtu.be/MbbGJAGLSU0?t=160)
- [XMLHttpRequest API](https://youtu.be/MbbGJAGLSU0?t=526)
- [running a local server](https://youtu.be/MbbGJAGLSU0?t=863)
- [Fetch API](https://youtu.be/MbbGJAGLSU0?t=1377)

### [the Fetch API](https://www.youtube.com/watch?v=8CeyA1qpPmw) (front-end)
*accessing 3rd Party REST APIs*

The most common use case of the Fetch API is making HTTP requests to servers on the Internet running "REST APIs", which enable us to integrate third party data or services into our own web applications. You can find the [finished example](https://github.com/net-art-uchicago/web-app-demos/tree/fetch) from this tutorial on the class GitHub

- [Fetch API](https://youtu.be/8CeyA1qpPmw?t=70)(review + more "types")
- [JSON](https://youtu.be/8CeyA1qpPmw?t=388)
- [third party REST APIs](https://youtu.be/8CeyA1qpPmw?t=862)
- [API Keys](https://youtu.be/8CeyA1qpPmw?t=1720)
- [Dogs && Forecasts](https://youtu.be/8CeyA1qpPmw?t=2065) (an example)
- [adding a new branch to my repo](https://youtu.be/8CeyA1qpPmw?t=2832)

### [custom server](https://www.youtube.com/watch?v=O4g39i_yqyw) (back-end)

In this tutorial we'll learn how to create our own custom server from scratch using [nodejs](https://nodejs.org/en/), as well as learn how to import JS modules (libraries and frameworks) from [npm](https://www.npmjs.com/) before learning how to create a server with [express.js](https://expressjs.com/), the most popular framework for creating servers in JavaScript today.

- [writing a server from scratch](https://youtu.be/O4g39i_yqyw?t=460)(in node.js)
- [downloading 3rd party node.js libraries](https://youtu.be/O4g39i_yqyw?t=1519) (aka "modules")
- [package.json](https://youtu.be/O4g39i_yqyw?t=1885) (code structure/patterns)
- [using Express.js framework/module](https://youtu.be/O4g39i_yqyw?t=2586)
- [updating my repo](https://youtu.be/O4g39i_yqyw?t=3225)

### [anonymity](https://www.youtube.com/watch?v=ArsT7NFejUc) (back-end)
*online surveillance (part I)*

We hear a lot about online "privacy" in our present age of social media, big data and surveillance capitalism. Things like "cookies", "IP Addresses" and "location data" are often discussed in conversations about "online tracking" but we rarely ever understanding exactly what any of that means at the level of code. In this tutorial we'll exactly how all that works.

- [Cookies](https://youtu.be/ArsT7NFejUc?t=161)
- [IP Addresses && location data](https://youtu.be/ArsT7NFejUc?t=696)
- [making HTTP requests from the server](https://youtu.be/ArsT7NFejUc?t=1075)
- [Proxy Servers (VPNs, TOR, etc)](https://youtu.be/ArsT7NFejUc?t=1850)

### [tracking](https://www.youtube.com/watch?v=tUvgXjdNIBM) (back-end)
*online surveillance (part II) / custom REST API (part I)*

In this tutorial we'll build on some of the concepts we learned in the last one to explore one of the more contemporary methods used to track users online. We'll also start learning some of the concepts necessary for creating our own custom REST APIs which we will build on in the next tutorial.

- [POST-ing data to our server (custom REST API)](https://youtu.be/tUvgXjdNIBM?t=589)
- [creating the fingerprint (hashing the data)](https://youtu.be/tUvgXjdNIBM?t=1292)
- [storing data on our server](https://youtu.be/tUvgXjdNIBM?t=1750)
- [how to prevent browser fingerprinting](https://youtu.be/tUvgXjdNIBM?t=2861)

### [custom REST API](https://www.youtube.com/watch?v=1cbx10Qw7nM) (back-end)
*custom REST API (part II)*

In this tutorial we'll build on some of the concepts covered in the last tutorial where we started discussing how to create our own custom REST APIs. This enables our client side code to send and receive data to/from our server, where we can store that data.

- [modularizing our REST API code](https://youtu.be/1cbx10Qw7nM?t=236) (code structure/patterns)
- [serving all our static files](https://youtu.be/1cbx10Qw7nM?t=1198) (HTML, CSS, images, etc)
- [creating another REST API endpoint](https://youtu.be/1cbx10Qw7nM?t=1377)
