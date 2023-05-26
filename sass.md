# Sass

## What is Sass?

Sass, short for "Syntactically Awesome Style Sheets," is an extension of CSS that offers additional features like variables, nested rules, and inline imports. It makes CSS more powerful and helps in organizing stylesheets effectively, allowing for faster creation of styles.

<img src="./img/sass.jpg" width="50%" alt="Linter">

## How did i install and configure this?

To install Sass, I ran the command:

```js
npm i sass
```

After that, I created a folder structure to store the compiled CSS files and an index.scss file.

I added the following code to the "scripts" in my package.json file:

```js
"scripts": {
    "build": "npx sass scss/index.scss public/styles/index.css",
    "watch": "npx sass --watch scss/index.scss:public/  styles/index.css"
  },
```

So when i run the following code:

```js
npm run watch
```

Whenever I make changes to the index.scss file, the CSS files will be automatically recompiled.

I followed a step-by-step article for this setup. You can find the link to the article below.

> Referencess:
>
> - https://sass-lang.com
> - https://medium.com/@jeffreyneuberger/add-sass-scss-to-a-node-js-project-9cdc623b9cea
