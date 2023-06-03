# API's

**APIs, or Application Programming Interfaces,** are like bridges that allow different software applications to talk to each other. They define how programs can ask for information or do certain things in a standardized way. APIs make it easier for developers to connect their apps to other services or use features from existing software without starting from scratch. They act as messengers, helping apps work together smoothly.

## Intersection Observer - Web API

The Intersection Observer API is a tool that helps web developers track when an element on a webpage becomes visible or hidden as you scroll or interact with the page. It's useful for things like lazy-loading images, creating infinite scrolling websites, and measuring ad visibility. It makes it easier to decide when to show or hide elements or trigger animations based on what the user can see on the screen.

At the time of writing, this API is available in all major browsers, as you can see in the table below:

<img src="./img/intersection-observer.jpg" width="100%" alt="Progressive Enhancement Explora">

### Why?

The Intersection Observer API is great for your web application because it helps improve performance and user experience. With this API, you can load images or content when they are about to be seen, reducing page load times. It also lets you create infinite scrolling. Overall, it makes your website faster and more user-friendly.

### How does it work?

The elements and the book button are displayed when they are within the visible area of the viewport.

https://github.com/bahaasala/blok-tech/assets/103375195/8d73652c-f27d-4ea9-a62f-278342636554

This is how my code looks like. I made use of arrow functions and ES6:

```js
// Intersection observer
const options = {
  rootMargin: "0px 0px -50px 0px",
  threshold: 0,
};

const slideInLeftElements = document.querySelectorAll(".slide-in-left");
const slideInTopElements = document.querySelectorAll(".slide-in-top");
const delay = 500;

const callback = (entries, observer) => {
  entries.forEach((entry, index) => {
    if (entry.isIntersecting) {
      setTimeout(() => {
        entry.target.classList.add("in-view");
      }, index * delay);
      observer.unobserve(entry.target);
    }
  });
};

const observer = new IntersectionObserver(callback, options);
slideInLeftElements.forEach((element) => observer.observe(element));
slideInTopElements.forEach((element) => observer.observe(element));
```

## Window (onload) - Web API

research:
choice:
how does it work?

## Unsplash API - Third party

Why this:
exactly data that i need?
how does it work?

> References:
>
> - https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API
> - https://developer.mozilla.org/en-US/docs/Web/API/Window/load_event
> - https://caniuse.com/?search=intersection%20observer
