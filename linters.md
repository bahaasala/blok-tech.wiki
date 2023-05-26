# Linters & Formatters

## What is a Linter?

A linter is a tool to help you improve your code. But in what ways does it do that? The answer is: by analyzing your source code looking for problems.

<img src="./img/linting.png" width="100%" alt="Linter">

## Research Linters

### **Linting features**

- **Fewer production errors:** Linting tools catch code problems, reducing errors in the final product.
- **Clearer code:** Linters enforce consistent and readable code, making it easier to understand and maintain.
- **Objective code quality:** Linters provide an unbiased assessment of code quality.
- **Improved security and reliability:** Some linters consider performance and safety.
- **Better code understanding:** Linters help developers, especially inexperienced ones, grasp code quality.

### **JS linting tools**

- JSHint
- JSLint
- ESLint
- Standard JS

## Chosen Linter

<img src="./img/eslint-logo.jpg" width="50%" alt="ESLint">

ESLint analyzes your code for issues. It's integrated into popular text editors and can be included in your continuous integration process.

### Why ESLint?

I have chosen ESLint, because of the following:

- It helps easily identify and quickly find issues in the code.
- It automatically fixes many problems with its syntax-aware features.
- You can customize ESLint by writing your own rules, making it work exactly as needed for your project.

### How did i install this?

I installed eslint by running this command-line:

```js
npm install --save-dev eslint
```

### My ESLint Customization

I have customized this configuration specifically for my project. I chose to use it to effectively customize ESLint for my code.

<img src="./img/eslint.jpg" width="50%" alt="ESLint">

## What is a Formatter?

Code formatters are tools that automatically organize and structure source code. They make code easier to read and understand by ensuring consistent formatting throughout a project or team, helping maintain a unified coding style.

### **Linting Benefits**

- Automated formatting saves time.
- Reduces style discussions in code reviews.
- Saves energy and effort.

## Chosen Formatter

<img src="./img/prettier.jpg" width="50%" alt="Prettier">

I chose to use Prettier because of its extensive features and compatibility with various programming languages such as JavaScript, HTML, CSS, SCSS, and markdown files.

I installed this as an extention in my Visual Studio Code.

Write about how you implemented linters and how you researched them.

- What linters did you research and why did you chose a specific linter to install into your project?
- What formatters did you research and why did you chose a specific linter to install into your project?
- How are your linters and formatters being used? Through NPM run script? With an extension in your code editor?
- How did you configure the linters and what rules are you using?

> References:
>
> - https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
> - https://raw.githubusercontent.com/DXHeroes/knowledge-base-content/master/files/linting.png
> - https://www.atatus.com/blog/how-to-start-linting-your-javascript-code/#jshint
> - https://eslint.org
> - https://prettier.io
