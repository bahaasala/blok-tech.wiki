# API's

**APIs, or Application Programming Interfaces,** are like bridges that allow different software applications to talk to each other. They define how programs can ask for information or do certain things in a standardized way. APIs make it easier for developers to connect their apps to other services or use features from existing software without starting from scratch. They act as messengers, helping apps work together smoothly.

## Intersection Observer - Web API

The Intersection Observer API is a tool that helps web developers track when an element on a webpage becomes visible or hidden as you scroll or interact with the page. It's useful for things like lazy-loading images, creating infinite scrolling websites, and measuring ad visibility. It makes it easier to decide when to show or hide elements or trigger animations based on what the user can see on the screen.

At the time of writing, this API is available in all major browsers, as you can see in the table below:

<img src="./img/intersection-observer.jpg" width="100%" alt="Intersection Observer">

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

The Window web API represents the browser window that contains a web page. It provides access to the document loaded in that window and serves as a global object for JavaScript code running in the window.

The window onload event is triggered when the entire webpage, including all its components like stylesheets, scripts, images, and iframes, has finished loading. It indicates that the page is fully rendered and ready for interaction. In simpler terms, the window load event tells us when everything on the webpage has loaded and is ready to be used.

At the time of writing, this API is available in all major browsers, as you can see in the table below:

<img src="./img/window-load.jpg" width="100%" alt="Window load">

### Why?

Using the window onload event allows you to display a loading screen until the entire webpage is fully loaded. This ensures a smoother user experience by showing the page only when it's ready for interaction.

### How does it work?

When the window onload event occurs, a loading screen with an animation will be displayed. The loading screen will remain visible for an additional 2 seconds after the page has finished loading to showcase the animation.

https://github.com/bahaasala/blok-tech/assets/103375195/c91a843a-1c34-4deb-821e-216c2549ac10

<img src="./img/window-onload-sketch.jpg" width="75%" alt="Window load sketch">

This is how my code looks like. I made use of arrow functions and ES6:

```js
// Loading animation - Window: load event
window.addEventListener("load", () => {
  const loadingElement = document.querySelector(".loading");
  const main = document.querySelector("main");

  setTimeout(() => {
    loadingElement.style.display = "none";
    main.style.display = "block";
  }, 500);
});
```

## Unsplash API - Third party

Unsplash offers a library of photos contributed by a global community of photographers, making it a go-to source for finding stunning visuals.

<img src="./img/unsplash.jpg" width="100%" alt="Unsplash">

## Unsplash API

The Unsplash API is a handy tool that lets developers easily access a vast collection of high-quality, free-to-use images for their applications or websites. It allows developers to search for specific photos, retrieve images based on keywords, and even upload their own pictures to the Unsplash platform. It's a great resource for adding visually appealing content to projects without worrying about licensing restrictions.

<img src="./img/unsplash-api.jpg" width="100%" alt="Unsplash API">

## Why?

In my travel web application, instead of manually searching and storing professional photos for various trips, I found it beneficial to utilize the Unsplash API. By integrating this API, I can easily access a wide range of high-quality images taken by photographers. This not only saves time but also enhances the user experience by showcasing stunning visuals throughout the app.

## How does it work?

I signed up for the Unsplash API and created a project. Then, I received an API key which I added to my environment file. In my JavaScript file, I used this key to make requests. In the server.js file, specifically in the homepage route, I wrote a function that searches for trips in the database and sends a request to Unsplash to get data.

In my code, I chose to get regular image URLs instead of very high-quality ones to improve performance. I also extracted alt text from the image descriptions to make them accessible.

This is how my unsplash.js file looks like:

```js
require("dotenv").config();

const accessKey = process.env.ACCESS_KEY_UNSPLASH;

const searchPhotos = async (query, orderBy) => {
  try {
    const response = await fetch(
      `https://api.unsplash.com/search/photos?query=${query}&per_page=5`,
      {
        headers: {
          Authorization: `Client-ID ${accessKey}`,
        },
      }
    );

    const data = await response.json();

    const photos = data.results.map((photo) => ({
      url: photo.urls.regular,
      alt: photo.description,
    }));

    return photos;
  } catch (error) {
    console.error("Error:", error);
    return [];
  }
};

module.exports = {
  searchPhotos: searchPhotos,
};
```

And this is the code where i make the requests with in server.js:

```js
const updatedTrips = await Promise.all(
  trips.map(async (trip) => {
    const photos = await unsplash.searchPhotos(trip.destination);
    trip.images = photos.map((photo) => {
      return {
        url: photo.url,
        alt: photo.alt,
      };
    });
    await db.collection("trips").updateOne({ _id: trip._id }, { $set: trip });
    return trip;
  })
);
```

### Fallback

I'm getting 5 url's per request and i store these in the database for fallback if the requests are finished.

```js
await db.collection("trips").updateOne({ _id: trip._id }, { $set: trip });
```

> Url's in database
> <img src="./img/fallback.jpg" width="100%" alt="fallback">

> References:
>
> - https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API
> - https://developer.mozilla.org/en-US/docs/Web/API/Window/load_event
> - https://caniuse.com/?search=intersection%20observer
> - https://caniuse.com/?search=window%20api%20load%20event
> - https://unsplash.com/developers
