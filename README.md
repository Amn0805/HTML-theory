# Theoretical Q&A

# Table of Contents

* [Q1. What is HTML and what is the difference between HTML and HTML5?](#q1-what-is-html-and-what-is-the-difference-between-html-and-html5)

* [Q2. What are semantic HTML tags? Why are they important in web development?](#q2-what-are-semantic-html-tags-why-are-they-important-in-web-development)

* [Q3. Explain the difference between block-level elements and inline elements.](#q3-explain-the-difference-between-block-level-elements-and-inline-elements)

* [Q4. What is the difference between `<div>` and `<span>` tags?](#q4-what-is-the-difference-between-div-and-span-tags)

* [Q5. What is the purpose of the DOCTYPE declaration in HTML?](#q5-what-is-the-purpose-of-the-doctype-declaration-in-html)

* [Q6. What is the difference between id and class attributes?](#q6-what-is-the-difference-between-id-and-class-attributes)

* [Q7. How do you create a form in HTML? Which input types are commonly used?](#q7-how-do-you-create-a-form-in-html-which-input-types-are-commonly-used)

* [Q8. What are meta tags in HTML and why are they used?](#q8-what-are-meta-tags-in-html-and-why-are-they-used)

* [Q9. Explain the purpose of the alt attribute in the `<img>` tag.](#q9-explain-the-purpose-of-the-alt-attribute-in-the-img-tag)

* [Q10. How do you make an image clickable in HTML?](#q10-how-do-you-make-an-image-clickable-in-html)

* [Q11. What is the difference between JPG, PNG, SVG, and WebP image formats in web development?](#q11-what-is-the-difference-between-jpg-png-svg-and-webp-image-formats-in-web-development)

* [Q12. What are semantic tags introduced in HTML5 such as `<header>`, `<footer>`, `<section>`, and `<article>`?](#q12-what-are-semantic-tags-introduced-in-html5-such-as-header-footer-section-and-article)


* [Q13. How do you embed audio and video in HTML5?](#q13-how-do-you-embed-audio-and-video-in-html5)

* [Q14. What is the difference between relative paths and absolute paths in HTML?](#q14-what-is-the-difference-between-relative-paths-and-absolute-paths-in-html)

* [Q15. What is the purpose of the viewport meta tag in responsive web design?](#q15-what-is-the-purpose-of-the-viewport-meta-tag-in-responsive-web-design)

 [Q16. How can you improve SEO using HTML?](#q16-how-can-you-improve-seo-using-html)

 * [Q17. What is the difference between `<strong>` vs `<b>` and `<em>` vs `<i>` tags?](#q17-what-is-the-difference-between-strong-vs-b-and-em-vs-i-tags)

 * [Q18. What are accessibility best practices in HTML?](#q18-what-are-accessibility-best-practices-in-html)

* [Q19. What are data attributes in HTML (`data-*`)? Where are they used?](#q19-what-are-data-attributes-in-html-data--where-are-they-used)

* [Q20. What is the difference between `<script>`, async, and defer in HTML?](#q20-what-is-the-difference-between-script-async-and-defer-in-html)


## Q1. What is HTML and what is the difference between HTML and HTML5?

### What is HTML?

**HTML (HyperText Markup Language)** is the standard markup language used to create web pages. It provides the basic structure of a website using elements called tags.

### Meaning of HTML

* **HyperText** → Text or documents that contain links to other pages or documents.
* **Markup** → Content enclosed inside tags.
* **Language** → A set of syntax and rules used to structure webpages.

### HTML is used to:

* Create headings and paragraphs
* Add images and links
* Build forms and tables
* Structure webpage content

---

## Difference Between HTML and HTML5

| HTML                             | HTML5                                                             |
| -------------------------------- | ----------------------------------------------------------------- |
| Older version of HTML            | Latest version of HTML                                            |
| Limited multimedia support       | Supports audio and video directly                                 |
| Uses external plugins like Flash | No need for external plugins                                      |
| Less semantic elements           | Introduced semantic tags like `<header>`, `<footer>`, `<section>` |
| No built-in local storage        | Supports local storage and offline features                       |
| Basic form controls              | Advanced form input types added                                   |

---

## Example

```html
<!DOCTYPE html>
<html>
<head>
  <title>My Website</title>
</head>

<body>

  <h1>Welcome</h1>

  <p>This is a webpage.</p>

</body>
</html>
```

## Q2. What are Semantic HTML Tags? Why are they Important in Web Development?

### Meaning of Semantic

**Semantic** means relating to meaning in language or logic.

In HTML, semantic elements clearly describe their purpose and meaning to both the browser and the developer.

---

## Semantic Elements

A semantic element clearly defines the type of content it contains.

### Examples of Semantic Tags

* **`<header>`** → Contains header information such as logo, title, and navigation links.

* **`<section>`** → Represents a thematic grouping of related content, usually with its own heading.

* **`<article>`** → Used for independent and self-contained content like blog posts or news articles.

* **`<aside>`** → Defines content placed beside the main content, such as sidebars or advertisements.

* **`<footer>`** → Found at the bottom of a webpage or section and usually contains copyright information, contact details, or links.

---

## Importance of Semantic Tags

* Improve website structure and readability
* Help search engines understand webpage content (SEO)
* Improve accessibility for screen readers and users
* Make code easier to maintain and understand
* Create cleaner and more organized webpages

Semantic HTML helps developers build structured, meaningful, and user-friendly websites.

---

## Example

```html id="xhg6o4"
<header>
    <h1>My Website</h1>
</header>
<section> 
    <p>This is a section.</p> 
</section> 
<footer> 
    <p>Copyright 2026</p>
</footer>
```

## Q3. Explain the difference between block-level elements and inline elements.

### Block-Level Elements

* Start on a new line
* May contain inline or other block elements
* Take full width

Examples:
`<div>`, `<p>`, `<h1>`

### Inline Elements

* Stay in the same line
* May only contain other inline elements
* Take only needed width

Examples:
`<span>`, `<a>`, `<strong>`

### Example

```html
<p>This is a block element.</p>

<span>This is inline.</span>
<span>Another inline element.</span>
```

---

## Q4. What is the difference between `<div>` and `<span>` tags?

| `<div>`                  | `<span>`                    |
| ------------------------ | --------------------------- |
| Block-level element      | Inline element              |
| Takes full width         | Takes only required width   |
| Used for larger sections | Used for small text styling |

### Example

```html
<div>
  <h2>Block Element</h2>
</div>

<p>This is <span style="color:red;">important</span> text.</p>
```

---

## Q5. What is the purpose of the DOCTYPE declaration in HTML?

The `<!DOCTYPE html>` declaration tells the browser that the document uses HTML5. It helps browsers display the webpage correctly.

### Example

```html
<!DOCTYPE html>
```

---

## Q6. What is the difference between id and class attributes?

| id                                      | class                            |
| --------------------------------------- | -------------------------------- |
| Unique for one element                  | Can be used on multiple elements |
| Used for specific styling or JavaScript | Used for grouping elements       |
| Syntax: `id="name"`                     | Syntax: `class="name"`           |
| Represented with `#` in CSS             | Represented with `.` in CSS      |

### Example

```html id="sf2msk"
<h1 id="title">Welcome</h1>

<p class="text">Paragraph One</p>
<p class="text">Paragraph Two</p>
```
---

## Q7. How do you create a form in HTML? Which input types are commonly used?

Forms are created using the `<form>` tag to collect user data.The user input is most often sent to a server for processing.

### Common Input Types

* text
* email
* password
* number
* radio
* checkbox
* submit

### Example

```html
<form>
  <input type="text" placeholder="Enter Name">
  <input type="email" placeholder="Enter Email">
  <input type="password" placeholder="Password">
  <input type="submit">
</form>
```

---

## Q8. What are meta tags in HTML and why are they used?

The **<meta>** tag defines metadata about an HTML document. Metadata is data (information) about data.

**<meta>** tags always go inside the **<head>** element, and are typically used to specify character set, page description, keywords, author of the document, and viewport settings.

Meta tags provide information about the webpage to browsers and search engines.

### Uses

* Character encoding
* SEO
* Responsive design
* Page description

### Example

```html
<meta charset="UTF-8">
<meta name="description" content="HTML Tutorial">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## Q9. Explain the purpose of the alt attribute in the `<img>` tag.

The `alt` attribute provides alternative text for an image if the image cannot load. It also improves accessibility and SEO.

### Example

```html
<img src="cat.jpg" alt="Cute white cat">
```

---

## Q10. How do you make an image clickable in HTML?

We can make an image clickable by placing it inside an `<a>` tag.

### Example

```html
<a href="https://example.com">
  <img src="image.jpg" alt="Example Image">
</a>
```

---

## Q11. What is the difference between JPG, PNG, SVG, and WebP image formats in web development?

| Format | Features                                       |
| ------ | ---------------------------------------------- |
| JPG    | Small size, good for photos                    |
| PNG    | Supports transparency                          |
| SVG    | Vector format, scalable without quality loss   |
| WebP   | Modern format with high quality and small size |

---

## Q12. What are semantic tags introduced in HTML5 such as `<header>`, `<footer>`, `<section>`, and `<article>`?

These tags define different parts of a webpage.

* `<header>` → Top section of page
* `<footer>` → Bottom section
* `<section>` → Groups related content
* `<article>` → Independent content

### Example

```html
<header>
  <h1>News Website</h1>
</header>

<article>
  <h2>Breaking News</h2>
  <p>News content here.</p>
</article>

<footer>
  <p>Footer content</p>
</footer>
```

---

## Q13. How do you embed audio and video in HTML5?

HTML5 provides `<audio>` and `<video>` tags.

### Example

```html
<audio controls>
  <source src="music.mp3" type="audio/mpeg">
</audio>

<video controls width="400">
  <source src="movie.mp4" type="video/mp4">
</video>
```

---

## Q14. What is the difference between relative paths and absolute paths in HTML?

| Relative Path            | Absolute Path          |
| ------------------------ | ---------------------- |
| Uses local file location | Uses full website URL  |
| Shorter and flexible     | Fixed complete address |

### Example

```html
<!-- Relative -->
<img src="images/photo.jpg">

<!-- Absolute -->
<img src="https://example.com/photo.jpg">
```

---

## Q15. What is the purpose of the viewport meta tag in responsive web design?

The viewport meta tag makes webpages responsive on different screen sizes.

### Example

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## Q16. How can you improve SEO using HTML?

### SEO Best Practices

* Use semantic tags
* Add proper headings
* Use alt text for images
* Write meaningful titles and meta descriptions
* Use clean URLs

### Example

```html
<title>Learn HTML Basics</title>

<meta name="description" content="Complete HTML tutorial for beginners">
```

---

## Q17. What is the difference between `<strong>` vs `<b>` and `<em>` vs `<i>` tags?

| Tag        | Purpose                  |
| ---------- | ------------------------ |
| `<strong>` | Indicates important text |
| `<b>`      | Makes text bold only     |
| `<em>`     | Adds emphasis            |
| `<i>`      | Makes text italic only   |

### Example

```html
<strong>Important Text</strong>

<b>Bold Text</b>

<em>Emphasized Text</em>

<i>Italic Text</i>
```

## Q18. What are accessibility best practices in HTML?

Accessibility helps all users, including people with disabilities.

### Best Practices

* Use semantic HTML
* Add alt text to images
* Use labels in forms
* Maintain proper heading order
* Ensure keyboard navigation support

### Example

```html
<label for="email">Email:</label>
<input type="email" id="email">
```

---

## Q19. What are data attributes in HTML (`data-*`)? Where are they used?

Data attributes store custom information inside HTML elements.

The data-* attribute consist of two parts:

* The attribute name should not contain any uppercase letters, and must be at least one character long after the prefix "data-"
* The attribute value can be any string

### Uses

* Store extra data
* Used with JavaScript
* Helpful in dynamic websites

### Example

```html
<button data-user="amna">Click Me</button>
```

---

## Q20. What is the difference between `<script>`, async, and defer in HTML?

| Type              | Behavior                                               |
| ----------------- | ------------------------------------------------------ |
| Normal `<script>` | Stops HTML parsing until script loads                  |
| async             | Loads script independently                             |
| defer             | Loads script in background and runs after HTML parsing |

### Example

```html
<script src="app.js"></script>

<script async src="app.js"></script>

<script defer src="app.js"></script>
```

---