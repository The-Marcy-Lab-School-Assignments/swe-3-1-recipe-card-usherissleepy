# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**The <head> section contains information about the webpage that is not usually shown directly on the page. This includes things like the title, links to CSS files, metadata, and scripts. The <body> section contains the actual visible content users see, such as headings, paragraphs, images, links, buttons, and forms.**

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Semantic elements like <header>, <main>, and <footer> make the structure of a webpage clearer because their names describe their purpose. They help developers read the code more easily and also help screen readers and search engines understand the page. Using only <div> tags works visually, but it does not give meaning to different sections of the page.**

## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:

1. One that makes ALL list items have a `yellow` background
2. One that makes only the vegetables have `green` text color
3. One that makes only the Mango `bold`

**Your Answer:**

```css
li {
  background-color: yellow;
}
.vegetable {
  color: green;
}
#favorite {
  font-weight: bold;
}
```

## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**The CSS box model describes the space around every HTML element. The content is the actual text, image, or element inside the box. Padding is the space between the content and the border, the border surrounds the padding and content, and the margin is the space outside the border that separates the element from other elements.**

## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**box-sizing: border-box makes an element’s width and height include the content, padding, and border together. This solves the problem where adding padding or a border makes an element larger than expected. We include it in a CSS reset because it makes sizing elements easier and more predictable across the whole page.**

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**display: block makes an element start on a new line and take up the full width available, like a <div> or <p>. display: inline keeps an element on the same line and only takes up as much space as its content, like a <span>. display: inline-block stays on the same line like inline, but still lets you set width, height, padding, and margin, so it is useful for things like buttons or navigation links.**
