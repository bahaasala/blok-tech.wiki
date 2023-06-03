# Client-side Component

## Slideshow trips component

<img src="./img/pe.jpg" width="100%" alt="Progressive Enhancement Explora">

Here is an explanation of how my client-side progressive enhancement works.

I have built these components using HTML, CSS, and JavaScript, with a focus on ensuring progressive enhancement that allows all users to access them.

I am using ES6 features such as:

The let and const keywords
Arrow Functions
Here is an example of how my code looks for the trips slide-in animation:

```js
// gsap animations
const tripItems = document.querySelectorAll(".trip-item");

gsap.set(tripItems, { opacity: 0, y: 200 });

const initialDelay = 1200;

setTimeout(() => {
  tripItems.forEach((item, index) => {
    gsap.to(item, {
      opacity: 1,
      y: 0,
      duration: 0.6,
      delay: index * 0.4,
      ease: "power1.out",
    });
  });
}, initialDelay);
```

I am using SCSS in my application, and the following code adds the scroll snap style:

```scss
ul.trips-list {
  left: 0;
  width: 100%;
  display: flex;
  overflow: auto;
  flex-grow: 1;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  padding: 0;
  margin: 0;
  color: $color-white;
  overflow-y: hidden;
  min-height: 400px;
}
```

When JavaScript is not being used, the animation will not be displayed.

## Browser Support

I have tested my component in both Safari and Chrome, and it works perfectly in both browsers.

## The end result:

**Only Html**

<img src="./img/only-html.jpg" width="40%" alt="Slideshow Component only html">

**HTML and CSS**

<img src="./img/html-css.jpg" width="50%" alt="Slideshow Component html and css">

**HTML, CSS and JS**

https://github.com/bahaasala/blok-tech/assets/103375195/77b7d382-f7da-47f2-99e8-40096f7ac027

