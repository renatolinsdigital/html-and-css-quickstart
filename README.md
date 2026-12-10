# HTML and CSS quickstart
*Essential notes by Renato Lins*

HTML and CSS are the two core languages of every website you have ever visited. __HTML__ (HyperText Markup Language) describes what is on a page: headings, paragraphs, images, links, forms. __CSS__ (Cascading Style Sheets) describes how it looks: colors, fonts, spacing, layout, animations. The web itself was created by Tim Berners-Lee at CERN around 1989-1991, and the idea of styling pages with a separate language, proposed by Håkon Wium Lie in 1994, became CSS.

This tutorial is written for __complete beginners in programming__. You don't need to know any other language first. We start with how the web and the browser work, then learn HTML from scratch, then CSS (including the box model, Flexbox, CSS Grid and a bit of animation), and finally put everything together by building a simple landing page. __No JavaScript is used anywhere in this tutorial.__

__HTML and CSS are not "programming languages" in the strict sense:__ HTML is a *markup language* and CSS is a *style sheet language*. They don't have the loops, conditions and functions you will meet in languages such as JavaScript. That is good news for you: they are easier to start with, you see the result of every change immediately in the browser, and almost everything you learn here is still used by every modern framework.

```mermaid
timeline TD
    title Key moments in the history of HTML and CSS
    1989 : Tim Berners-Lee proposes the World Wide Web at CERN
    1991 : The first website goes online and HTML is first described
    1994 : W3C is founded
         : Håkon Wium Lie proposes CSS
    1996 : CSS1 becomes a W3C Recommendation
    2014 : HTML5 becomes a W3C Recommendation
    2017 : CSS Grid ships in all major browsers
    2023 : Container queries and the has selector reach all major browsers
```

## Table of Contents

