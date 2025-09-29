### 1.1 What is HTML?

**HTML** stands for **HyperText Markup Language**. It is the **standard language used to create and structure content on the web**.

---

### 🔑 Key Points:

* **HyperText** refers to the **links** that connect web pages to one another.
* **Markup Language** means it uses **tags** to "mark up" or define elements within a document.

---

### 🧱 What HTML Does:

HTML is used to:

* Structure content like **headings, paragraphs, lists, and links**
* Embed **images, videos, forms**, and other elements
* Define the **layout** of a web page (with the help of CSS and JavaScript)

---

### 🧩 Example of HTML Code:

```html
<!DOCTYPE html>
<html>
<head>
  <title>My First Page</title>
</head>
<body>
  <h1>Hello, World!</h1>
  <p>This is my first web page.</p>
</body>
</html>
```

---

### 📌 Summary:

> **HTML is the foundational language used to create and organize content on websites.** It tells the browser how to display text, images, and other media on a web page.

<html><head></head><body><h3><strong>1.2 HTML Tags and Elements</strong></h3>
<hr>
<h3>🔹 What Are HTML <strong>Tags</strong>?</h3>
<p><strong>Tags</strong> are the building blocks of HTML. They tell the browser how to <strong>display content</strong>.</p>
<ul>
<li>
<p>Tags are enclosed in <strong>angle brackets</strong>: <code inline="">&lt; &gt;</code></p>
</li>
<li>
<p>Most tags come in <strong>pairs</strong>: an <strong>opening tag</strong> and a <strong>closing tag</strong></p>
</li>
</ul>
<p>📌 <strong>Example:</strong></p>
<pre><code class="language-html">&lt;p&gt;This is a paragraph.&lt;/p&gt;
</code></pre>
<ul>
<li>
<p><code inline="">&lt;p&gt;</code> = opening tag</p>
</li>
<li>
<p><code inline="">&lt;/p&gt;</code> = closing tag</p>
</li>
<li>
<p>The content between them is the <strong>element</strong></p>
</li>
</ul>
<hr>
<h3>🔹 What Are HTML <strong>Elements</strong>?</h3>
<p>An <strong>HTML element</strong> consists of:</p>
<ol>
<li>
<p><strong>Opening tag</strong></p>
</li>
<li>
<p><strong>Content</strong></p>
</li>
<li>
<p><strong>Closing tag</strong></p>
</li>
</ol>
<p>📌 <strong>Example of an Element:</strong></p>
<pre><code class="language-html">&lt;h1&gt;Welcome&lt;/h1&gt;
</code></pre>
<ul>
<li>
<p><code inline="">&lt;h1&gt;</code> = opening tag</p>
</li>
<li>
<p><code inline="">Welcome</code> = content</p>
</li>
<li>
<p><code inline="">&lt;/h1&gt;</code> = closing tag</p>
</li>
<li>
<p>Whole thing = <strong>h1 element</strong></p>
</li>
</ul>
<hr>
<h3>✅ Some Common HTML Tags and Their Purpose:</h3>

<html><head></head><body>
Tag | Meaning | Example Usage
-- | -- | --
<h1> to <h6> | Headings (h1 = largest) | <h1>Main Title</h1>
<p> | Paragraph | <p>This is a paragraph.</p>
<a> | Link | <a href="https://example.com">Visit</a>
<img> | Image | <img src="image.jpg" alt="pic">
<ul> / <ol> | Unordered/Ordered list | <ul><li>Item</li></ul>
<div> | Division or section | <div>Content here</div>
<span> | Inline section of text | <span>highlighted text</span>
<br> | Line break (self-closing) | Line 1<br>Line 2

</body></html>

<hr>
<h3>🧩 Void Elements (No Closing Tag)</h3>
<p>Some elements <strong>don’t need a closing tag</strong>. These are called <strong>void elements</strong> or <strong>self-closing tags</strong>.</p>
<p>Examples:</p>
<pre><code class="language-html">&lt;img src="logo.png" alt="Logo"&gt;
&lt;br&gt;
&lt;hr&gt;
&lt;input type="text"&gt;
</code></pre>
<hr>
<h3>🧠 Summary:</h3>
<ul>
<li>
<p><strong>Tag</strong> = The markup inside <code inline="">&lt; &gt;</code></p>
</li>
<li>
<p><strong>Element</strong> = Opening tag + content + closing tag</p>
</li>
<li>
<p>Tags define how the browser renders content</p>
</li>
<li>
<p>Some elements are <strong>self-closing</strong></p>
</li>
</ul>
<hr>
<p>Let me know if you want a cheat sheet or practice questions on HTML tags!</p></body></html>