- [1. Considerations: Why to learn HTML and CSS](#1-considerations-why-to-learn-html-and-css)
- [2. Setting up and creating your first page](#2-setting-up-and-creating-your-first-page)
- [3. How the web works](#3-how-the-web-works)
- [4. Inside the browser: its main parts](#4-inside-the-browser-its-main-parts)
- [5. From HTML text to pixels: how a page is rendered](#5-from-html-text-to-pixels-how-a-page-is-rendered)
- [6. Browser DevTools: your best friend](#6-browser-devtools-your-best-friend)
- [7. HTML basics I - Elements, tags and attributes](#7-html-basics-i---elements-tags-and-attributes)
- [8. HTML basics II - The structure of an HTML document](#8-html-basics-ii---the-structure-of-an-html-document)
- [9. HTML basics III - Text content](#9-html-basics-iii---text-content)
- [10. HTML basics IV - Links, paths and images](#10-html-basics-iv---links-paths-and-images)
- [11. HTML basics V - Semantic HTML and page layout elements](#11-html-basics-v---semantic-html-and-page-layout-elements)
- [12. HTML basics VI - Tables, forms and interactive elements](#12-html-basics-vi---tables-forms-and-interactive-elements)
- [13. Attributes you will use everywhere: id, class and friends (+ HTML best practices)](#13-attributes-you-will-use-everywhere-id-class-and-friends--html-best-practices)
- [14. Introducing CSS: syntax and how to add it to a page](#14-introducing-css-syntax-and-how-to-add-it-to-a-page)
- [15. CSS selectors](#15-css-selectors)
- [16. The cascade, specificity and inheritance](#16-the-cascade-specificity-and-inheritance)
- [17. Colors and units](#17-colors-and-units)
- [18. Typography and lists](#18-typography-and-lists)
- [19. Backgrounds, borders and shadows](#19-backgrounds-borders-and-shadows)
- [20. The box model](#20-the-box-model)
- [21. Normal flow, display and positioning](#21-normal-flow-display-and-positioning)
- [22. Flexbox](#22-flexbox)
- [23. CSS Grid](#23-css-grid)
- [24. Responsive design and media queries](#24-responsive-design-and-media-queries)
- [25. Transitions, transforms and animations](#25-transitions-transforms-and-animations)
- [26. Custom properties and organizing your CSS](#26-custom-properties-and-organizing-your-css)
- [27. Project: building a landing page (no JavaScript)](#27-project-building-a-landing-page-no-javascript)
- [Proposed exercises and answers](#proposed-exercises-and-answers)
- [BONUS - Tools, publishing and next steps](#bonus---tools-publishing-and-next-steps)

---

### 1. Considerations: Why to learn HTML and CSS

__The foundation of the web:__ Every web page, from a personal blog to a giant online store, is built with HTML and CSS. Frameworks such as React, Vue or Angular, and tools such as WordPress, all end up producing HTML and CSS for the browser. If you understand these two languages, you understand what is really happening underneath.

__A gentle first step into coding:__ You write text, save a file, refresh the browser, and see the result. There is no installation, no compiler and no complicated setup. This quick feedback loop makes it a great way to build confidence.

__Creative and practical at the same time:__ With HTML and CSS you can build personal pages, portfolios, landing pages, newsletters, documentation and the visual layer of full applications.

__Free tools and a huge community:__ All you need is a text editor and a browser, both free and already (or easily) available on your computer. There are excellent free references, such as __MDN Web Docs__ (developer.mozilla.org), which you should bookmark right now.

__A career foundation:__ Front-end development, web design, UX/UI design, email design, and even roles such as technical writing and marketing often require solid HTML and CSS.

__Accessibility matters:__ Well-written HTML is what lets screen readers, keyboard users, search engines and translation tools understand your page. Learning it properly means building websites that work for everyone.

A web page is usually described as three layers that work together. A common analogy is a house:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    PAGE["A web page"] --> HTML["HTML - the structure<br/>Walls, doors and rooms<br/>What is on the page?"]
    PAGE --> CSS["CSS - the presentation<br/>Paint, furniture and decoration<br/>How does it look?"]
    PAGE -.-> JS["JavaScript - the behavior<br/>Electricity and plumbing<br/>What does it do?<br/>(not covered here)"]
```

Ps. If you don't want to set anything up yet, you can try the examples of this tutorial in an online playground such as __jsfiddle.net__ or __codepen.io__: type HTML in the HTML box, CSS in the CSS box, and the result appears next to it. Section 2 shows how to work with real files on your own computer, which is what you will do for real projects.

---

### 2. Setting up and creating your first page

You only need two tools:

__A web browser:__ Google Chrome, Microsoft Edge, Firefox or Safari are all fine. This tutorial mentions the browser's developer tools a lot, and the ones in Chrome, Edge and Firefox are very similar. Keep at least two browsers installed so you can compare how your page looks in each.

__A code editor:__ A code editor is a program for writing plain text files with helpful extras such as colors for the code and auto-complete. I recommend __Visual Studio Code__ (code.visualstudio.com), which is free. Do __not__ use a word processor such as Microsoft Word: it saves hidden formatting that breaks code. Windows Notepad works in an emergency, but an editor is much more pleasant.

__Creating the project:__

1. Create a new folder somewhere easy to find, for example `my-first-page`. Use lowercase letters and hyphens, no spaces or accents (see the file name rules below).
2. Open that folder in your editor (in VS Code: *File > Open Folder*).
3. Create a new file called __index.html__.
4. Paste in the following code and save with `Ctrl + S`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My first page</title>
  </head>
  <body>
    <h1>Hello, web!</h1>
    <p>This is my first web page.</p>
  </body>
</html>
```

5. Find the file in your file explorer and __double-click it__. It opens in your default browser. Congratulations, you just built a web page!

Don't worry about understanding every line right now. Section 8 explains each one.

Ps. On Windows, make sure file extensions are visible (in File Explorer: *View > Show > File name extensions*). Otherwise a file named `index.html` may secretly be called `index.html.txt`, and the browser won't treat it as a web page.

__The work cycle:__ From now on, almost everything you do follows the same loop. With the extension __Live Server__ (see the BONUS section) the last step happens automatically every time you save.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    E["1. Edit the code<br/>in your editor"] --> S["2. Save the file<br/>Ctrl + S"]
    S --> R["3. Refresh the browser<br/>F5"]
    R --> L["4. Look at the result<br/>and DevTools"]
    L --> E
```

__File and folder naming rules:__ Web servers are often case-sensitive and don't like spaces, so adopt these habits from day one:

- Use __lowercase__ letters, numbers and hyphens: `about-us.html`, not `About Us.html`.
- Avoid spaces, accents and special characters in file and folder names.
- Name your main page __index.html__. When someone visits a folder (like `https://example.com/`), servers look for a file called `index.html` by default.

__File types you will meet in this tutorial:__

| Extension | What it is | Example |
|---|---|---|
| `.html` | A web page (structure and content) | `index.html` |
| `.css` | A style sheet (appearance) | `styles.css` |
| `.jpg`, `.png`, `.webp`, `.svg` | Images | `hero.svg` |
| `.ico`, `.svg` | Tiny site icons shown on the browser tab (favicons) | `favicon.svg` |

---

### 3. How the web works

Before writing code, let's understand where your code goes once it is written. Every time you visit a website, two computers talk to each other:

- The __client__ is your browser, running on your phone or computer. It asks for things.
- The __server__ is a computer that is always connected to the internet and stores the website's files. It answers requests.

A restaurant is a good analogy: you (the browser) read the menu and place an order, the kitchen (the server) prepares it, and the waiter (the internet) brings back the result.

__The anatomy of a URL:__ The address you type in the browser is called a __URL__ (Uniform Resource Locator). Each part has a job:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    URL["https://www.example.com/blog/post.html?id=7#comments"]
    URL --> A["Scheme<br/>https://<br/>how to talk to the server"]
    URL --> B["Host<br/>www.example.com<br/>which server to ask"]
    URL --> C["Path<br/>/blog/post.html<br/>which file on that server"]
    URL --> D["Query<br/>?id=7<br/>extra information (optional)"]
    URL --> E["Fragment<br/>#comments<br/>a spot inside the page (optional)"]
```

__Domain names and DNS:__ Computers find each other using numbers called IP addresses (such as `203.0.113.7`), but humans prefer names like `example.com`. A system called __DNS__ (Domain Name System) works like a phone book that translates names into IP addresses.

__HTTP, requests and responses:__ The browser and the server communicate using a set of rules called __HTTP__ (HyperText Transfer Protocol). Its secure version, __HTTPS__, encrypts the conversation, which is why you see a padlock in the address bar. The browser sends a __request__ ("please give me /index.html") and the server sends a __response__ (the file, plus a status code). A page is usually made of several files, so the browser makes several requests:

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS
    participant S as Server
    B->>D: Where is example.com?
    D-->>B: At 203.0.113.7
    B->>S: GET /index.html
    S-->>B: 200 OK + the HTML
    Note over B: Reads the HTML and finds<br/>a stylesheet and an image
    B->>S: GET /css/styles.css
    S-->>B: 200 OK + the CSS
    B->>S: GET /images/hero.svg
    S-->>B: 200 OK + the image
    Note over B: Builds the page<br/>and shows it to you
```

__Status codes:__ Every response starts with a number that tells the browser how it went. You will see these often in the browser's developer tools (Section 6):

| Code | Meaning | When you see it |
|---|---|---|
| `200` | OK | Everything worked, here is the file |
| `301` / `302` | Moved (permanently / temporarily) | The page lives at a different URL now |
| `304` | Not modified | Your browser already has the latest copy |
| `403` | Forbidden | You are not allowed to see this file |
| `404` | Not found | The file doesn't exist (a typo in a link or file name!) |
| `500` | Internal server error | Something broke on the server |

__Static vs. dynamic websites:__ In a __static__ website the server simply sends the files exactly as they are stored. That is everything you will build in this tutorial. In a __dynamic__ website a program on the server builds the page on the fly (for example, to show your own shopping cart). Static sites are fast, cheap, and easy to publish (see the BONUS section).

Ps. When you double-click an HTML file on your computer, no server is involved: the browser simply reads the file from your disk, and the address starts with `file:///`. Tools like Live Server (BONUS) start a tiny local server, which behaves much closer to a real website.

---

### 4. Inside the browser: its main parts

A browser is much more than a window that shows pages. It is a big program made of several cooperating components:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    UI["User interface<br/>address bar, tabs, buttons"] --> BE["Browser engine<br/>coordinates everything"]
    BE --> NET["Networking<br/>sends requests and<br/>receives responses"]
    BE --> RE["Rendering engine<br/>turns HTML and CSS<br/>into pixels"]
    BE --> DS["Data storage<br/>cache, cookies, saved settings"]
    RE --> JS["JavaScript engine<br/>runs scripts<br/>(not covered here)"]
    RE --> GFX["Graphics layer<br/>draws on your screen"]
```

__User interface:__ Everything you see around the page: tabs, address bar, back and forward buttons, bookmarks.

__Browser engine:__ The coordinator between the user interface and the rest of the components.

__Networking:__ Handles DNS lookups and HTTP/HTTPS requests, and receives the files sent by servers.

__Rendering engine:__ The part this tutorial cares about the most. It reads your HTML and CSS and decides what to draw and where. Section 5 explains how.

__JavaScript engine:__ Runs JavaScript code. We don't use it here, but it is what makes pages interactive.

__Data storage:__ Keeps a __cache__ (copies of files, so repeat visits are faster), cookies and other small pieces of data.

__Different browsers, different engines:__ The rendering engine is the heart of each browser, and there are only three major ones:

| Rendering engine | JavaScript engine | Browsers that use it |
|---|---|---|
| Blink | V8 | Google Chrome, Microsoft Edge, Opera, Brave |
| Gecko | SpiderMonkey | Mozilla Firefox |
| WebKit | JavaScriptCore | Apple Safari |

All of them follow the same web standards, so a well-written page looks the same everywhere. Small differences still exist, especially for brand-new features. Before using a recent feature, check the compatibility tables on __MDN__ or on __caniuse.com__.

__The default stylesheet:__ Every browser ships with its own built-in CSS, called the __user agent stylesheet__. That is why an `<h1>` is big and bold, links are blue and underlined, and lists have bullets even if you wrote no CSS at all. Your CSS is applied on top of those defaults, and some of the browsers' defaults differ slightly. This is why many projects start with a small "reset" (Section 26).

---

### 5. From HTML text to pixels: how a page is rendered

When the browser receives your HTML file, it goes through a series of steps (the "critical rendering path") to turn plain text into the page you see:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    H["HTML file"] -->|"1. parse"| DOM["DOM<br/>a tree of elements"]
    C["CSS files"] -->|"2. parse"| CSSOM["CSSOM<br/>a tree of style rules"]
    DOM --> RT["3. Render tree<br/>visible elements + their styles"]
    CSSOM --> RT
    RT --> L["4. Layout<br/>size and position of every box"]
    L --> P["5. Paint<br/>colors, text, borders, shadows"]
    P --> CO["6. Composite<br/>layers are combined and shown"]
```

__1. Parsing HTML into the DOM:__ The browser reads your HTML and builds a tree called the __DOM__ (Document Object Model). Each element becomes a __node__ in that tree. Take this tiny page:

```html
<html>
  <head>
    <title>Hello</title>
  </head>
  <body>
    <h1>Welcome</h1>
    <p>Nice to <strong>meet</strong> you.</p>
  </body>
</html>
```

It becomes this tree:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    html --> head
    html --> body
    head --> title
    title --> t1["text: Hello"]
    body --> h1
    body --> p
    h1 --> t2["text: Welcome"]
    p --> t3["text: Nice to"]
    p --> strong
    p --> t4["text: you."]
    strong --> t5["text: meet"]
```

The family vocabulary of this tree will come back again and again in CSS:

- `html` is the __root__ and the __parent__ of `head` and `body`.
- `head` and `body` are __children__ of `html` and __siblings__ of each other.
- `strong` is a __child__ of `p`, and a __descendant__ of `body` and `html` (a descendant is a child, grandchild, and so on). In the same way, `html` and `body` are __ancestors__ of `strong`.

__2. Parsing CSS into the CSSOM:__ At the same time, the browser reads the CSS (the browser's own defaults plus yours) and organizes it into a similar structure, the __CSSOM__ (CSS Object Model).

__3. Render tree:__ The browser combines the DOM and the CSSOM, keeping only what will actually be displayed together with its final styles. For example, an element with `display: none` (Section 20) or the contents of `<head>` don't appear in the render tree.

__4. Layout (also called reflow):__ The browser calculates the exact size and position of every box on the screen. Resizing the window forces it to do this again.

__5. Paint:__ The browser fills in the pixels: text, colors, borders, images and shadows.

__6. Composite:__ Pages are often drawn in separate layers (the graphics card can combine them very quickly), which are then stacked together on screen.

__Why this matters to you:__

- __CSS blocks rendering.__ Browsers wait for the CSS to load before painting so you don't see a flash of unstyled content. That is why the `<link>` to your stylesheet goes inside `<head>`.
- __Not every change costs the same.__ Changing something that affects size or position (such as `width`) makes the browser redo the layout, paint and composite steps. Changing only `transform` or `opacity` can often skip straight to composite, which is much cheaper. This is why Section 25 recommends animating those two properties.
- __Browsers forgive mistakes.__ If you forget to close a tag, the browser still builds a DOM and does its best to guess what you meant. That helps users, but it hides bugs from you, so it's good to validate your HTML (Section 13).
- __The DOM is not your file.__ The DOM is what the browser built *from* your file. If you compare "View page source" (the original text) with the *Elements* panel of the developer tools (the live DOM), you can sometimes see differences, for example when the browser fixed a mistake.

---

### 6. Browser DevTools: your best friend

All major browsers include a set of tools for inspecting and debugging web pages, called __DevTools__. You will use them constantly, so let's meet them now.

__How to open them:__ Press `F12`, or `Ctrl + Shift + I` (`Cmd + Option + I` on macOS), or right-click anywhere on a page and choose __Inspect__. Right-clicking an element and choosing *Inspect* opens the tools with that element already selected.

__The panels you will use the most:__

| Panel | What you use it for |
|---|---|
| __Elements__ (Inspector in Firefox) | See the live DOM, and every CSS rule applied to the selected element. You can edit both and watch the page change instantly |
| __Computed__ and the __box model diagram__ | See the final value of every CSS property and the exact size of the element's margin, border, padding and content (Section 20) |
| __Console__ | See warnings and errors from the page |
| __Network__ | See every file the browser requested, the status code (`200`, `404`...), its size and how long it took |
| __Device toolbar__ (`Ctrl + Shift + M`) | Simulate phones and tablets and resize the viewport to test responsive layouts (Section 24) |
| __Lighthouse__ (Chrome and Edge) | Audit the page for performance, accessibility and SEO |

__Try it now:__ Open any website, right-click a heading and choose *Inspect*. Then:

1. Double-click the text in the *Elements* panel and change it. The page updates instantly.
2. In the *Styles* pane, untick a CSS declaration and see what changes. Click a color square to open a color picker.
3. Hover over elements in the *Elements* panel and watch the browser highlight them on the page, with the margin, padding and content areas painted in different colors.
4. Open the *Network* panel and reload the page to see every file being requested.

Don't worry, you can't break anything: __changes made in DevTools are temporary__. They only exist in your browser's memory and disappear when you reload. The flip side is that you must copy any change you like back into your own files.

__A typical debugging loop:__

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["Something looks wrong"] --> B["Right-click it and choose Inspect"]
    B --> C["Is my rule listed in the Styles pane?"]
    C -->|"No"| D["Check the selector, the file<br/>path of the stylesheet and typos"]
    C -->|"Yes, but crossed out"| E["Another rule is winning:<br/>see Section 16"]
    C -->|"Yes, and active"| F["Check the Computed values<br/>and the box model"]
    D --> G["Fix it in your file<br/>and refresh"]
    E --> G
    F --> G
```

Ps. Firefox has particularly good tools for CSS layouts: its Inspector can display an overlay with the lines and areas of a Grid (Section 23) or the free space of a Flexbox container (Section 22). Chrome and Edge have similar overlays, enabled by clicking the small *grid* or *flex* badges next to an element in the *Elements* panel.

---

### 7. HTML basics I - Elements, tags and attributes

HTML is written as plain text, using __tags__ to wrap pieces of content and tell the browser what each piece *is*. The word *markup* means exactly that: marking up text with labels. A complete piece (opening tag + content + closing tag) is called an __element__.

```html
<p>Hello, <strong>world</strong>!</p>
```

Here `<p>` says "this is a paragraph" and `<strong>` says "this part is important". Notice the second element sits __inside__ the first one. This is called __nesting__.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    E["HTML element"] --> O["Opening tag<br/>starts the element"]
    E --> CT["Content<br/>text and/or other elements"]
    E --> CL["Closing tag<br/>ends the element"]
    O --> N["Element name<br/>for example: a"]
    O --> A["Attributes (optional)<br/>name=value pairs"]
```

Let's name every part of this link:

```html
<a href="https://example.com" target="_blank">Visit the site</a>
```

- `<a ...>` is the __opening tag__. The letter `a` is the __element name__ (it stands for *anchor*).
- `href="https://example.com"` and `target="_blank"` are __attributes__. Each one has a name, an equals sign, and a value between quotes. Attributes always go in the opening tag and give extra information (here: where the link goes and that it opens in a new tab).
- `Visit the site` is the __content__.
- `</a>` is the __closing tag__. It looks like the opening one with a slash.

__Void elements:__ Some elements have no content, so they have no closing tag. The most common are `<img>`, `<br>`, `<hr>`, `<meta>`, `<link>` and `<input>`. Writing a trailing slash (`<img ... />`) is optional in HTML5; both styles work, and this tutorial uses it for clarity.

```html
<img src="images/cat.jpg" alt="A cat sleeping on a sofa" />
<br />
<input type="text" name="username" />
```

__Boolean attributes:__ A few attributes need no value; their presence alone switches something on, like `required` and `disabled` in forms: `<input type="email" required />`.

__Nesting rules:__ Elements must be closed in the reverse order they were opened, like Russian dolls. Overlapping tags is a mistake:

```html
<!-- Correct -->
<p>This is <strong>very <em>important</em></strong>.</p>

<!-- Wrong: the tags overlap -->
<p>This is <strong>very <em>important</strong></em>.</p>
```

__Comments:__ Text between `<!--` and `-->` is ignored by the browser. Use comments to leave notes for yourself and to temporarily disable code.

```html
<!-- This paragraph is a reminder to myself -->
<p>Visible text</p>
```

__Whitespace is collapsed:__ In the browser, any amount of spaces, tabs and line breaks in your text is displayed as __a single space__. This means you can freely indent and break lines to keep your code readable, but it also means pressing Enter in a paragraph does not create a new line on the page. To create a new line or paragraph you must use HTML (`<br>` or `<p>`, Section 9).

```html
<p>
  This     text      has lots of
  spaces and
  line breaks,

  but it is displayed as one tidy line.
</p>
```

__Special characters (entities):__ The characters `<`, `>` and `&` have a special meaning in HTML, so to display them you write an __entity__ instead:

| You want | Write | Notes |
|---|---|---|
| `<` | `&lt;` | "less than" |
| `>` | `&gt;` | "greater than" |
| `&` | `&amp;` | "ampersand" |
| `"` | `&quot;` | useful inside attribute values |
| Non-breaking space | `&nbsp;` | a space where the line can't break |
| © | `&copy;` | or just type it, if your file is saved as UTF-8 |

__Case and quotes:__ HTML is not case-sensitive (`<P>` works), but __always write element and attribute names in lowercase__. Always put attribute values in double quotes.

__Block and inline elements:__ Elements fall into two broad groups, and this difference will be very important when we study CSS:

- __Block-level__ elements start on a new line and take the full available width: `<p>`, `<h1>` to `<h6>`, `<div>`, `<ul>`, `<ol>`, `<li>`, `<section>`, `<form>`, `<table>`...
- __Inline__ elements flow inside a line of text and only take the space they need: `<a>`, `<strong>`, `<em>`, `<span>`, `<img>`, `<code>`, `<button>`...

---

### 8. HTML basics II - The structure of an HTML document

Every HTML page follows the same skeleton. Here is the one from Section 2, with each part explained:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="A short summary of this page." />
    <title>My first page</title>
    <link rel="stylesheet" href="css/styles.css" />
  </head>
  <body>
    <!-- Everything visible goes here -->
  </body>
</html>
```

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    HTML["html<br/>the root element"] --> HEAD["head<br/>information ABOUT the page<br/>(not displayed)"]
    HTML --> BODY["body<br/>the visible content"]
    HEAD --> M1["meta charset<br/>text encoding"]
    HEAD --> M2["meta viewport<br/>mobile scaling"]
    HEAD --> M3["meta description<br/>summary for search engines"]
    HEAD --> T["title<br/>text of the browser tab"]
    HEAD --> L["link<br/>connects the CSS file"]
    BODY --> HDR["header, main, footer ...<br/>the content of your page"]
```

__`<!DOCTYPE html>`:__ Always the first line. It tells the browser to use the modern, standards-compliant way of interpreting the page. Without it browsers fall back to an old "quirks mode" that renders some things differently.

__`<html lang="en">`:__ The root element that contains everything else. The `lang` attribute declares the page's language (`en`, `pt-BR`, `es`, `fr`...). Screen readers use it to choose the right pronunciation, and browsers use it for translation and spell-checking.

__`<head>`:__ Information *about* the page. Nothing inside it appears on the page itself (except that the title appears in the browser tab).

- `<meta charset="UTF-8" />` declares the character encoding so letters such as ç, é, ñ, 日本語 and emojis are displayed correctly. Make sure your editor also saves the file as UTF-8 (it's the default in VS Code).
- `<meta name="viewport" ... />` tells phones to use the real screen width instead of pretending to be a wide desktop screen and shrinking the page. It is required for responsive design (Section 24).
- `<meta name="description" ... />` is a short summary that search engines often show below your page's title in search results.
- `<title>` is the page title shown in the browser tab, in bookmarks and in search results. Every page needs a unique, descriptive title.
- `<link rel="stylesheet" href="..." />` connects a CSS file to the page (Section 14). `<link rel="icon" href="..." />` sets the small tab icon.

__`<body>`:__ Everything that appears in the browser window: text, images, links, forms. From here on, nearly all the elements you learn about go inside the body.

Tip: In VS Code, create a new file, type `!` and press `Tab`. The editor writes this whole skeleton for you (this feature is called __Emmet__). Emmet can also expand short abbreviations into HTML: try typing `ul>li*3` and pressing `Tab`.

---

### 9. HTML basics III - Text content

__Headings:__ HTML has six levels of headings, from `<h1>` (most important) to `<h6>` (least important). Think of them as the titles and subtitles of a book or a document outline.

```html
<h1>The Complete Guide to Houseplants</h1>
<h2>Choosing a plant</h2>
<h3>Plants for low light</h3>
<h3>Plants for bright light</h3>
<h2>Watering</h2>
```

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    H1["h1 - The Complete Guide to Houseplants"] --> A["h2 - Choosing a plant"]
    H1 --> B["h2 - Watering"]
    A --> A1["h3 - Plants for low light"]
    A --> A2["h3 - Plants for bright light"]
```

Rules of thumb for headings:

- Use __one `<h1>` per page__: it is the main title.
- Don't skip levels (don't jump from `<h2>` straight to `<h4>`). Screen reader users often navigate a page by jumping between headings, so a good outline matters.
- Choose a heading level for its __meaning__, never for its size. If you want a heading to look smaller or larger, change it with CSS.

__Paragraphs and line breaks:__

```html
<p>This is the first paragraph. Browsers add some space between paragraphs.</p>
<p>This is the second paragraph.</p>

<p>
  Line breaks inside a paragraph use the br element,<br />
  like in a poem or an address.
</p>

<hr />
```

`<br />` forces a line break inside a paragraph and `<hr />` draws a horizontal rule (a thematic break between sections). Don't use several `<br>` in a row to create empty space: use CSS margins instead (Section 20).

__Emphasis and text-level semantics:__ These elements add meaning to part of a text:

```html
<p>This is <strong>very important</strong> and this is <em>emphasized</em>.</p>
<p>H<sub>2</sub>O and E = mc<sup>2</sup>. Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save.</p>
<p>Use the <code>console.log()</code> function. This is <mark>highlighted</mark>, and this is <small>fine print</small>.</p>
```

| Element | Meaning | Default look |
|---|---|---|
| `<strong>` | Strong importance | Bold |
| `<em>` | Stress emphasis (changes the meaning of a sentence when spoken) | Italic |
| `<b>` and `<i>` | Draw attention / alternative voice, *without* extra importance (for example a product name or a foreign term) | Bold and italic |
| `<mark>` | Highlighted for reference | Yellow background |
| `<small>` | Side comments, fine print | Smaller text |
| `<sub>`, `<sup>` | Subscript and superscript | Lowered / raised |
| `<code>` | A piece of computer code | Monospace font |
| `<kbd>` | Keyboard input | Monospace font |
| `<abbr title="...">` | An abbreviation, with its full form on hover | Dotted underline (varies) |
| `<time datetime="2026-12-10">` | A date or time in a machine-readable way | Normal |

Ps. Prefer `<strong>` and `<em>` over `<b>` and `<i>` when you mean importance or emphasis, because they carry meaning for assistive technologies. Never use them just to get bold or italic text: that is the job of CSS.

__Lists:__ HTML has three kinds of lists. Only `<li>` (list item) elements can be direct children of `<ul>` and `<ol>`.

```html
<!-- Unordered list: bullets, order doesn't matter -->
<ul>
  <li>Water</li>
  <li>Light</li>
  <li>Soil</li>
</ul>

<!-- Ordered list: numbers, order matters -->
<ol>
  <li>Fill the pot with soil</li>
  <li>Place the plant</li>
  <li>Water it gently</li>
</ol>

<!-- Description list: terms and their definitions -->
<dl>
  <dt>HTML</dt>
  <dd>The structure of a page.</dd>
  <dt>CSS</dt>
  <dd>The appearance of a page.</dd>
</dl>
```

Lists can be nested: put the inner `<ul>` or `<ol>` __inside__ an `<li>`, not directly inside the outer list.

```html
<ul>
  <li>
    Fruits
    <ul>
      <li>Apple</li>
      <li>Banana</li>
    </ul>
  </li>
  <li>Vegetables</li>
</ul>
```

Ordered lists accept a few handy attributes: `<ol start="5">` begins counting at 5, and `<ol reversed>` counts down.

__Quotations and preformatted text:__

```html
<blockquote cite="https://example.com/source">
  <p>The best way to learn to code is to build things.</p>
</blockquote>

<p>As the saying goes, <q>practice makes perfect</q>.</p>

<pre>
Line one
    Line two keeps its indentation
Line three
</pre>
```

`<blockquote>` is for longer quotes, `<q>` for short inline quotes (browsers add the quotation marks), and `<pre>` shows text exactly as typed, preserving spaces and line breaks (it is how code samples are displayed; put a `<code>` inside it for code).

---

### 10. HTML basics IV - Links, paths and images

__Links:__ The `<a>` (anchor) element creates a hyperlink, the feature that gave HyperText its name and made the web a "web". The `href` attribute says where the link goes.

```html
<!-- An absolute URL: a full address on another site -->
<a href="https://developer.mozilla.org">MDN Web Docs</a>

<!-- A relative path: another page in your own project -->
<a href="about.html">About us</a>

<!-- A link to a spot inside the current page (see the id attribute, Section 13) -->
<a href="#contact">Jump to the contact section</a>

<!-- Email and phone links -->
<a href="mailto:hello@example.com">Send us an email</a>
<a href="tel:+15551234567">Call us</a>

<!-- Open in a new tab (add rel for good practice) -->
<a href="https://example.com" target="_blank" rel="noopener noreferrer">Open in a new tab</a>
```

Tips for good links:

- Make the link text __meaningful on its own__: "Read the installation guide" is better than "Click here". Screen reader users often list all the links on a page.
- Use `target="_blank"` sparingly: it takes control away from the user. When you do, add `rel="noopener noreferrer"` so the new page can't interact with yours.
- Never make something look like a link (blue and underlined) if it isn't one.

__Understanding paths:__ Whenever one file refers to another (a link, an image, a stylesheet), it uses a __path__. This is where many beginners get stuck, so let's go slowly. Imagine this project:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    ROOT["my-site/"] --> I["index.html"]
    ROOT --> A["about.html"]
    ROOT --> CSS["css/"]
    ROOT --> IMG["images/"]
    ROOT --> BLOG["blog/"]
    CSS --> S["styles.css"]
    IMG --> LOGO["logo.png"]
    BLOG --> P1["post-1.html"]
```

Paths are written __relative to the file where you are writing them__:

| Written inside... | To reach... | Write | Why |
|---|---|---|---|
| `index.html` | `about.html` | `about.html` | Same folder |
| `index.html` | `styles.css` | `css/styles.css` | Go into the `css` folder |
| `index.html` | `logo.png` | `images/logo.png` | Go into the `images` folder |
| `blog/post-1.html` | `index.html` | `../index.html` | `..` means "go up one folder" |
| `blog/post-1.html` | `logo.png` | `../images/logo.png` | Go up one folder, then into `images` |
| `blog/post-1.html` | another post in `blog/` | `post-2.html` | Same folder (`./post-2.html` is the same) |

A path starting with `/` (such as `/css/styles.css`) is relative to the root of the website, which works on a server but not when you open the file directly from your disk. For simple projects, stick to relative paths like the ones above.

If an image doesn't show up or a stylesheet doesn't apply, the path is the first suspect. Open the *Network* panel (Section 6): a `404` next to the file tells you the browser couldn't find it.

__Images:__ The `<img>` element embeds an image. It is a void element with two essential attributes:

```html
<img
  src="images/plant.jpg"
  alt="A green fern in a white pot next to a window"
  width="600"
  height="400"
  loading="lazy"
/>
```

- `src`: the path to the image file.
- `alt`: a text description of the image. It is shown if the image fails to load and is read aloud by screen readers; it also helps search engines. Describe what the image shows and why it's there. For purely decorative images use an empty alt (`alt=""`), so screen readers skip them.
- `width` and `height`: the image's real dimensions in pixels. They don't force a fixed size (CSS can still resize the image, see Section 24), but they let the browser reserve the right amount of space before the image loads, preventing the page from "jumping" when it arrives.
- `loading="lazy"`: download images only when they get close to the screen. Don't use it on the first image the user sees.

__Choosing an image format:__

| Format | Best for | Notes |
|---|---|---|
| JPEG (`.jpg`) | Photographs | Small files, no transparency |
| PNG (`.png`) | Screenshots, logos, images needing transparency | Larger files for photos |
| WebP / AVIF | Photos and graphics on modern sites | Much smaller files; supported by modern browsers |
| SVG (`.svg`) | Logos, icons, illustrations | Made of shapes, not pixels: stays sharp at any size, and is tiny |
| GIF (`.gif`) | Very short, simple animations | Limited to 256 colors, large files |

__Figures with captions:__ Use `<figure>` to group an image (or code, or a chart) with its caption:

```html
<figure>
  <img src="images/fern.jpg" alt="A fern with long, arching green fronds" width="600" height="400" />
  <figcaption>The Boston fern thrives in humid places.</figcaption>
</figure>
```

__Images as links:__ Place an `<img>` inside an `<a>` to make it clickable. The `alt` text then works as the link's text:

```html
<a href="index.html"><img src="images/logo.svg" alt="Sprout - back to the home page" width="120" height="40" /></a>
```

---

### 11. HTML basics V - Semantic HTML and page layout elements

You *could* build a whole page out of two meaningless containers: `<div>` (a generic block) and `<span>` (a generic inline element). It would look the same with the help of CSS, but it would be a nightmare for screen readers, search engines and for the people maintaining the code ("div soup"). HTML5 introduced __semantic elements__: elements whose names describe their role.

```html
<body>
  <header>
    <a href="index.html">My Site</a>
    <nav>
      <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="about.html">About</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <h1>How to repot a plant</h1>
      <section>
        <h2>What you need</h2>
        <p>A bigger pot, fresh soil and a little patience.</p>
      </section>
      <section>
        <h2>Step by step</h2>
        <p>...</p>
      </section>
    </article>

    <aside>
      <h2>Related articles</h2>
      <ul>
        <li><a href="watering.html">How often to water</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 My Site</p>
  </footer>
</body>
```

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TB
    subgraph BODY["body"]
        direction TB
        HDR["header<br/>logo and nav"]
        subgraph MAIN["main"]
            direction LR
            ART["article<br/>sections of content"]
            ASD["aside<br/>related extras"]
        end
        FTR["footer<br/>copyright and links"]
        HDR ~~~ MAIN ~~~ FTR
    end
```

| Element | Meaning |
|---|---|
| `<header>` | Introductory content of the page or of a section: logo, title, navigation |
| `<nav>` | A block of major navigation links |
| `<main>` | The main content of the page. Use __only one__ per page |
| `<section>` | A thematic group of content, normally with its own heading |
| `<article>` | A self-contained piece that could stand alone: a blog post, a product card, a news story |
| `<aside>` | Content related to, but separate from, the main content: a sidebar, a tip box |
| `<footer>` | Closing content of the page or section: copyright, contact, links |
| `<figure>` / `<figcaption>` | An illustration with a caption |
| `<address>` | Contact information for the author of the page |
| `<div>` | A generic block container, when nothing else fits (often used only to group things for CSS) |
| `<span>` | A generic inline container, when nothing else fits |

__Why semantics are worth it:__

- __Accessibility:__ Screen readers turn `header`, `nav`, `main` and `footer` into "landmarks" that users can jump between.
- __SEO:__ Search engines better understand which part is the main content.
- __Maintainability:__ `<nav>` tells you more than `<div class="n1">`.
- __Free behaviors:__ Elements such as `<button>`, `<a>` and `<details>` come with keyboard support and focus handling built in.

Ps. Using `<div>` is not wrong. It's the right tool for a purely visual wrapper (for instance, to center content or to build a grid). Just prefer a semantic element whenever one fits.

---

### 12. HTML basics VI - Tables, forms and interactive elements

__Tables:__ Use `<table>` for __tabular data__ (information with rows and columns), never for laying out a page.

```html
<table>
  <caption>Watering schedule</caption>
  <thead>
    <tr>
      <th scope="col">Plant</th>
      <th scope="col">Water every</th>
      <th scope="col">Light</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Cactus</th>
      <td>3 weeks</td>
      <td>Bright</td>
    </tr>
    <tr>
      <th scope="row">Fern</th>
      <td>3 days</td>
      <td>Indirect</td>
    </tr>
    <tr>
      <td colspan="3">Remember: always check the soil first!</td>
    </tr>
  </tbody>
</table>
```

- `<tr>` is a table __row__, `<th>` a __header cell__, `<td>` a normal __data cell__.
- `<thead>`, `<tbody>` and `<tfoot>` group the rows by role. `<caption>` gives the table a title.
- `colspan` and `rowspan` make a cell span several columns or rows.
- `scope="col"` or `scope="row"` tells assistive technologies which cells a header describes.

__Forms:__ Forms let users type information. This tutorial doesn't use any programming, so we'll learn the structure and the elements, which is the part you need to design them with CSS.

```html
<form action="/subscribe" method="post">
  <fieldset>
    <legend>Newsletter</legend>

    <label for="name">Your name</label>
    <input type="text" id="name" name="name" placeholder="Ada Lovelace" required />

    <label for="email">Email</label>
    <input type="email" id="email" name="email" required />

    <label for="plant">Favorite plant</label>
    <select id="plant" name="plant">
      <option value="">Choose one...</option>
      <option value="fern">Fern</option>
      <option value="cactus">Cactus</option>
    </select>

    <label for="message">Message</label>
    <textarea id="message" name="message" rows="4"></textarea>

    <p>Which topics interest you?</p>
    <label><input type="checkbox" name="topics" value="watering" /> Watering</label>
    <label><input type="checkbox" name="topics" value="light" /> Light</label>

    <p>How did you hear about us?</p>
    <label><input type="radio" name="source" value="friend" /> A friend</label>
    <label><input type="radio" name="source" value="search" /> Search engine</label>

    <button type="submit">Subscribe</button>
  </fieldset>
</form>
```

- `<form>` wraps the whole form. `action` is the URL that will receive the data and `method` is how it is sent (`get` puts the data in the URL, `post` sends it in the body of the request, which is better for private data).
- `<label>` describes a field. Connecting it with the field through `for` (on the label) and `id` (on the input) means that clicking the label focuses the field and screen readers announce it properly. __Every field needs a label__; a `placeholder` is not a substitute.
- `<input>` is the most versatile element. Its `type` attribute changes how it behaves.
- `name` is what identifies the value when the form is sent.
- `required`, `minlength`, `maxlength`, `min`, `max` and `pattern` ask the browser to validate the data before sending.
- `<textarea>` is a multi-line text box, `<select>` with `<option>` creates a drop-down, and `<fieldset>` with `<legend>` groups related fields.
- Radio buttons that share the same `name` form a group where only one can be chosen.

__Common input types:__

| `type` | What it gives you |
|---|---|
| `text` | A single-line text box (the default) |
| `email` | Text box that checks the value looks like an email, and shows the right keyboard on phones |
| `password` | Text box that hides what is typed |
| `number` | Numeric box with up and down arrows (`min`, `max`, `step`) |
| `tel`, `url`, `search` | Phone, web address and search fields (with suitable mobile keyboards) |
| `date`, `time` | Date and time pickers |
| `checkbox`, `radio` | Tick boxes and single-choice options |
| `range`, `color` | A slider and a color picker |
| `file` | A file upload button |

__What happens when a form is submitted:__

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    U["The user fills the form<br/>and presses the submit button"] --> V["The browser checks required,<br/>type, min and max rules"]
    V -->|"Something is invalid"| E["The browser shows a message<br/>and stops"]
    V -->|"All valid"| B["The browser packs the fields as<br/>name=value pairs"]
    B --> S["It sends them to the URL in action<br/>using the method (get or post)"]
    S --> R["The server processes the data<br/>and sends back a response page"]
```

Ps. The last step needs a program running on a server, which is outside the scope of this tutorial. Without one, a form still lets you practice markup and styling; the project in Section 27 includes a form that deliberately sends its data nowhere. If you set `method="get"` and `action="#"`, you can still see the idea in action: after you press submit, the page URL gets a new ending such as `?email=you%40example.com`, which is the form's data traveling in the URL.

__Buttons:__ `<button>` is the element to use for any button. Inside a form, `type="submit"` sends it, `type="reset"` clears it, and `type="button"` does nothing by itself. Only use `<a>` for navigation to another page or place, and `<button>` for actions.

__Interactive elements without JavaScript:__ The `<details>` element makes a collapsible section that opens and closes when clicked, with no code at all. We use it for the FAQ in the landing page project.

```html
<details>
  <summary>How often should I water a cactus?</summary>
  <p>Roughly every two to three weeks, once the soil is completely dry.</p>
</details>
```

---

### 13. Attributes you will use everywhere: id, class and friends (+ HTML best practices)

A few attributes can be added to __any__ element. They are called __global attributes__, and the two most important ones are the hooks that CSS uses to find your elements.

__`id`:__ A unique name for one single element on the page. No two elements may share an id. It is used for link targets and, occasionally, for CSS.

```html
<h2 id="contact">Contact us</h2>
<!-- Elsewhere on the same page: -->
<a href="#contact">Jump to the contact section</a>
```

__`class`:__ A label that can be shared by any number of elements, and an element can have several classes separated by spaces. Classes are the main tool for styling with CSS.

```html
<button class="button button-primary">Buy now</button>
<button class="button button-secondary">Learn more</button>
```

| | `id` | `class` |
|---|---|---|
| How many elements can use it? | Exactly one per page | As many as you want |
| How many per element? | One | Several, separated by spaces |
| CSS selector | `#contact` | `.button` |
| Typical use | Link targets, form labels | Styling groups of elements |

__Naming tips:__ Use lowercase letters, numbers and hyphens (called *kebab-case*): `main-nav`, `hero-title`. Names can't start with a digit or contain spaces. Name things after their __purpose__, not their looks: `.warning` is better than `.red-text`, because you may change the color later.

__Other useful global attributes:__

| Attribute | Purpose | Example |
|---|---|---|
| `title` | Extra info shown as a tooltip on hover (don't rely on it for important information) | `<abbr title="HyperText Markup Language">HTML</abbr>` |
| `lang` | The language of one element, when different from the page | `<p lang="fr">Bonjour</p>` |
| `hidden` | Hides the element | `<p hidden>Not shown</p>` |
| `style` | Writes CSS directly in the element (avoid it, see Section 14) | `<p style="color: red;">...</p>` |
| `data-*` | Stores custom data on the element; CSS can read it with attribute selectors | `<li data-status="done">` |
| `aria-label` | Gives an accessible name to an element with no visible text | `<nav aria-label="Main">` |
| `tabindex` | Controls whether and in what order the element is reachable with the Tab key | `<div tabindex="0">` |

__HTML best practices checklist:__

- Start every page with `<!DOCTYPE html>` and set `lang` on `<html>`.
- Include `<meta charset="UTF-8">` and the viewport meta tag.
- Give each page a unique and descriptive `<title>`.
- Write tags and attributes in lowercase; quote attribute values; close what you open.
- Indent nested elements (two spaces is common) so the structure is easy to read.
- Use semantic elements first and `<div>` / `<span>` last.
- Use one `<h1>` and don't skip heading levels.
- Add meaningful `alt` text to images and a `<label>` to form fields.
- Use tables for data, not for layout; use CSS for appearance, not HTML attributes or elements.
- Write the link text so it makes sense out of context.
- Keep everything lowercase and relative in your file paths.
- __Validate__ your code. The free __W3C Nu HTML Checker__ (validator.w3.org/nu) reads your HTML and reports mistakes such as unclosed tags and missing attributes, and it's a great way to learn.

Ps. In a good page, if you remove all of the CSS, the content should still make sense, in a logical order and with a clear hierarchy. Try it: it's an excellent test of your HTML.

---

### 14. Introducing CSS: syntax and how to add it to a page

CSS (Cascading Style Sheets) is a language of __rules__. Each rule says: "find these elements, and give them this appearance". Without it, a page is plain black text on white. With it, you control colors, fonts, spacing and the entire layout.

```css
h1 {
  color: darkgreen;
  font-size: 2rem;
  text-align: center;
}
```

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    R["CSS rule"] --> SEL["Selector<br/>h1<br/>which elements?"]
    R --> DB["Declaration block<br/>between { and }"]
    DB --> D1["Declaration<br/>color: darkgreen;"]
    DB --> D2["Declaration<br/>font-size: 2rem;"]
    D1 --> P["Property<br/>what to change"]
    D1 --> V["Value<br/>what to change it to"]
```

- The __selector__ (`h1`) chooses which elements the rule applies to (Section 15 covers the many ways to select).
- The __declaration block__ is everything between the curly braces `{ }`.
- Each __declaration__ is a __property__ and a __value__ separated by a colon and ending with a semicolon: `property: value;`.

Some things to remember about the syntax:

- Whitespace doesn't matter, so format your CSS to be readable: one declaration per line and two-space indentation.
- Property names are lowercase and use hyphens: `background-color`, `font-size`.
- Comments are written as `/* like this */` and can span several lines.
- A mistake doesn't crash anything. The browser simply __ignores__ the invalid declaration and moves on. So when something "doesn't work", look for typos (`colour`, a missing semicolon, a wrong unit) in the Styles pane of DevTools, where invalid declarations are crossed out with a warning.

```css
/* A missing semicolon after the first line breaks both declarations! */
p {
  color: red
  font-size: 1.25rem;
}
```

__Three ways to add CSS to a page:__

__1. Inline styles:__ with the `style` attribute directly on an element.

```html
<p style="color: red; font-weight: bold;">Warning!</p>
```

__2. Internal stylesheet:__ with a `<style>` element in the `<head>`.

```html
<head>
  <style>
    p {
      color: red;
    }
  </style>
</head>
```

__3. External stylesheet:__ in a separate `.css` file, linked from the `<head>`. This is the way to go.

```html
<head>
  <link rel="stylesheet" href="css/styles.css" />
</head>
```

| | Inline | Internal | External |
|---|---|---|---|
| Where | `style` attribute | `<style>` in `<head>` | Separate `.css` file |
| Affects | One element | One page | Every page that links it |
| Reusable? | No | No | Yes |
| Browser can cache it? | No | No | Yes: faster repeat visits |
| Recommended? | Only for quick tests (and some special cases) | Small demos, single-file examples | __Yes, for real projects__ |

An external stylesheet is the most practical: all your pages link to the same file, so a single change affects the whole site, and the browser downloads it only once.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    I["index.html"] -->|"link"| CSS["css/styles.css<br/>one file, all the style rules"]
    A["about.html"] -->|"link"| CSS
    C["contact.html"] -->|"link"| CSS
```

Ps. There is also an `@import` rule that loads one CSS file from inside another. It works, but it makes browsers load files one after the other, which is slower, so prefer several `<link>` elements.

---

### 15. CSS selectors

Selectors are the "search queries" of CSS: they describe which elements a rule applies to. Mastering them is one of the most useful CSS skills.

__The basic selectors:__

| Selector | Example | Selects |
|---|---|---|
| Type (element) | `p` | Every `<p>` element |
| Class | `.card` | Every element with `class="card"` |
| ID | `#contact` | The element with `id="contact"` |
| Universal | `*` | Every element |
| Grouping | `h1, h2, h3` | All the listed selectors (the comma means "or") |

```css
p {
  color: #333;
}

.highlight {
  background-color: yellow;
}

#contact {
  border: 1px solid gray;
}

h1,
h2,
h3 {
  font-family: Georgia, serif;
}
```

You can also combine them. `p.highlight` (no space) selects `<p>` elements that *also* have the class `highlight`, and `.card.featured` selects elements having both classes.

__Combinators:__ These select elements based on their relationship in the DOM tree (Section 5).

| Combinator | Example | Selects |
|---|---|---|
| Descendant (space) | `.card p` | Any `<p>` __inside__ `.card`, at any depth |
| Child `>` | `.card > p` | Only `<p>` elements that are __direct children__ of `.card` |
| Adjacent sibling `+` | `h2 + p` | The `<p>` right __after__ an `<h2>` |
| General sibling `~` | `h2 ~ p` | Every `<p>` after an `<h2>` that has the same parent |

Look at the following HTML and how it is matched:

```html
<div class="card">
  <h2>Title</h2>
  <p>First paragraph</p>
  <div class="body">
    <p>Second paragraph</p>
  </div>
</div>
```

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    CARD["div.card"] --> H2["h2"]
    CARD --> P1["p<br/>First paragraph"]
    CARD --> BODY["div.body"]
    BODY --> P2["p<br/>Second paragraph"]
    classDef both fill:#c8f7c5,stroke:#2e7d32,color:#000
    classDef deep fill:#ffe9a8,stroke:#b8860b,color:#000
    class P1 both
    class P2 deep
```

- `.card p` selects __both__ paragraphs (descendants).
- `.card > p` selects only the __first__ one, the direct child (green in the diagram).
- `h2 + p` selects the first paragraph, because it comes right after the `<h2>`.

__Attribute selectors:__ Select elements by their attributes.

```css
/* Elements that have the attribute */
[disabled] { opacity: 0.5; }

/* Exact value */
input[type="email"] { border-color: blue; }

/* Value starts with */
a[href^="https"] { color: green; }

/* Value ends with */
a[href$=".pdf"] { font-weight: bold; }

/* Value contains */
a[href*="example"] { text-decoration: underline; }
```

__Pseudo-classes:__ These select elements in a certain __state__ or __position__. They start with a single colon.

| Pseudo-class | Matches when... |
|---|---|
| `:hover` | The mouse pointer is over the element |
| `:focus` | The element has keyboard focus (for example, a field being typed in) |
| `:focus-visible` | The element has focus __and__ the browser thinks a focus ring is helpful (typically keyboard navigation) |
| `:active` | The element is being pressed |
| `:visited` / `:link` | A link was / was not visited yet |
| `:first-child`, `:last-child` | The element is the first / last child of its parent |
| `:nth-child(2)`, `:nth-child(odd)`, `:nth-child(3n)` | The element's position among its siblings matches |
| `:not(.hidden)` | The element does __not__ match the selector inside |
| `:checked`, `:disabled`, `:required`, `:valid`, `:invalid` | The state of form fields |
| `:is(h1, h2, h3)` | Shorter way to write a group of selectors |
| `:has(img)` | The element __contains__ something that matches (a "parent selector") |

```css
a:hover {
  text-decoration: underline;
}

li:nth-child(even) {
  background-color: #f2f2f2;
}

input:focus-visible {
  outline: 3px solid royalblue;
}

.card:has(img) {
  padding: 0;
}
```

__Pseudo-elements:__ These select a __part__ of an element, or create extra content with CSS. They use two colons.

```css
/* The first line / letter of a paragraph */
p::first-line { font-weight: bold; }
p::first-letter { font-size: 2em; }

/* Text the user selects with the mouse */
::selection { background-color: gold; }

/* Placeholder text inside inputs */
input::placeholder { color: #888; }

/* Insert decoration before or after an element's content */
.external-link::after {
  content: " ↗";
}
```

`::before` and `::after` create a new, invisible-by-default element inside the selected one. They only appear if you set the `content` property (even an empty string `content: ""`). They are perfect for icons and decorative details that don't belong in the HTML. We use them in the landing page for the numbered circles.

__Good habits:__

- __Prefer classes__ for styling. They are reusable and have predictable weight (Section 16).
- Avoid styling with IDs and avoid long chains such as `div.container ul li a span`. The more tied a selector is to the HTML's exact structure, the more fragile your CSS becomes.
- Keep selectors short and descriptive. `.card-title` is better than `.card > div > h3:first-child`.

---

### 16. The cascade, specificity and inheritance

Sooner or later, two rules will try to style the same property of the same element:

```css
p { color: blue; }
.intro { color: green; }
```

```html
<p class="intro">Which color am I?</p>
```

The "C" in CSS stands for __Cascading__: the set of rules that decides which declaration wins. In simplified form, the browser looks at three things, in this order:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["Two declarations target the<br/>same property of the same element"] --> B["1. Importance<br/>Is one of them marked !important?"]
    B -->|"Yes"| W1["That one wins<br/>(avoid using this)"]
    B -->|"No, tie"| C["2. Specificity<br/>Which selector is more specific?"]
    C -->|"One is more specific"| W2["The more specific selector wins"]
    C -->|"Same specificity"| D["3. Source order<br/>Which one comes later?"]
    D --> W3["The later declaration wins"]
```

__Specificity:__ Every selector has a "weight" based on what it contains. The browser compares four counters from left to right, like comparing the digits of a number:

| Column | What counts | Example |
|---|---|---|
| 1st | Inline `style` attribute | `<p style="...">` |
| 2nd | ID selectors | `#contact` |
| 3rd | Classes, attribute selectors and pseudo-classes | `.card`, `[type="email"]`, `:hover` |
| 4th | Element types and pseudo-elements | `p`, `h1`, `::before` |

The universal selector `*` and combinators (space, `>`, `+`, `~`) add nothing. Some examples:

| Selector | Specificity (inline, id, class, element) |
|---|---|
| `p` | 0, 0, 0, 1 |
| `.intro` | 0, 0, 1, 0 |
| `p.intro` | 0, 0, 1, 1 |
| `.card p` | 0, 0, 1, 1 |
| `.card .title:hover` | 0, 0, 3, 0 |
| `#contact` | 0, 1, 0, 0 |
| `#contact p.intro` | 0, 1, 1, 1 |
| `style="..."` attribute | 1, 0, 0, 0 |

So in our example `.intro` (0,0,1,0) beats `p` (0,0,0,1), and the text is __green__, no matter which rule comes first in the file. Note that one ID beats any number of classes, and one class beats any number of element names. When the specificity is equal, the rule written __later__ wins:

```css
.button { background: gray; }
.button { background: green; }  /* This one wins */
```

__`!important`:__ Adding `!important` to a declaration makes it override the normal rules.

```css
p { color: red !important; }
```

Avoid it. Once you use it, the only way to beat it is another `!important` and your stylesheet turns into a battlefield. If a rule doesn't win, inspect it in DevTools, understand why and make your selector a bit more specific or reorder your rules. (Section 27 has one of the few legitimate uses: respecting a user's "reduce motion" setting.)

__Inheritance:__ Some properties are passed down from parent to children automatically. If you set the text color on `<body>`, all the text inside takes that color without any extra rule. The properties that control text are inherited (`color`, `font-family`, `font-size`, `font-weight`, `line-height`, `text-align`, `list-style`, `cursor`, `visibility`...). The ones that control boxes are __not__ (`margin`, `padding`, `border`, `background`, `width`, `height`, `display`, `position`...), which makes sense: if a `<div>` has a border, you don't expect every paragraph inside it to get its own border.

```css
body {
  color: #333;                /* inherited by everything inside */
  border: 5px solid red;      /* NOT inherited */
}
```

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    BODY["body<br/>color: navy<br/>border: 5px solid"] -->|"color is inherited"| P["p<br/>text is navy<br/>no border"]
    P -->|"color is inherited"| S["strong<br/>text is navy<br/>no border"]
    classDef inherits fill:#d6e9ff,stroke:#1f5fa8,color:#000
    class P,S inherits
```

You can control inheritance with special keywords, usable on any property:

| Keyword | Effect |
|---|---|
| `inherit` | Use the parent's value, even for properties that normally don't inherit |
| `initial` | Use the property's default value from the CSS specification |
| `unset` | Behave as `inherit` if the property is normally inherited, otherwise as `initial` |
| `revert` | Go back to what the browser's default stylesheet says |

A common use is making links take the color of the surrounding text: `a { color: inherit; }`.

Ps. DevTools shows the cascade at work. In the *Styles* pane, rules that lost are __crossed out__, and the rules are listed from the highest priority to the lowest. Newer CSS also has a feature called cascade layers (`@layer`) to organize priorities in large projects, but you won't need it as a beginner.

---

### 17. Colors and units

__Ways to write a color:__

```css
.example {
  color: tomato;                    /* a named color (about 140 exist) */
  color: #1f7a4d;                   /* hexadecimal: #rrggbb */
  color: #1f7a4dcc;                 /* hexadecimal with transparency: #rrggbbaa */
  color: rgb(31 122 77);            /* red, green, blue: each from 0 to 255 */
  color: rgb(31 122 77 / 0.8);      /* with 80% opacity */
  color: hsl(150 60% 30%);          /* hue, saturation, lightness */
  color: hsl(150 60% 30% / 0.8);    /* with 80% opacity */
  background-color: transparent;    /* fully transparent */
}
```

- __Named colors__ such as `red`, `navy`, `tomato` or `rebeccapurple` are fine for tests and demos.
- __Hex__ is the most common format in design tools. `#rrggbb` has two hexadecimal digits (00 to ff) for red, green and blue. `#fff` is shorthand for `#ffffff` (white).
- __`rgb()`__ is the same idea with decimal numbers. The older `rgba(31, 122, 77, 0.8)` syntax with commas still works.
- __`hsl()`__ is the friendliest for humans: the __hue__ is an angle on the color wheel (0 = red, 120 = green, 240 = blue), __saturation__ is how vivid it is (0% = gray) and __lightness__ goes from black (0%) to white (100%). To make a darker version of a color, just reduce its lightness.
- __`currentColor`__ is a keyword meaning "the same as the element's text color". It's handy for borders and icons.

Ps. Tools such as the color picker in DevTools (click on a color square in the Styles pane) let you convert between these formats and show the __contrast ratio__ with the background. Text needs a contrast ratio of at least __4.5:1__ against its background to be readable for most people, according to the WCAG accessibility guidelines.

__Units:__ Many properties (`width`, `margin`, `font-size`...) need a number followed by a unit.

| Unit | Relative to | Typical use |
|---|---|---|
| `px` | A fixed "CSS pixel" | Thin borders, shadows, small details |
| `%` | The parent's value of the same property (or the container's size) | Widths, fluid layouts |
| `rem` | The root element's font size (`<html>`, 16px by default) | Font sizes, spacing, anything that should scale with the user's settings |
| `em` | The element's own font size (or the parent's, when used in `font-size`) | Spacing inside components such as buttons |
| `vw` / `vh` | 1% of the viewport's width / height | Full-screen sections, fluid type |
| `ch` | The width of the character "0" in the current font | Limiting line length (for example `max-width: 65ch`) |
| `fr` | One fraction of the free space in a Grid | Grid columns (Section 23) |
| (none) | A pure number | `line-height: 1.5`, `flex: 1` and `0` |

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    A["Which unit should I use?<br/>What should the size follow?"]
    A -->|"Nothing: always the same"| PX["px<br/>borders, shadows"]
    A -->|"The user's font size setting"| REM["rem<br/>text and spacing"]
    A -->|"This element's own text size"| EM["em<br/>padding of buttons"]
    A -->|"The parent's size"| PC["%<br/>fluid widths"]
    A -->|"The browser window"| VW["vw and vh<br/>big sections"]
```

By default browsers use a 16px root font size, so `1rem` = 16px, `1.5rem` = 24px and `0.5rem` = 8px. Many users change their browser's font size for readability, and sizes written in `rem` respect that choice, while sizes written in `px` don't. That is why `rem` is recommended for text.

__Math in CSS:__ You can calculate values with these functions:

```css
.box {
  width: calc(100% - 2rem);               /* mix different units */
  width: min(100%, 40rem);                /* the smaller of the two */
  padding: max(1rem, 3vw);                /* the larger of the two */
  font-size: clamp(1.5rem, 4vw, 3rem);    /* minimum, preferred, maximum */
}
```

`clamp(min, preferred, max)` is especially useful for text that grows with the screen but never gets too small or too big.

---

### 18. Typography and lists

Most of a web page is text, so text styling is where you get the most visual impact for the least effort.

__Font family:__ `font-family` takes a list of fonts, in order of preference. The browser uses the first one that is available on the user's device, so always end with a __generic family__ as a fallback.

```css
body {
  font-family: "Helvetica Neue", Arial, sans-serif;
}

code {
  font-family: "Courier New", Courier, monospace;
}
```

The generic families are `serif` (with small strokes at the letter ends), `sans-serif` (without them), `monospace` (every character has the same width), `cursive` and `system-ui` (the font of the user's operating system). A popular modern stack that looks native on every device and needs no download is:

```css
body {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
}
```

__Web fonts:__ If you want a font that users don't have, you can load it from a service such as Google Fonts (they give you a `<link>` to paste into your `<head>`), or download the files and declare them with `@font-face`. Fonts add to page weight, so use few families and weights.

__The text properties you will use all the time:__

| Property | What it does | Example |
|---|---|---|
| `font-size` | Size of the text | `font-size: 1.125rem;` |
| `font-weight` | Thickness: `normal` (400), `bold` (700) or 100 to 900 | `font-weight: 600;` |
| `font-style` | `normal` or `italic` | `font-style: italic;` |
| `line-height` | Height of each line. Use a unitless number | `line-height: 1.6;` |
| `text-align` | `left`, `right`, `center`, `justify` | `text-align: center;` |
| `text-decoration` | Underline, strike-through... or `none` | `text-decoration: underline;` |
| `text-transform` | `uppercase`, `lowercase`, `capitalize` | `text-transform: uppercase;` |
| `letter-spacing` | Space between letters | `letter-spacing: 0.05em;` |
| `text-shadow` | A shadow behind the text | `text-shadow: 1px 1px 2px rgb(0 0 0 / 0.3);` |
| `white-space` | How whitespace and wrapping behave | `white-space: nowrap;` |
| `text-overflow` | What to do with clipped text (used with `overflow: hidden` and `white-space: nowrap`) | `text-overflow: ellipsis;` |

```css
article {
  max-width: 65ch;         /* about 65 characters per line is easy to read */
  font-size: 1.125rem;
  line-height: 1.7;        /* 1.5 to 1.7 is comfortable for body text */
}

h1 {
  font-size: clamp(2rem, 5vw, 3.5rem);
  line-height: 1.2;        /* tighter for big headings */
}
```

__Styling links:__ Links have different states, and you can style each with a pseudo-class. Write them in this order (a handy memory aid is __L-o-V-e H-A-te__: `:link`, `:visited`, `:hover`, `:active`) so later rules don't get overridden by earlier ones, and always give keyboard users a visible `:focus-visible` style.

```css
a {
  color: royalblue;
}

a:visited {
  color: purple;
}

a:hover {
  color: darkblue;
  text-decoration: underline;
}

a:focus-visible {
  outline: 3px solid orange;
}
```

__Styling lists:__

```css
ul {
  list-style: square inside;          /* type and position of the bullets */
}

nav ul {
  list-style: none;                   /* remove bullets, common in menus */
  padding: 0;                         /* browsers indent lists with padding */
}

ol {
  list-style-type: upper-roman;       /* I, II, III... */
}
```

---

### 19. Backgrounds, borders and shadows

__Backgrounds:__

```css
.hero {
  background-color: #f2f8f4;
  background-image: url("../images/pattern.png");  /* the path is relative to the CSS file! */
  background-repeat: no-repeat;
  background-position: center;
  background-size: cover;     /* cover: fill the area, may crop. contain: fit inside, may leave gaps */
}
```

Careful with paths: in a CSS file, `url()` paths are relative to the __CSS file__, not to the HTML page. If `styles.css` is inside the `css/` folder, an image in `images/` is reached with `../images/...`.

__Gradients__ are generated images made of color transitions, so they need no files:

```css
.banner {
  background: linear-gradient(135deg, #1f7a4d, #6fcf97);       /* a diagonal gradient */
}

.spotlight {
  background: radial-gradient(circle at top right, gold, transparent 60%);
}
```

The `background` shorthand sets several properties at once, and you can layer several backgrounds separated by commas (the first is on top).

__Borders:__

```css
.card {
  border: 2px solid #d9e6dd;         /* width, style, color */
  border-bottom: 4px solid green;    /* just one side */
  border-radius: 12px;               /* rounded corners */
}

.avatar {
  border-radius: 50%;                /* a square becomes a circle */
}
```

The border styles are `solid`, `dashed`, `dotted`, `double` and `none`, among others.

__Outlines:__ An `outline` looks like a border but it __doesn't take space__ in the layout and it follows the shape of the element's focus. Browsers use it for the focus ring around links and fields, which keyboard users depend on. __Never write `outline: none` without replacing it with another clearly visible focus style.__ Use `outline-offset` to move it away from the element.

__Shadows:__

```css
.card {
  /* x-offset  y-offset  blur  spread  color */
  box-shadow: 0 4px 14px 0 rgb(0 0 0 / 0.1);
}

.field:focus {
  box-shadow: inset 0 0 0 2px royalblue;     /* inset: drawn inside the box */
}

h1 {
  text-shadow: 2px 2px 4px rgb(0 0 0 / 0.25);
}
```

You can separate several shadows with commas. Subtle, soft shadows (low opacity and a large blur) look much more refined than dark, hard ones.

__Opacity:__ `opacity: 0.5` makes the __whole element__ (including its text and children) half transparent. If you only want a translucent background, use a color with an alpha channel instead: `background-color: rgb(0 0 0 / 0.5)`.

__Images and sizing helpers:__

```css
img {
  max-width: 100%;       /* never wider than the container */
  height: auto;          /* keep the proportions */
}

.thumbnail {
  width: 100%;
  aspect-ratio: 16 / 9;  /* a box with a fixed shape */
  object-fit: cover;     /* the image fills the box and is cropped, like background-size: cover */
}
```

__The cursor:__ `cursor: pointer` shows a hand over clickable things, and `cursor: not-allowed` shows a "forbidden" sign.

---

### 20. The box model

Here is the most important idea in CSS layout: __every element on a page is a rectangular box__. A heading is a box, a paragraph is a box, even a single link or a letter inside a paragraph is a box. The __box model__ describes how the size of each box is built. From the inside out, a box has four layers:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TB
    subgraph MARGIN["MARGIN - transparent space outside the border"]
        subgraph BORDER["BORDER - the edge of the box"]
            subgraph PADDING["PADDING - space between the content and the border"]
                CONTENT["CONTENT<br/>text, images, other elements<br/>(width and height)"]
            end
        end
    end
```

| Layer | Property | What it does |
|---|---|---|
| __Content__ | `width`, `height` | The area where text and child elements are displayed |
| __Padding__ | `padding` | Space __inside__ the box, between the content and the border. It shows the element's background |
| __Border__ | `border` | A line around the padding |
| __Margin__ | `margin` | Space __outside__ the box, pushing other elements away. It is always transparent |

```css
.card {
  width: 300px;
  padding: 20px;
  border: 5px solid #1f7a4d;
  margin: 30px;
}
```

__Shorthand for the four sides:__ `padding` and `margin` accept one to four values. They always go clockwise, starting at the top (a good way to remember it is the word "TRouBLe": Top, Right, Bottom, Left).

```css
.a { padding: 10px; }                /* all four sides */
.b { padding: 10px 20px; }           /* top and bottom, then left and right */
.c { padding: 10px 20px 30px; }      /* top, left and right, bottom */
.d { padding: 10px 20px 30px 40px; } /* top, right, bottom, left */

.e { padding-top: 10px; }            /* or one side at a time */
.f { margin-inline: auto; }          /* left and right together (see below) */
```

__The two box-sizing models:__ By default, `width` sets the width of the __content only__, and the padding and border are added on top of it. The `.card` above is therefore wider than it looks:

```text
total width = width + padding-left + padding-right + border-left + border-right
            = 300   + 20           + 20            + 5           + 5
            = 350px   (plus 30px of margin on each side)
```

This is surprising and makes layouts hard to calculate (try putting two elements of `width: 50%` with some padding side by side: they won't fit). The solution is `box-sizing: border-box`, which makes `width` include padding and border, so the box is always exactly the size you wrote and the content area shrinks to make room:

| | `content-box` (default) | `border-box` (recommended) |
|---|---|---|
| `width: 300px; padding: 20px; border: 5px` | Box is __350px__ wide | Box is __300px__ wide |
| Content area | 300px | 250px |

Almost every modern project starts with this rule (Section 26):

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

__Centering a block horizontally:__ Give it a width (or max-width) and set the left and right margins to `auto`. The browser splits the free space equally.

```css
.container {
  max-width: 70rem;
  margin-inline: auto;     /* same as margin-left: auto; margin-right: auto; */
}
```

`margin-inline` and `padding-inline` ("inline" is the direction in which text flows, normally horizontal) and `margin-block` and `padding-block` (the perpendicular direction, normally vertical) are the modern shorthands for the two sides at once.

__Margin collapsing:__ When the vertical margins of two blocks touch, they don't add up: __the larger one wins__. A paragraph with `margin-bottom: 30px` followed by another with `margin-top: 20px` have 30px between them, not 50px. It doesn't happen horizontally, nor inside Flexbox and Grid containers. If you find the behavior confusing, a simple strategy is to only use `margin-bottom` (or only `margin-top`) on stacked elements, or use `gap` in a Flexbox/Grid.

__Sizing:__ besides `width` and `height` you can set limits, which are the basis of responsive design:

```css
.box {
  width: 100%;          /* fill the parent */
  max-width: 600px;     /* ...but never wider than this */
  min-height: 200px;    /* at least this tall; grows if the content needs it */
}
```

Block elements have `width: auto` by default, meaning "fill the available space", and `height: auto`, meaning "as tall as the content". It's usually best to let the height be automatic, because fixed heights make text overflow when it doesn't fit. When content is larger than its box, the `overflow` property decides what happens: `visible` (the default; it spills out), `hidden` (clipped), `scroll` (always shows scrollbars) or `auto` (scrollbars only if needed).

__The `display` property:__ It controls how a box behaves in the layout.

| Value | Behavior |
|---|---|
| `block` | Starts on a new line, fills the available width, accepts `width`, `height`, margin and padding on every side |
| `inline` | Flows within the line of text. __Ignores__ `width`, `height` and vertical margins |
| `inline-block` | Flows within the line like text, but accepts `width`, `height` and all margins and padding |
| `none` | The element is removed from the page completely (it doesn't take up space and is not read by screen readers) |
| `flex` / `grid` | Turns the element into a Flexbox or Grid container (Sections 22 and 23) |

Every element has a default `display` (for example `block` for `<div>`, `<p>`, `<h1>`, and `inline` for `<span>`, `<a>`, `<strong>`), and you can change it with CSS. A related property, `visibility: hidden`, makes an element invisible but __keeps its space__ in the layout.

__Inspecting boxes:__ Open DevTools and select an element: the *Computed* tab shows a colorful box model diagram with the exact value of each layer, and hovering over an element on the page highlights its content, padding and margin in different colors. This is the fastest way to solve spacing mysteries.

---

### 21. Normal flow, display and positioning

__Normal flow:__ If you don't tell the browser otherwise, it lays out elements in the __normal flow__: block elements stack from top to bottom, one after the other; inline elements flow from left to right within lines of text, wrapping when they reach the edge, just like words in a paragraph. Most of the time, normal flow is exactly what you want. The `position` property is for the exceptions.

| Value | Behavior |
|---|---|
| `static` | The default: normal flow. The offsets `top`, `left`... have no effect |
| `relative` | Stays in normal flow (and keeps its space), but can be shifted from its original place with `top`, `left`... It also becomes the reference point for `absolute` children |
| `absolute` | __Removed from the flow__ (others ignore it and close the gap). It's positioned relative to the nearest ancestor that is not `static`, or to the page if there is none |
| `fixed` | Removed from the flow and positioned relative to the __browser window__: it stays on screen while scrolling |
| `sticky` | Behaves as `relative` until the user scrolls to a given threshold, then it "sticks" like `fixed` (but only within its parent) |

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    Q["Do I need to move<br/>or pin an element?"] -->|"No"| S["static<br/>(the default: normal flow)"]
    Q -->|"Nudge it a little"| R["relative<br/>(also a reference point<br/>for absolute children)"]
    Q -->|"Place it over a parent"| A["absolute<br/>(out of the normal flow)"]
    Q -->|"Always visible in the window"| F["fixed"]
    Q -->|"Scrolls, then sticks"| ST["sticky"]
```

The offsets `top`, `right`, `bottom` and `left` say how far to move the element from the reference edge. `inset: 0` is a shorthand for all four at once.

__Pattern 1: a badge on a card.__ The parent is `relative` so the child's `absolute` position is measured from the parent and not from the whole page.

```css
.card {
  position: relative;          /* the reference point */
}

.card .badge {
  position: absolute;
  top: 0.5rem;
  right: 0.5rem;
}
```

__Pattern 2: a sticky header.__ It scrolls away with the page until it reaches the top, then it stays there. (We use this in the landing page project.)

```css
.site-header {
  position: sticky;
  top: 0;                      /* stick when the top reaches the top of the window */
  z-index: 10;                 /* stay above the rest of the content */
}
```

__Pattern 3: an overlay that covers its parent.__

```css
.card { position: relative; }

.card::after {
  content: "";
  position: absolute;
  inset: 0;                    /* top, right, bottom and left are all 0 */
  background-color: rgb(0 0 0 / 0.4);
}
```

__Stacking order with `z-index`:__ When positioned elements overlap, the one that comes later in the HTML is drawn on top. `z-index` changes this: a higher number is closer to the viewer. It only works on positioned elements (anything other than `static`) and on the items of Flexbox and Grid containers. Use small numbers and don't enter a race for `z-index: 99999`.

__Smooth scrolling for anchor links:__ Links like `<a href="#features">` jump to an element with that `id`. A single line of CSS makes the page glide instead of jumping, with no JavaScript. If you have a sticky header, `scroll-margin-top` adds an offset so that the target is not hidden behind it.

```css
html {
  scroll-behavior: smooth;
}

section[id] {
  scroll-margin-top: 5rem;   /* roughly the height of the sticky header */
}
```

__Floats:__ Before Flexbox and Grid existed, the `float` property was used for entire page layouts. Today it is only used for its original purpose: letting text wrap around an image (`img { float: left; margin-right: 1rem; }`). You will still see it in old code, but for layouts, use what is in the next two sections.

---

### 22. Flexbox

__Flexbox__ (the Flexible Box Layout) is a layout system for arranging items in __one dimension__: either in a row or in a column. It's perfect for menus, toolbars, button groups, rows of cards and for centering things (famously one of the hardest problems in old CSS).

You activate it with a single declaration on the __parent__ (the *flex container*). Its direct children automatically become *flex items*:

```html
<div class="row">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```

```css
.row {
  display: flex;
}
```

The items now sit side by side, instead of stacking. Flexbox thinks in terms of two axes:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    subgraph ROW["row (the default): main axis goes left to right"]
        direction LR
        R1["Item 1"] ~~~ R2["Item 2"] ~~~ R3["Item 3"]
    end
    subgraph COL["column: main axis goes top to bottom"]
        direction TB
        C1["Item 1"] ~~~ C2["Item 2"] ~~~ C3["Item 3"]
    end
    ROW ~~~ COL
```

- The __main axis__ is the direction in which items are placed (horizontal for `row`, vertical for `column`).
- The __cross axis__ is perpendicular to it.

__Properties of the container:__

| Property | What it does | Values |
|---|---|---|
| `flex-direction` | Sets the main axis | `row` (default), `row-reverse`, `column`, `column-reverse` |
| `justify-content` | Aligns items along the __main__ axis | `flex-start` (default), `center`, `flex-end`, `space-between`, `space-around`, `space-evenly` |
| `align-items` | Aligns items along the __cross__ axis | `stretch` (default), `flex-start`, `center`, `flex-end`, `baseline` |
| `flex-wrap` | Whether items may go to a new line | `nowrap` (default), `wrap` |
| `gap` | Space between items | `1rem`, `1rem 2rem` (rows, columns) |
| `align-content` | Aligns the lines when there is more than one (with `wrap`) | Same values as `justify-content` |

The relationship between `justify-content` and `align-items` and the direction trips up every beginner, so remember: they are always about the __main__ and __cross__ axes, and the direction decides which is which.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    D["flex-direction"] -->|"row (default)"| R["Main axis: horizontal<br/>Cross axis: vertical"]
    D -->|"column"| C["Main axis: vertical<br/>Cross axis: horizontal"]
    R --> RJ["justify-content: left and right<br/>align-items: up and down"]
    C --> CJ["justify-content: up and down<br/>align-items: left and right"]
```

```text
justify-content for a row of three items (the container's width is the whole line):

flex-start     |[1][2][3]                |
center         |      [1][2][3]          |
flex-end       |                [1][2][3]|
space-between  |[1]        [2]        [3]|
space-around   | [1]      [2]      [3]   |
space-evenly   |  [1]     [2]     [3]    |
```

__Properties of the items:__

| Property | What it does |
|---|---|
| `flex-grow` | How much of the __free space__ the item takes (a proportion). Default `0`: it doesn't grow |
| `flex-shrink` | How willing the item is to shrink when there isn't enough space. Default `1` |
| `flex-basis` | The item's starting size, before growing or shrinking (default `auto`: use `width` or the content size) |
| `flex` | Shorthand for `flex-grow flex-shrink flex-basis`. `flex: 1` is the most common value: "share the free space equally" |
| `align-self` | Overrides `align-items` for one item |
| `order` | Changes the visual order (default `0`). Use carefully, since keyboard order doesn't change |

__How the free space is shared:__ Suppose a container is 600px wide with three items with `flex-basis: 100px`. The items use 300px, so there are 300px of free space. If all have `flex-grow: 1`, each gets 100px more, so 200px each. If the grow factors are 1, 2 and 1 (a total of 4), the free space is divided in quarters:

```text
item 1: 100 + 300 x 1/4 = 175px
item 2: 100 + 300 x 2/4 = 250px
item 3: 100 + 300 x 1/4 = 175px      total = 600px
```

__Recipes you will use all the time:__

__1. A navigation bar:__ logo on the left, links on the right.

```css
.navbar {
  display: flex;
  align-items: center;             /* vertically centered */
  justify-content: space-between;  /* first item left, last item right */
  gap: 1rem;
}
```

__2. Perfect centering__ horizontally and vertically:

```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;               /* as tall as the window */
}
```

__3. Pushing one item away__ with an automatic margin: in a flex container, `margin-left: auto` takes all the free space to the left of the item, pushing it to the end.

```css
.toolbar .logout {
  margin-left: auto;
}
```

__4. A row of cards that wraps__ to the next line when it's too narrow:

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.cards .card {
  flex: 1 1 250px;   /* grow, shrink, and start from 250px */
}
```

__5. A footer that sticks to the bottom__ even when the page has little content:

```css
body {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

main {
  flex: 1;           /* takes all the remaining height */
}
```

__Common mistakes:__ Putting `display: flex` on the item instead of on the parent; expecting `justify-content` to work vertically in a row; forgetting that only __direct children__ become flex items; and not using `gap` (it is much cleaner than margins on the items).

---

### 23. CSS Grid

If Flexbox is for lines, __CSS Grid__ is for __two dimensions__: rows *and* columns at the same time. It's the right tool for page layouts, galleries and any design where things need to line up both horizontally and vertically.

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;   /* three equal columns */
  gap: 1rem;                            /* space between rows and columns */
}
```

```html
<div class="grid">
  <div>1</div> <div>2</div> <div>3</div>
  <div>4</div> <div>5</div> <div>6</div>
</div>
```

The six children automatically fill the cells, row after row. The new unit __`fr`__ means "one fraction of the available space": `1fr 2fr` makes the second column twice as wide as the first, and mixed values are allowed (`200px 1fr` is a fixed sidebar and a flexible main area).

__Defining the grid:__

```css
.grid {
  display: grid;

  grid-template-columns: repeat(3, 1fr);       /* same as 1fr 1fr 1fr */
  grid-template-columns: 250px 1fr;            /* fixed + flexible */
  grid-template-columns: repeat(3, minmax(0, 1fr));  /* equal columns that never overflow */

  grid-template-rows: auto 1fr auto;           /* header, content, footer */
  grid-auto-rows: minmax(100px, auto);         /* the size of rows created automatically */

  gap: 1rem 2rem;                              /* row gap, column gap */
}
```

`minmax(min, max)` defines a size range, and `repeat(count, size)` avoids repetition.

__A responsive grid with no media queries.__ This is one of the most useful lines in CSS:

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1rem;
}
```

It says: "create as many columns as fit, each at least 16rem wide, sharing the leftover space equally". On a phone you get one column, on a tablet two, on a desktop three or four, with no media queries. We use it in the landing page.

__Placing items:__ Grid lines are numbered starting from 1 (note that there is one more line than there are tracks):

```text
         line 1    line 2    line 3    line 4
  line 1 ┌─────────┬─────────┬─────────┐
         │    1    │    2    │    3    │
  line 2 ├─────────┼─────────┼─────────┤
         │    4    │    5    │    6    │
  line 3 └─────────┴─────────┴─────────┘
```

```css
.featured {
  grid-column: 1 / 3;      /* from column line 1 to line 3: covers 2 columns */
  grid-column: span 2;     /* or simply: "span 2 columns" */
  grid-row: span 2;        /* and the item can span rows, too */
}
```

__Named areas:__ For page layouts, you can literally draw the layout in CSS:

```css
.page {
  display: grid;
  grid-template-columns: 220px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header  header"
    "sidebar main"
    "footer  footer";
  min-height: 100vh;
  gap: 1rem;
}

.page > header { grid-area: header; }
.page > aside  { grid-area: sidebar; }
.page > main   { grid-area: main; }
.page > footer { grid-area: footer; }
```

To make it responsive, redefine the areas in a media query (Section 24), for example with a single column on phones: `grid-template-areas: "header" "main" "sidebar" "footer";`.

__Aligning:__ Alignment properties work much like in Flexbox. `justify-items` and `align-items` align the content __inside each cell__ (horizontally and vertically), `justify-content` and `align-content` position the __whole grid__ inside the container when there is extra space, and `justify-self` and `align-self` override it for one item. The shorthand `place-items: center` centers items in their cells, and a neat trick for centering a single thing is `display: grid; place-items: center;`.

__Flexbox or Grid?__ They are not rivals: use both, together.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    Q["What are you laying out?"] --> A{"Rows AND columns<br/>that must line up?"}
    A -->|"Yes: a page, a gallery,<br/>a dashboard"| G["Use CSS Grid"]
    A -->|"No: a single line of items<br/>(menu, buttons, toolbar)"| F["Use Flexbox"]
    G --> N["Inside each grid cell, use<br/>Flexbox for the small parts"]
    F --> N
```

| | Flexbox | Grid |
|---|---|---|
| Dimensions | One at a time (row __or__ column) | Two (rows __and__ columns) |
| Starts from | The content: items decide how much space they need | The layout: you define tracks, items fit into them |
| Best for | Components: navbars, button groups, centering | Page layouts, galleries, cards that line up |
| Wrapping | `flex-wrap` makes rows, but items in different rows don't line up | Rows and columns always align |

---

### 24. Responsive design and media queries

People visit your pages on phones, tablets, laptops and giant monitors. __Responsive design__ means building pages that adapt to any screen, rather than building a separate site for each one. It rests on three ideas:

1. __The viewport meta tag__ (Section 8) so phones render at their real width.
2. __Flexible layouts and media:__ use `%`, `rem`, `max-width`, Flexbox and Grid rather than fixed pixel sizes, and make images shrink to fit:

```css
img {
  max-width: 100%;
  height: auto;
}
```

3. __Media queries:__ rules that only apply when a condition is true, such as the screen being wider than a certain value.

```css
/* Applies only when the viewport is at least 768px wide */
@media (min-width: 768px) {
  .sidebar {
    display: block;
  }
}
```

__Mobile-first:__ The recommended approach is to write the styles for the __smallest__ screen first (which are usually the simplest: a single column) and then use `min-width` queries to add enhancements as the screen gets bigger. It leads to less code, a faster experience on phones and fewer overrides.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    S["Base styles<br/>small screens<br/>1 column"] -->|"min-width: 600px"| M["Medium screens<br/>2 columns"]
    M -->|"min-width: 900px"| L["Large screens<br/>3 columns"]
```

```css
/* Mobile first: one column by default */
.features {
  display: grid;
  gap: 1rem;
}

/* From 600px up: two columns */
@media (min-width: 600px) {
  .features {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* From 900px up: three columns */
@media (min-width: 900px) {
  .features {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

__Choosing breakpoints:__ There is no magic list of device sizes. A practical approach is to resize your browser window and add a breakpoint where *your content* starts to look bad. As a starting point, 600px, 768px, 1024px and 1200px are common.

__Other conditions you can test:__

```css
/* A range */
@media (min-width: 600px) and (max-width: 899px) { ... }

/* The user prefers a dark color scheme (set in their operating system) */
@media (prefers-color-scheme: dark) {
  body { background-color: #111; color: #eee; }
}

/* The user asked the system to reduce motion */
@media (prefers-reduced-motion: reduce) { ... }

/* Printing */
@media print {
  nav { display: none; }
}
```

__Responsive techniques that need no media query at all:__ `clamp()` for fluid text (Section 17), `repeat(auto-fit, minmax(...))` for grids (Section 23), `flex-wrap: wrap` with `flex-basis` for rows of cards (Section 22), and `max-width` with `margin-inline: auto` for containers (Section 20). Use media queries for the bigger structural changes.

__Testing:__ In DevTools, open the *device toolbar* (`Ctrl + Shift + M`) to pick a phone model or drag the viewport edges. It's a good approximation, but also try your page on a real phone if you can. Newer CSS also supports *container queries* (`@container`), which let a component adapt to the width of its container rather than the window. It is a great topic to explore after this tutorial.

---

### 25. Transitions, transforms and animations

CSS can animate things on its own, with no JavaScript. There are two tools: __transitions__ (smoothly change from one state to another when something happens, such as hovering) and __keyframe animations__ (a sequence of steps that can run on their own). We'll use both lightly: animation is seasoning, not the main dish.

__Transitions:__ Without a transition, a hover effect changes instantly. With one, the browser calculates all the in-between frames.

```css
.button {
  background-color: #1f7a4d;
  transition: background-color 0.3s ease;
}

.button:hover {
  background-color: #155c39;
}
```

The `transition` shorthand takes the property to animate, the duration, the timing function and (optionally) a delay: `transition: property duration timing-function delay`. List several transitions separated by commas.

```css
.card {
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}
```

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    N["Normal state<br/>color: green"] -->|"mouse enters (0.3s)"| H["Hover state<br/>color: dark green"]
    H -->|"mouse leaves (0.3s)"| N
```

The transition is declared on the __normal__ state, so it works in both directions. The common timing functions are `ease` (the default: starts slow, speeds up and slows down at the end), `linear` (constant speed), `ease-in`, `ease-out` and `ease-in-out`. Not every property can be animated: numbers and colors can (`opacity`, `width`, `background-color`, `transform`...), but `display` can't. Avoid `transition: all`, because it animates things you didn't plan on.

__Transforms:__ The `transform` property moves, rotates and resizes an element __visually__, without affecting the layout (the other elements don't move, because the browser still reserves the original space). This makes it perfect for animation.

```css
.a { transform: translateX(20px); }      /* move 20px to the right */
.b { transform: translateY(-4px); }      /* move 4px up */
.c { transform: scale(1.1); }            /* 10% bigger */
.d { transform: rotate(15deg); }         /* turn clockwise */
.e { transform: translateY(-4px) scale(1.05); }   /* several transforms, applied in order */
```

A typical "lift" effect on hover:

```css
.card {
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 10px 24px rgb(0 0 0 / 0.15);
}
```

__Keyframe animations:__ When you need something to run automatically, or with several steps, you define the steps with `@keyframes` and attach them with the `animation` property.

```css
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero h1 {
  animation: fade-up 0.7s ease-out both;
}
```

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart LR
    F["from (0%)<br/>invisible<br/>24px lower"] -->|"0.7s, ease-out"| T["to (100%)<br/>visible<br/>in place"]
```

You can have as many steps as you like using percentages (`0%`, `50%`, `100%`):

```css
@keyframes float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-12px);
  }
}

.illustration {
  animation: float 5s ease-in-out infinite;
}
```

The animation shorthand takes: `animation: name duration timing-function delay iteration-count direction fill-mode`. The most useful settings are:

| Property | What it does | Example |
|---|---|---|
| `animation-name` | The name of the `@keyframes` | `fade-up` |
| `animation-duration` | How long one cycle takes | `0.7s` |
| `animation-timing-function` | The pace | `ease-out` |
| `animation-delay` | Wait before starting | `0.2s` (stagger items using different delays) |
| `animation-iteration-count` | How many times | `3` or `infinite` |
| `animation-direction` | Play forward, backward or alternate | `alternate` goes back and forth |
| `animation-fill-mode` | What styles apply before/after | `both` applies the first step during the delay and keeps the last one at the end |

A classic loading spinner is just an element that rotates forever:

```css
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.spinner {
  width: 2.5rem;
  height: 2.5rem;
  border: 4px solid #d9e6dd;
  border-top-color: #1f7a4d;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}
```

__Performance:__ Remember the rendering steps from Section 5. Animating `transform` and `opacity` lets the browser skip the expensive layout and paint steps, so it is smooth even on weak phones. Animating `width`, `height`, `margin` or `top` forces the browser to recalculate the layout on every frame. Prefer `transform` whenever you can.

__Accessibility:__ Motion can make some people feel unwell. Operating systems have a "reduce motion" setting that you can honor with a media query. Also keep animations short and subtle, never flash content more than three times per second, and don't use motion as the only way to communicate something.

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation: none !important;
    transition: none !important;
  }
}
```

---

### 26. Custom properties and organizing your CSS

__Custom properties__ (also called __CSS variables__) let you store a value once and reuse it everywhere. Their names start with two hyphens. They are defined in a rule, usually on `:root` (the same as `<html>`, so they are available to the whole page), and used with the `var()` function.

```css
:root {
  --color-primary: #1f7a4d;
  --space-md: 1rem;
  --radius: 0.75rem;
}

.button {
  background-color: var(--color-primary);
  padding: var(--space-md);
  border-radius: var(--radius);
}

.card {
  border: 2px solid var(--color-primary);
  border-radius: var(--radius);
}
```

Want to change the main color of the whole site? Edit one line. Custom properties follow the cascade and are inherited, so you can also __redefine__ them in a smaller scope, such as a dark section or a media query:

```css
.dark-section {
  --color-text: #ffffff;
  --color-bg: #111111;
  background-color: var(--color-bg);
  color: var(--color-text);
}

@media (prefers-color-scheme: dark) {
  :root {
    --color-text: #f2f2f2;
    --color-bg: #111111;
  }
}
```

`var()` accepts a fallback value for when the variable doesn't exist: `var(--color-accent, orange)`.

__A small, modern reset:__ Remember the user agent stylesheet (Section 4)? Many projects begin with a few lines to remove the most annoying inconsistencies:

```css
*,
*::before,
*::after {
  box-sizing: border-box;      /* width includes padding and border */
}

body,
h1,
h2,
h3,
p,
ul,
ol {
  margin: 0;                   /* we choose the spacing ourselves */
}

img {
  display: block;
  max-width: 100%;             /* images never overflow their container */
  height: auto;
}

button,
input,
textarea,
select {
  font: inherit;               /* form controls use the page font, not their own */
}
```

__Organizing a stylesheet:__ As a project grows, a clear order helps. A common arrangement runs from the most general to the most specific, and from small screens to large ones:

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["1. Custom properties<br/>colors, spacing, fonts"] --> B["2. Reset and base<br/>body, headings, links"]
    B --> C["3. Layout helpers<br/>container, sections"]
    C --> D["4. Components<br/>buttons, cards, forms"]
    D --> E["5. Page sections<br/>header, hero, footer"]
    E --> F["6. Motion and<br/>special media queries"]
```

__Good habits:__

- Use a comment banner to divide your file into sections, so you can find things quickly.
- Name classes after __what things are__, not how they look: `.card-title`, not `.big-green-text`. Use hyphens: `.main-nav`.
- Build small reusable pieces, called components (a `.button`, a `.card`), and combine them with modifier classes: `.button .button-primary`. A popular naming convention for that is __BEM__: `.card` (the block), `.card__title` (an element inside it), `.card--featured` (a variation).
- Don't repeat yourself: if a value appears many times, make it a custom property.
- Avoid `!important`, long selector chains and styling by ID.
- Native CSS __nesting__ now works in all modern browsers, allowing you to write `.card { padding: 1rem; &:hover { ... } .title { ... } }` instead of repeating the selector. It's a nice quality-of-life feature to try later.

---

### 27. Project: building a landing page (no JavaScript)

Time to put everything together. We'll build a complete, responsive landing page for a fictional product called __Sprout__, a plant-care app, using only HTML and CSS. A __landing page__ is a single page whose goal is to present a product and make visitors take an action (here, joining a waiting list).

![The finished Sprout landing page](img/landing-page-preview.png)

The finished project lives in the [landing-page](landing-page) folder of this repository. Open `landing-page/index.html` in your browser to see the end result, but don't copy it: the idea is for you to type it, step by step, in a new folder of your own, and to experiment along the way.

__What you will practice:__ the document structure and semantic elements (Sections 8 and 11), links, images and paths (Section 10), forms and `<details>` (Section 12), selectors and the cascade (Sections 15 and 16), colors, units and typography (Sections 17 to 19), the box model (Section 20), positioning (Section 21), Flexbox (Section 22), Grid (Section 23), media queries (Section 24), transitions and animations (Section 25) and custom properties (Section 26).

#### Step 1 - Plan before you code

Professionals never start with the code. Spend five minutes deciding __what goes on the page, in what order__ and __how it should look__.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    H["Header<br/>logo, 3 links, a button<br/>(stays visible while scrolling)"] --> HE["Hero<br/>headline, short text, 2 buttons<br/>and an illustration"]
    HE --> F["Features<br/>6 cards in a grid"]
    F --> HW["How it works<br/>3 numbered steps"]
    HW --> FAQ["FAQ<br/>4 questions that open and close"]
    FAQ --> CTA["Call to action<br/>an email form"]
    CTA --> FT["Footer<br/>copyright and links"]
```

__The look:__ we want it friendly, green and airy. We'll decide the main values now and store them as custom properties (Section 26) so they are easy to change later:

| Token | Value | Used for |
|---|---|---|
| `--color-primary` | `#1f7a4d` | Buttons, links, logo, the call to action background |
| `--color-primary-dark` | `#155c39` | Hover state of primary buttons |
| `--color-accent` | `#f6c445` | The main button of the call to action |
| `--color-surface` | `#f2f8f4` | Cards, and alternating section backgrounds |
| `--color-text` / `--color-muted` | `#1b2a22` / `#55665c` | Normal text / secondary text |
| `--color-border` | `#d9e6dd` | Thin borders |
| Font | The system font stack | No downloads: it loads instantly and looks native on each device |
| Spacing | `0.5rem`, `1rem`, `2rem`, `4rem` | A small, consistent scale |

__What we'll use where:__

| Section | Main technique |
|---|---|
| Header | Flexbox, `position: sticky` |
| Hero | Grid for two columns, Flexbox for the text, `clamp()` for the headline |
| Features | Grid with `auto-fit` and `minmax()` |
| How it works | CSS counters, `::before`, absolute positioning |
| FAQ | The `<details>` element styled with pseudo-elements |
| Call to action | A Flexbox form, `:focus-visible` |
| Everything | Mobile-first media queries, transitions and keyframe animations |

Ps. The colors were chosen with accessibility in mind: the white text on the primary green has a contrast ratio of about 5.3:1, comfortably above the 4.5:1 recommended minimum (Section 17).

#### Step 2 - Create the folder and files

Create the following structure (the names and folders follow the rules of Section 2):

```text
landing-page/
├── index.html
├── css/
│   └── styles.css
└── images/
    ├── hero.svg
    └── favicon.svg
```

Create `index.html` and `css/styles.css` as empty files. The two images are SVG files, which are actually text files describing shapes. Copy them from the [landing-page/images](landing-page/images) folder of this repository (open them in your editor if you are curious: SVG is just markup, like HTML).

#### Step 3 - The HTML skeleton

Start with the document skeleton from Section 8, plus the landmark elements from Section 11. Everything visible is in `<body>`, in the same order as our plan:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta
      name="description"
      content="Sprout reminds you when to water, feed and move your plants. Plant care made simple for beginners."
    />
    <title>Sprout – Plant care made simple</title>
    <link rel="icon" href="images/favicon.svg" type="image/svg+xml" />
    <link rel="stylesheet" href="css/styles.css" />
  </head>
  <body>
    <header class="site-header">
      <!-- Logo, navigation and button -->
    </header>

    <main>
      <section class="hero"><!-- Headline and illustration --></section>
      <section class="section" id="features"><!-- 6 feature cards --></section>
      <section class="section how" id="how-it-works"><!-- 3 steps --></section>
      <section class="section" id="faq"><!-- Questions --></section>
      <section class="cta" id="get-started"><!-- Email form --></section>
    </main>

    <footer class="site-footer">
      <!-- Copyright and links -->
    </footer>
  </body>
</html>
```

A few decisions worth noting:

- The `<head>` has a unique `<title>`, a `description`, the tab icon (`rel="icon"`) and the link to our stylesheet. The path `css/styles.css` is relative to `index.html` (Section 10).
- Everything is inside either `<header>`, `<main>` or `<footer>`, so screen reader users can jump straight to the main content. There is only one `<main>`.
- Each `<section>` has an `id`. The navigation links will use it (`href="#features"`) to jump to the section. The `class` values are the hooks that our CSS will use later.

#### Step 4 - Write the content in HTML

Now fill in each part. We write __only__ HTML here, thinking about meaning and structure, not looks.

__The header:__ a logo link, the main navigation (a list of links, since that is what a menu is) and a button-like link. `aria-label="Main"` gives the `<nav>` a name, which is useful when a page has more than one (we'll have another in the footer). The `#top` link is a special value that scrolls to the top of the page.

```html
<header class="site-header">
  <div class="container header-inner">
    <a class="logo" href="#top">🌱 Sprout</a>

    <nav aria-label="Main">
      <ul class="nav-list">
        <li><a href="#features">Features</a></li>
        <li><a href="#how-it-works">How it works</a></li>
        <li><a href="#faq">FAQ</a></li>
      </ul>
    </nav>

    <a class="button button-primary" href="#get-started">Get started</a>
  </div>
</header>
```

__The hero:__ the first thing visitors see. It has a single `<h1>`, a short paragraph, two links to other parts of the page and an image. The image has meaningful `alt` text, and `width` and `height` so that the browser reserves its space (Section 10). The `<div>` elements are plain wrappers that we need to layout the page with CSS.

```html
<section class="hero">
  <div class="container hero-inner">
    <div class="hero-text">
      <p class="eyebrow">Plant care made simple</p>
      <h1>Keep every plant happy, effortlessly.</h1>
      <p class="hero-lead">
        Sprout reminds you when to water, feed and move your plants, so
        you can enjoy the green without the guesswork.
      </p>
      <div class="hero-actions">
        <a class="button button-primary" href="#get-started"
          >Get started free</a
        >
        <a class="button button-secondary" href="#how-it-works"
          >See how it works</a
        >
      </div>
    </div>

    <img
      class="hero-image"
      src="images/hero.svg"
      alt="A leafy plant growing in a terracotta pot, with a sun in the corner"
      width="480"
      height="420"
    />
  </div>
</section>
```

__The features:__ a heading, an introductory paragraph and a list of six cards. We use a list (`<ul>`) because the cards are a set of equivalent items. The emoji are decorative, so `aria-hidden="true"` tells screen readers to skip them.

```html
<section class="section" id="features">
  <div class="container">
    <h2 class="section-title">Everything your plants need</h2>
    <p class="section-intro">
      Six small helpers that turn plant care from a chore into a habit.
    </p>

    <ul class="feature-grid">
      <li class="card">
        <span class="card-icon" aria-hidden="true">💧</span>
        <h3>Watering reminders</h3>
        <p>Get a gentle nudge exactly when each plant is thirsty.</p>
      </li>
      <li class="card">
        <span class="card-icon" aria-hidden="true">☀️</span>
        <h3>Light guide</h3>
        <p>Find out which spot in your home gives every plant the right light.</p>
      </li>
      <li class="card">
        <span class="card-icon" aria-hidden="true">🪴</span>
        <h3>Plant library</h3>
        <p>Browse care sheets for hundreds of common houseplants.</p>
      </li>
      <li class="card">
        <span class="card-icon" aria-hidden="true">📅</span>
        <h3>Care calendar</h3>
        <p>See watering, feeding and repotting tasks for the whole week.</p>
      </li>
      <li class="card">
        <span class="card-icon" aria-hidden="true">🩺</span>
        <h3>Problem finder</h3>
        <p>Yellow leaves? Answer a few questions and get a likely cause.</p>
      </li>
      <li class="card">
        <span class="card-icon" aria-hidden="true">🌍</span>
        <h3>Friendly community</h3>
        <p>Ask questions and share photos with fellow plant lovers.</p>
      </li>
    </ul>
  </div>
</section>
```

__How it works:__ the steps happen in a fixed order, so the right element is an __ordered list__ (`<ol>`). We'll turn the automatic numbers into big colored circles with CSS later.

```html
<section class="section how" id="how-it-works">
  <div class="container">
    <h2 class="section-title">Up and growing in three steps</h2>
    <p class="section-intro">No experience needed. Seriously.</p>

    <ol class="steps">
      <li>
        <h3>Add your plants</h3>
        <p>Pick them from our library or snap a photo to identify them.</p>
      </li>
      <li>
        <h3>Get a care plan</h3>
        <p>Sprout builds a simple schedule that fits your home and routine.</p>
      </li>
      <li>
        <h3>Watch them thrive</h3>
        <p>Follow the reminders and enjoy healthier, happier plants.</p>
      </li>
    </ol>
  </div>
</section>
```

__The FAQ:__ four `<details>` elements. Clicking a `<summary>` opens and closes its question, and the browser does all of the work: no JavaScript and keyboard support included.

```html
<section class="section" id="faq">
  <div class="container">
    <h2 class="section-title">Frequently asked questions</h2>

    <div class="faq-list">
      <details class="faq-item">
        <summary>Is Sprout really free?</summary>
        <p>
          Yes. The core features are free forever. You can upgrade later
          if you want extras such as unlimited plants.
        </p>
      </details>
      <details class="faq-item">
        <summary>Do I need to be a plant expert?</summary>
        <p>
          Not at all. Sprout was designed for beginners and explains
          everything in plain language.
        </p>
      </details>
      <details class="faq-item">
        <summary>Which devices does Sprout work on?</summary>
        <p>
          Any phone, tablet or computer with a modern web browser. There
          is nothing to install.
        </p>
      </details>
      <details class="faq-item">
        <summary>Can I use it for outdoor plants?</summary>
        <p>
          Of course. Add balcony pots and garden beds, and Sprout will
          adjust its advice to the weather in your area.
        </p>
      </details>
    </div>
  </div>
</section>
```

__The call to action with a form:__ every field has a `<label>` connected by `for` and `id` (Section 12). The label is hidden visually with a class, because the placeholder explains the field to sighted users, but it stays available to screen readers. `type="email"` and `required` give us free validation. The form has `action="#"` because there is no server to receive the data, which the note below the form says honestly.

```html
<section class="cta" id="get-started">
  <div class="container cta-inner">
    <h2>Ready to start growing?</h2>
    <p>Join the waiting list and we will email you when Sprout launches.</p>

    <form class="signup" action="#" method="get">
      <label class="visually-hidden" for="email">Email address</label>
      <input
        type="email"
        id="email"
        name="email"
        placeholder="you@example.com"
        required
      />
      <button class="button button-accent" type="submit">Notify me</button>
    </form>

    <p class="form-note">
      This is a demo form: it does not send your email anywhere.
    </p>
  </div>
</section>
```

__The footer:__ the copyright and a second navigation.

```html
<footer class="site-footer">
  <div class="container footer-inner">
    <p>© 2026 Sprout. A fictional product made for learning HTML and CSS.</p>

    <nav aria-label="Footer">
      <ul class="footer-links">
        <li><a href="#features">Features</a></li>
        <li><a href="#how-it-works">How it works</a></li>
        <li><a href="#faq">FAQ</a></li>
      </ul>
    </nav>
  </div>
</footer>
```

Open `index.html` in your browser. It looks plain: black text on white, blue links, the browser's default look (the user agent stylesheet, Section 4). But look at what already works: you can read everything in a sensible order, the links jump to the right sections, the FAQ opens and closes, and the form checks the email. __That is the sign of a good HTML foundation__, and it's the reason we write the HTML first. (The CSS file is still empty, so it makes no difference yet.)

#### Step 5 - Design tokens, reset and base styles

Open `css/styles.css`. We begin with a comment that names the file, and the custom properties from our plan. Everything else will refer to them with `var()`. Comments such as these banners (`/* ... */`) divide the file into sections, which makes it easy to find things later.

```css
/* ==========================================================================
   Sprout landing page
   ========================================================================== */

/* 1. Design tokens (custom properties)
   ========================================================================== */
:root {
  --color-primary: #1f7a4d;
  --color-primary-dark: #155c39;
  --color-accent: #f6c445;
  --color-accent-dark: #e5b02e;
  --color-bg: #ffffff;
  --color-surface: #f2f8f4;
  --color-text: #1b2a22;
  --color-muted: #55665c;
  --color-border: #d9e6dd;

  --font-body: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue",
    Arial, sans-serif;

  --radius: 0.75rem;
  --shadow: 0 4px 14px rgb(27 42 34 / 0.08);

  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 2rem;
  --space-xl: 4rem;

  --container-width: 70rem;
}
```

Then a reset and the base styles for the whole page (Section 26). Here we apply `box-sizing: border-box`, remove the default margins that we'll manage ourselves, choose the font, text color and line height for the entire page, make images flexible, and define a clear focus outline for keyboard users. `scroll-behavior: smooth` makes the anchor links glide.

```css
/* 2. Reset and base styles
   ========================================================================== */
*,
*::before,
*::after {
  box-sizing: border-box;
}

body,
h1,
h2,
h3,
p,
ul,
ol {
  margin: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: var(--font-body);
  line-height: 1.6;
  color: var(--color-text);
  background-color: var(--color-bg);
}

h1,
h2,
h3 {
  line-height: 1.2;
}

img {
  display: block;
  max-width: 100%;
  height: auto;
}

a {
  color: var(--color-primary);
}

:focus-visible {
  outline: 3px solid var(--color-primary);
  outline-offset: 3px;
}
```

Save and refresh. The page now has a font, comfortable spacing between lines and no more surprise margins. A good sign: even the images are already protected from overflowing.

Ps. Colors and spacing are no longer typed as raw values in each rule. Using `var(--color-primary)` everywhere makes the page easy to restyle: change the one value in `:root` and every button, link and background updates.

#### Step 6 - Layout helpers and buttons

Three small, reusable helpers and the button component.

```css
/* 3. Layout helpers
   ========================================================================== */
.container {
  width: min(100% - 2rem, var(--container-width));
  margin-inline: auto;
}

.section {
  padding-block: var(--space-xl);
  scroll-margin-top: 5rem;
}

.section-title {
  font-size: clamp(1.75rem, 4vw, 2.5rem);
  text-align: center;
}

.section-intro {
  max-width: 40rem;
  margin: var(--space-sm) auto var(--space-lg);
  text-align: center;
  color: var(--color-muted);
}

.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
```

- `.container` is the centered column used by every section. `width: min(100% - 2rem, 70rem)` means "the full width minus 1rem of breathing room on each side, but never wider than 70rem". With `margin-inline: auto`, it's centered and responsive without any media queries.
- `.section` adds vertical padding to the content sections, and `scroll-margin-top` keeps the section heading from hiding under the sticky header when we jump to it.
- `.section-title` uses `clamp()` for fluid text, and `.section-intro` is a centered, narrower paragraph in a softer color.
- `.visually-hidden` is a well-known utility: it removes an element from view but keeps it available to screen readers. We use it for the form label.

Now the buttons. A `.button` has the shared shape, and a modifier class chooses the color scheme (`.button-primary`, `.button-secondary`, `.button-accent`), following the naming ideas of Section 26. Notice that it works on `<a>` and `<button>` alike, because we set `font: inherit` (form controls ignore the page font by default) and `display: inline-block` so that padding and the border radius apply properly.

```css
/* 4. Buttons
   ========================================================================== */
.button {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  border: 2px solid transparent;
  border-radius: 999px;
  font: inherit;
  font-weight: 600;
  text-decoration: none;
  text-align: center;
  cursor: pointer;
}

.button-primary {
  background-color: var(--color-primary);
  color: #ffffff;
}

.button-primary:hover {
  background-color: var(--color-primary-dark);
}

.button-secondary {
  border-color: var(--color-primary);
  color: var(--color-primary);
}

.button-secondary:hover {
  background-color: var(--color-surface);
}

.button-accent {
  background-color: var(--color-accent);
  color: var(--color-text);
}

.button-accent:hover {
  background-color: var(--color-accent-dark);
}
```

#### Step 7 - Header and navigation

The header is a Flexbox row: the logo on the left, the links in the middle and the button on the right. `justify-content: space-between` distributes them, and `align-items: center` keeps them aligned vertically. `position: sticky; top: 0` keeps the header at the top of the window as the page scrolls, and `z-index` keeps it above the content that slides underneath.

On narrow screens we hide the link list with `display: none`, because it wouldn't fit next to the logo and button. The media query shows it again from 700px upwards. (A mobile menu that opens and closes is normally done with JavaScript, so we skip it. The page is short, and the main "Get started" button remains visible.)

```css
/* 5. Header and navigation
   ========================================================================== */
.site-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background-color: rgb(255 255 255 / 0.95);
  border-bottom: 1px solid var(--color-border);
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-md);
  padding-block: 0.75rem;
}

.logo {
  font-size: 1.25rem;
  font-weight: 700;
  text-decoration: none;
  color: var(--color-primary);
}

.nav-list {
  display: none;
  gap: var(--space-lg);
  padding: 0;
  list-style: none;
}

.nav-list a {
  color: var(--color-text);
  font-weight: 500;
  text-decoration: none;
}

.nav-list a:hover {
  color: var(--color-primary);
  text-decoration: underline;
}

@media (min-width: 700px) {
  .nav-list {
    display: flex;
  }
}
```

Save and look at the page. It's starting to look like a website. Resize the window across the 700px mark and watch the links appear and disappear.

#### Step 8 - The hero

The hero is built with __both__ layout systems, each doing what it does best:

- `.hero-inner` is a __Grid__. On mobile it has a single column (the text, then the image), and from 800px it becomes two columns with `grid-template-columns: 1.1fr 0.9fr`.
- `.hero-text` is a __Flexbox column__ that stacks the paragraph, heading and buttons with an even `gap`. `align-items: flex-start` stops the buttons from stretching to the full width.
- `.hero-actions` is a Flexbox row that wraps (`flex-wrap`) if there isn't room for both buttons.
- The headline uses `clamp()`, so it grows between 2.25rem and 3.5rem depending on the window width.
- `.eyebrow` is the small uppercase line above the title, styled with `letter-spacing` and `text-transform`.

```css
/* 6. Hero
   ========================================================================== */
.hero {
  padding-block: var(--space-xl);
  background: linear-gradient(180deg, var(--color-surface), var(--color-bg));
}

.hero-inner {
  display: grid;
  align-items: center;
  gap: var(--space-lg);
}

.hero-text {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: var(--space-md);
}

.eyebrow {
  font-size: 0.875rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--color-primary);
}

.hero h1 {
  font-size: clamp(2.25rem, 6vw, 3.5rem);
}

.hero-lead {
  max-width: 36rem;
  font-size: 1.125rem;
  color: var(--color-muted);
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-md);
}

.hero-image {
  width: 100%;
  max-width: 30rem;
  margin-inline: auto;
}

@media (min-width: 800px) {
  .hero-inner {
    grid-template-columns: 1.1fr 0.9fr;
  }
}
```

#### Step 9 - The features grid

This is the line from Section 23 that makes a responsive grid with no media queries: `repeat(auto-fit, minmax(18rem, 1fr))` creates as many columns of at least 18rem as fit in the container. With our 70rem container you get three columns on a desktop, two on a tablet and one on a phone. The cards are boxes with padding, a border, rounded corners and a soft shadow (Sections 19 and 20). `.card-icon` uses `display: grid` and `place-items: center` to center the emoji inside a white circle (`border-radius: 50%`).

```css
/* 7. Features
   ========================================================================== */
.feature-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(18rem, 1fr));
  gap: var(--space-md);
  padding: 0;
  list-style: none;
}

.card {
  padding: var(--space-lg) 1.5rem;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}

.card-icon {
  display: grid;
  place-items: center;
  width: 3rem;
  height: 3rem;
  margin-bottom: var(--space-md);
  font-size: 1.5rem;
  background-color: #ffffff;
  border-radius: 50%;
}

.card h3 {
  margin-bottom: var(--space-sm);
  font-size: 1.25rem;
}

.card p {
  color: var(--color-muted);
}
```

#### Step 10 - How it works

Here we use two CSS features that we haven't met yet (a bonus!). A __counter__ keeps track of the number of items: `counter-reset` starts it on the list, `counter-increment` adds one for each `<li>`, and `counter(step)` prints the value. We print it in a `::before` pseudo-element (Section 15), which we draw as a green circle with `position: absolute` in the top-left corner of its `<li>` (which is `position: relative`, our reference point, Section 21). The `padding-left` on each item leaves room for the circle.

On wide screens the three steps sit in three columns, using a Grid.

```css
/* 8. How it works
   ========================================================================== */
.how {
  background-color: var(--color-surface);
}

.steps {
  display: grid;
  gap: var(--space-lg);
  padding: 0;
  list-style: none;
  counter-reset: step;
}

.steps li {
  position: relative;
  padding-left: 4rem;
  counter-increment: step;
}

.steps li::before {
  content: counter(step);
  position: absolute;
  top: 0;
  left: 0;
  display: grid;
  place-items: center;
  width: 3rem;
  height: 3rem;
  border-radius: 50%;
  background-color: var(--color-primary);
  color: #ffffff;
  font-size: 1.25rem;
  font-weight: 700;
}

.steps h3 {
  margin-bottom: 0.25rem;
  font-size: 1.25rem;
}

.steps p {
  color: var(--color-muted);
}

@media (min-width: 800px) {
  .steps {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

#### Step 11 - The FAQ

The `<details>` element comes with a small triangle that varies from browser to browser. We remove it (`list-style: none` and the `-webkit` pseudo-element for Safari) and draw our own "+" with `::after`. When the question is open, the browser adds an `open` attribute to the element, so the attribute selector `[open]` lets us switch the symbol to a minus. All of it is CSS and a flex layout (`justify-content: space-between` pushes the symbol to the end of the line).

```css
/* 9. FAQ
   ========================================================================== */
.faq-list {
  display: grid;
  gap: var(--space-sm);
  max-width: 45rem;
  margin: var(--space-lg) auto 0;
}

.faq-item {
  padding: 0 1.25rem;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
}

.faq-item summary {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-md);
  padding-block: 1rem;
  font-weight: 600;
  cursor: pointer;
  list-style: none;
}

.faq-item summary::-webkit-details-marker {
  display: none;
}

.faq-item summary::after {
  content: "+";
  font-size: 1.5rem;
  line-height: 1;
  color: var(--color-primary);
}

.faq-item[open] summary::after {
  content: "−";
}

.faq-item p {
  padding-bottom: 1rem;
  color: var(--color-muted);
}
```

#### Step 12 - The call to action and the form

The call to action has a full-width green background, white text and a Flexbox column that centers everything. A few details deserve attention:

- `.cta :focus-visible` is more specific than our general `:focus-visible` rule (0,2,0 against 0,1,0, Section 16), so inside this dark green area the focus ring becomes yellow, where the default green one would be invisible.
- The form is a column on phones, and a row from 600px up, when the input gets `flex: 1` and takes all the space that the button doesn't need.
- `font: inherit` on the input makes it use the page font, and `::placeholder` styles the example text.

```css
/* 10. Call to action and signup form
   ========================================================================== */
.cta {
  padding-block: var(--space-xl);
  background-color: var(--color-primary);
  color: #ffffff;
  text-align: center;
  scroll-margin-top: 5rem;
}

.cta-inner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-md);
}

.cta h2 {
  font-size: clamp(1.75rem, 4vw, 2.5rem);
}

.cta :focus-visible {
  outline-color: var(--color-accent);
}

.signup {
  display: flex;
  flex-direction: column;
  gap: var(--space-sm);
  width: 100%;
  max-width: 28rem;
}

.signup input {
  padding: 0.75rem 1.25rem;
  border: 2px solid transparent;
  border-radius: 999px;
  font: inherit;
  color: var(--color-text);
}

.signup input::placeholder {
  color: var(--color-muted);
}

.form-note {
  font-size: 0.875rem;
}

@media (min-width: 600px) {
  .signup {
    flex-direction: row;
  }

  .signup input {
    flex: 1;
  }
}
```

#### Step 13 - The footer

Another small Flexbox layout: stacked and centered on phones, and a row with the copyright on the left and the links on the right on larger screens.

```css
/* 11. Footer
   ========================================================================== */
.site-footer {
  padding-block: var(--space-lg);
  background-color: var(--color-text);
  color: #d7e3db;
  font-size: 0.9rem;
}

.site-footer a {
  color: #ffffff;
}

.footer-inner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-md);
  text-align: center;
}

.footer-links {
  display: flex;
  gap: var(--space-md);
  padding: 0;
  list-style: none;
}

@media (min-width: 700px) {
  .footer-inner {
    flex-direction: row;
    justify-content: space-between;
    text-align: left;
  }
}
```

Save and scroll through the page from top to bottom. __The whole design is done__: all that is left is to give it a bit of life.

#### Step 14 - A touch of motion

Following the advice of Section 25, we add motion last and keep it subtle:

- __Transitions__ on `.button` and `.card` make the hover effects glide: buttons rise 2px and cards 6px, with a stronger shadow. Only `transform`, `box-shadow` and colors are animated.
- __Keyframe animations__: `fade-up` makes the hero text slide in and appear when the page loads, one block after another thanks to different `animation-delay` values selected with `:nth-child()`. `float` makes the illustration gently bob up and down forever.
- __`prefers-reduced-motion`:__ visitors who asked their system to reduce motion get no animation and no smooth scrolling. This is one of the rare cases where `!important` is the right tool: we want this rule to win over every animation and transition on the page, whatever their specificity.

```css
/* 12. Motion: transitions and animations
   ========================================================================== */
.button {
  transition: background-color 0.2s ease, transform 0.2s ease,
    box-shadow 0.2s ease;
}

.button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 14px rgb(0 0 0 / 0.15);
}

.button:active {
  transform: translateY(0);
}

.card {
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 10px 24px rgb(27 42 34 / 0.14);
}

@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-12px);
  }
}

.hero-text > * {
  animation: fade-up 0.7s ease-out both;
}

.hero-text > :nth-child(2) {
  animation-delay: 0.1s;
}

.hero-text > :nth-child(3) {
  animation-delay: 0.2s;
}

.hero-text > :nth-child(4) {
  animation-delay: 0.3s;
}

.hero-image {
  animation: float 5s ease-in-out infinite;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  *,
  *::before,
  *::after {
    animation: none !important;
    transition: none !important;
  }
}
```

Refresh the page, hover over the buttons and cards, and reload to see the hero text appear.

#### Step 15 - Test it

A page is not finished until you have tested it. Go through this checklist:

1. __Resize the window__ from wide to narrow, or open the DevTools device toolbar (`Ctrl + Shift + M`, Section 6) and try a phone and a tablet. There should be no horizontal scrollbar, and nothing should overlap.
2. __Use only your keyboard.__ Press `Tab` repeatedly: every link, the form field and the buttons should get a clearly visible focus ring in a logical order. Open the FAQ items with `Enter` or `Space`.
3. __Click the navigation links__ and check that the page scrolls smoothly and the headings stay visible below the sticky header.
4. __Submit the form__ with an invalid email: the browser should complain.
5. __Check the Network panel__ for any `404` errors (a wrong path to the stylesheet or an image is the classic cause).
6. __Validate the HTML__ with the W3C Nu HTML Checker (validator.w3.org/nu) by pasting your code in.
7. __Run Lighthouse__ in DevTools for a quick report on accessibility and best practices.
8. __Remove the stylesheet__ temporarily (comment out the `<link>`): the content should still make sense.
9. If your page looks different from the one in the repository, compare your files with the [landing-page](landing-page) folder: DevTools is great for spotting which rule is missing.

#### Step 16 - Where to go from here

You have built a complete page! Here are some ideas to make it your own:

- Change the custom properties in `:root` to create a different theme, such as blue and orange, and see everything update.
- Add a __pricing__ section with three cards in a Grid, highlighting the middle one.
- Add a dark mode by redefining the color custom properties inside `@media (prefers-color-scheme: dark)` (Section 26).
- Add a "skip to main content" link at the top, visible only when it gets keyboard focus.
- Add more pages (`about.html`, `contact.html`) that share the same `styles.css`, with a navigation that links them together (Sections 10 and 14).
- Put your page online for free (see the BONUS section) and share it with the world.
- When you are ready for the next step, learn how to make pages interactive with JavaScript in the [JavaScript quickstart](https://github.com/renatolinsdigital/javascript-quickstart).

---

### Proposed exercises and answers

Create a small folder for the exercises with one HTML file for each, linking to a shared `css/styles.css` where CSS is needed, and check your results in the browser and in DevTools. Try to solve each one yourself before checking the answers below.

##### 1. A business card page (HTML only)

Create a page for a fictional person. It must contain: a main heading with their name, a paragraph with a short bio that includes one __important__ word, a bulleted list of three skills, a numbered list of three steps to contact them, a link to an external website that opens in a new tab, an email link and an image with a good `alt` text (use any image that you have).

**Tip**: See Sections 9 and 10. Make sure you use `<strong>`, `<ul>`, `<ol>`, `target="_blank"` and `mailto:`.

##### 2. A semantic page layout

Using only semantic elements and __no `<div>`__, structure a blog post page with a header containing the site name and a navigation with three links, a main area with an article (with a title, two sections with subheadings, and a paragraph each), an aside with related links, and a footer with a copyright notice.

**Tip**: See Section 11. Remember to use only one `<h1>` and one `<main>`.

##### 3. A table and a form

Build a "class schedule" table with a caption, a header row (Day, Subject, Time) and four rows of data. Below it, build a registration form with fields for name (required), email (required), a drop-down to choose a course, two radio buttons for the preferred period (morning or evening), a checkbox for accepting the terms and a submit button. All of the fields must have connected labels.

**Tip**: See Section 12. The radio buttons must share the same `name`.

##### 4. Specificity detective

Given this HTML and CSS, what color is the text? Calculate the specificity of each selector to find out. Then answer: what would the color be if the `#box p` rule were removed?

```html
<div id="box" class="card">
  <p class="text intro">Hello</p>
</div>
```

```css
p { color: red; }
.text { color: blue; }
.card p { color: green; }
.intro { color: orange; }
#box p { color: purple; }
```

**Tip**: See Section 16. Write each specificity as four numbers (inline, ids, classes, elements) and compare them from left to right.

##### 5. The box model calculator

A box has this CSS. How much horizontal space does it take on the page (including margins) with the default `box-sizing`? And with `box-sizing: border-box`? What is the width of its content area in each case?

```css
.box {
  width: 200px;
  padding: 10px 20px;
  border: 4px solid black;
  margin: 15px;
}
```

**Tip**: See Section 20. Remember that padding and margin have the left and right sides.

##### 6. Flexbox: a navbar and a centered box

First, create a navbar: a logo on the left, and three links on the right, all vertically centered, with a gap between the links. Then, create a section as tall as the screen with a card in the exact center, both horizontally and vertically.

**Tip**: See Section 22. For the navbar, think about `justify-content`, or `margin-left: auto`.

##### 7. Grid: a photo gallery

Create a gallery of 7 colored boxes in a responsive grid, with as many columns of at least 150px as fit in the width. The first box must be featured: twice as wide and twice as tall as the others.

**Tip**: See Section 23. Use `auto-fit` with `minmax()`, plus `grid-column` and `grid-row` with `span`. Add `grid-auto-flow: dense` so that the grid fills any holes.

##### 8. A responsive two-column layout

Make a page with a main content area and a sidebar. On small screens they must be stacked (content first); from 700px upwards, they must sit side by side, with the content taking twice as much space as the sidebar. Build it mobile-first.

**Tip**: See Section 24. A Grid with a media query is a good fit.

##### 9. A button with a hover transition

Create a green button that, on hover, turns darker green and lifts 2px with a shadow, smoothly in 0.2 seconds. It must also show a clear outline when it is focused with the keyboard.

**Tip**: See Section 25 and the `:focus-visible` pseudo-class in Section 15.

##### 10. A pulsing animation

Create a circle (a `<div>` with `border-radius: 50%`) that continuously grows to 120% of its size and returns to normal, once every two seconds, like a heartbeat. Respect the visitors who prefer reduced motion.

**Tip**: See Section 25. Use `@keyframes` with percentages, `transform: scale()`, `animation-iteration-count: infinite` and `prefers-reduced-motion`.

##### 11. Challenge: your own landing page

Without copying from the Sprout project, design and build a landing page for a made-up product, a personal portfolio or a local event. Start with a plan (sections and colors), write the HTML first, and then the CSS with custom properties, Flexbox and Grid. It must work well on a phone. Validate your HTML, and test it using only the keyboard.

#### Answers (Try to solve yourself before checking these solutions)

```html
<!-- 1. A business card page -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Ada Lovelace - Business card</title>
  </head>
  <body>
    <h1>Ada Lovelace</h1>
    <img src="images/photo.jpg" alt="Portrait of Ada Lovelace" width="240" height="300" />
    <p>I am a <strong>mathematician</strong> who loves writing the first programs in history.</p>

    <h2>Skills</h2>
    <ul>
      <li>Mathematics</li>
      <li>Writing</li>
      <li>Analytical thinking</li>
    </ul>

    <h2>How to contact me</h2>
    <ol>
      <li>Read my work on <a href="https://example.com" target="_blank" rel="noopener noreferrer">my website</a></li>
      <li>Write me an <a href="mailto:ada@example.com">email</a></li>
      <li>Wait for my answer</li>
    </ol>
  </body>
</html>
```

```html
<!-- 2. A semantic page layout (only the body is shown) -->
<body>
  <header>
    <p>The Plant Blog</p>
    <nav aria-label="Main">
      <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="articles.html">Articles</a></li>
        <li><a href="about.html">About</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <h1>How to repot a plant</h1>
      <section>
        <h2>When to repot</h2>
        <p>Repot when the roots start growing out of the drainage holes.</p>
      </section>
      <section>
        <h2>How to repot</h2>
        <p>Choose a pot slightly bigger than the old one and add fresh soil.</p>
      </section>
    </article>

    <aside>
      <h2>Related</h2>
      <ul>
        <li><a href="watering.html">How often to water</a></li>
        <li><a href="light.html">Understanding light</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 The Plant Blog</p>
  </footer>
</body>
```

```html
<!-- 3. A table and a form (only the body content is shown) -->
<table>
  <caption>Class schedule</caption>
  <thead>
    <tr>
      <th scope="col">Day</th>
      <th scope="col">Subject</th>
      <th scope="col">Time</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Monday</td><td>HTML</td><td>18:00</td></tr>
    <tr><td>Tuesday</td><td>CSS</td><td>18:00</td></tr>
    <tr><td>Thursday</td><td>Flexbox</td><td>19:00</td></tr>
    <tr><td>Friday</td><td>Grid</td><td>19:00</td></tr>
  </tbody>
</table>

<form action="#" method="get">
  <p>
    <label for="name">Name</label>
    <input type="text" id="name" name="name" required />
  </p>
  <p>
    <label for="email">Email</label>
    <input type="email" id="email" name="email" required />
  </p>
  <p>
    <label for="course">Course</label>
    <select id="course" name="course">
      <option value="html">HTML</option>
      <option value="css">CSS</option>
    </select>
  </p>
  <fieldset>
    <legend>Preferred period</legend>
    <label><input type="radio" name="period" value="morning" /> Morning</label>
    <label><input type="radio" name="period" value="evening" /> Evening</label>
  </fieldset>
  <p>
    <label><input type="checkbox" name="terms" required /> I accept the terms</label>
  </p>
  <button type="submit">Register</button>
</form>
```

```text
4. Specificity detective

p         -> 0, 0, 0, 1
.text     -> 0, 0, 1, 0
.card p   -> 0, 0, 1, 1
.intro    -> 0, 0, 1, 0
#box p    -> 0, 1, 0, 1   <- the highest: the text is PURPLE

Without the "#box p" rule, the winner is ".card p" (0, 0, 1, 1) and the text is GREEN.
(.text and .intro have the same specificity, but both lose to .card p, and
 "p" has the lowest specificity of all.)

5. The box model calculator

Default (content-box):
  horizontal space = width + padding + border + margin
                   = 200 + (20 + 20) + (4 + 4) + (15 + 15)
                   = 278px
  content width    = 200px

With box-sizing: border-box:
  the box (content + padding + border) is exactly 200px wide
  horizontal space = 200 + (15 + 15) = 230px
  content width    = 200 - (20 + 20) - (4 + 4) = 152px
```

```css
/* 6. Flexbox: a navbar and a centered box */
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem;
}

.navbar ul {
  display: flex;
  gap: 1.5rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.screen {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

```html
<!-- HTML for exercise 6 -->
<header class="navbar">
  <a href="index.html">Logo</a>
  <nav aria-label="Main">
    <ul>
      <li><a href="#a">Home</a></li>
      <li><a href="#b">About</a></li>
      <li><a href="#c">Contact</a></li>
    </ul>
  </nav>
</header>

<div class="screen">
  <div class="card">I am in the center</div>
</div>
```

```css
/* 7. Grid: a photo gallery */
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  grid-auto-rows: 150px;
  grid-auto-flow: dense;
  gap: 0.5rem;
}

.gallery div {
  background-color: #1f7a4d;
  border-radius: 0.5rem;
}

.gallery .featured {
  grid-column: span 2;
  grid-row: span 2;
}
```

```html
<!-- HTML for exercise 7 -->
<div class="gallery">
  <div class="featured"></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</div>
```

```css
/* 8. A responsive two-column layout (mobile first) */
.layout {
  display: grid;
  gap: 1.5rem;
}

@media (min-width: 700px) {
  .layout {
    grid-template-columns: 2fr 1fr;
  }
}
```

```html
<!-- HTML for exercise 8: the content comes first, so it is the first on mobile -->
<div class="layout">
  <main>Content</main>
  <aside>Sidebar</aside>
</div>
```

```css
/* 9. A button with a hover transition */
.button {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  border: 0;
  border-radius: 999px;
  background-color: #1f7a4d;
  color: #ffffff;
  font: inherit;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
}

.button:hover {
  background-color: #155c39;
  transform: translateY(-2px);
  box-shadow: 0 6px 14px rgb(0 0 0 / 0.2);
}

.button:focus-visible {
  outline: 3px solid #f6c445;
  outline-offset: 3px;
}
```

```css
/* 10. A pulsing animation */
.pulse {
  width: 5rem;
  height: 5rem;
  border-radius: 50%;
  background-color: #1f7a4d;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%,
  100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.2);
  }
}

@media (prefers-reduced-motion: reduce) {
  .pulse {
    animation: none;
  }
}
```

---

### BONUS - Tools, publishing and next steps

1. __Installing Visual Studio Code and useful extensions__

Visual Studio Code (VS Code) is a free code editor made by Microsoft. To install it, visit __code.visualstudio.com__, download the installer for your operating system and follow the instructions. Extensions are installed from the *Extensions* icon in the sidebar (or with `Ctrl + Shift + X`). Useful ones for HTML and CSS are:

__Live Server (by Ritwick Dey):__ Starts a small local web server with __live reload__: every time you save a file, the browser refreshes by itself. Right-click `index.html` and choose "Open with Live Server". It makes the edit-save-refresh loop from Section 2 automatic, and it opens your page via `http://127.0.0.1:5500` instead of `file:///`, which behaves much more like a real website.

__Prettier (by Prettier):__ A code formatter for HTML, CSS, JavaScript and more. It fixes indentation, spacing and line breaks so that all your code has a consistent style.

__Auto Rename Tag (by Jun Han):__ When you rename an opening tag, the closing one is renamed too.

__Path Intellisense (by Christian Kohler):__ Autocompletes file paths in `src` and `href` attributes and in CSS `url()`, helping you avoid typos in paths (Section 10).

__Code Spell Checker (by Street Side Software):__ Highlights spelling mistakes in your text and in your code.

Emmet, the abbreviation expander from Section 8, is already built into VS Code. These are some abbreviations to try (type them and press `Tab`):

| You type | You get |
|---|---|
| `!` | A complete HTML5 skeleton |
| `div.card` | `<div class="card"></div>` |
| `nav>ul>li*3>a` | A nav with a list of three items, each with a link |
| `h2+p` | A heading followed by a paragraph |
| `lorem` | Placeholder text, perfect for tests |
| `df` (in CSS) | `display: flex;` |
| `jcc` and `aic` (in CSS) | `justify-content: center;` and `align-items: center;` |
| `m0-auto` (in CSS) | `margin: 0 auto;` |

2. __Formatting on save with Prettier__

To format your files each time you save them, create a folder named __.vscode__ in the root of your project and a file named __settings.json__ inside of it:

```json
{
  "editor.formatOnSave": true,
  "[html]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[css]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

To customize the style, create a __.prettierrc__ file in the root of the project:

```json
{
  "tabWidth": 2,
  "printWidth": 100,
  "singleQuote": false
}
```

3. __Putting your page on the internet with GitHub Pages__

You can host a static site (everything we built here is one!) for free with __GitHub Pages__. The page will have a public address such as `https://your-username.github.io/your-repository/`.

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["Your folder<br/>with index.html"] -->|"git commit"| B["Local git<br/>repository"]
    B -->|"git push"| C["Repository<br/>on GitHub"]
    C -->|"Settings, then Pages"| D["GitHub Pages<br/>publishes the files"]
    D --> E["Public address<br/>anyone can visit"]
```

a. Create a free account at __github.com__ and a new __public__ repository (for example `my-landing-page`).

b. Make sure the file that you want as your home page is called `index.html` and is in the root of the repository (or in a folder that you will choose in the next step).

c. In your project folder, open a terminal and run these commands (replace the address with the one GitHub shows you):

```bash
git init
git add .
git commit -m "My first website"
git branch -M main
git remote add origin https://github.com/your-username/my-landing-page.git
git push -u origin main
```

d. On GitHub, open the repository's __Settings > Pages__, choose __Deploy from a branch__, select the `main` branch and the `/ (root)` folder, and save.

e. Wait a minute or two. GitHub shows the address of your site at the top of that same page. Every time you push a change, the site updates automatically.

Other free options that let you publish a folder of static files (some by simply dragging and dropping it into the browser) include __Netlify__, __Cloudflare Pages__ and __Vercel__. If you want your own address, such as `www.mysite.com`, you can buy a domain name from a registrar and point it to your hosting.

4. __Useful resources__

| Resource | What it offers |
|---|---|
| __MDN Web Docs__ (developer.mozilla.org) | The best reference for HTML, CSS and browser features, with examples and compatibility tables |
| __web.dev/learn__ | Free, high-quality courses on HTML, CSS, accessibility and responsive design |
| __CSS-Tricks guides__ (css-tricks.com) | Illustrated complete guides to Flexbox and Grid |
| __Flexbox Froggy__ and __Grid Garden__ (flexboxfroggy.com, cssgridgarden.com) | Games that teach Flexbox and Grid |
| __Can I use__ (caniuse.com) | Browser support tables for every feature |
| __W3C Nu HTML Checker__ (validator.w3.org/nu) | Validates your HTML |
| __WebAIM Contrast Checker__ (webaim.org/resources/contrastchecker) | Checks if your colors have enough contrast |
| __Google Fonts__ (fonts.google.com) | Free fonts, with ready-to-paste code |

5. __What to learn next__

```mermaid
---
config:
  flowchart:
    wrappingWidth: 1000
---
flowchart TD
    A["HTML and CSS<br/>(you are here)"] --> B["Accessibility and<br/>modern CSS<br/>container queries, nesting"]
    B --> C["JavaScript<br/>makes pages interactive"]
    C --> D["Git and GitHub<br/>version control"]
    D --> E["A framework<br/>such as React or Vue"]
```

The best way to improve is to __build things__. Recreate pages that you like (just for practice), make a portfolio, change the Sprout project until it is yours, and use DevTools to explore how other sites are built. When you feel comfortable, continue with the [JavaScript quickstart](https://github.com/renatolinsdigital/javascript-quickstart) to make your pages interactive.

Furthermore, remember that technology continually evolves: HTML and CSS gain new features every year. Keeping MDN and `caniuse.com` handy will help you to use them safely and stay up to date.
