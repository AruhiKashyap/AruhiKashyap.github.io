# Aruhi and the Tech World

> *From bytes to breakthroughs.*

Welcome to the source repository for **[Aruhi and the Tech World](https://AruhiKashyap.github.io)** — a personal technical blog and knowledge hub built completely from scratch using **Jekyll**, custom **HTML/CSS/JavaScript**, and **GitHub Pages**.

---

## 🎯 Purpose

This website was created as a dedicated space to learn in public, document deep technical notes, and share clear explanations across core computer science and software engineering topics—moving from low-level fundamentals to high-level architecture.



---

## ✨ Features

- **Built from Scratch:** Clean, lightweight Jekyll structure with custom layouts.
- **Dark / Light Mode:** Built-in theme toggle that remembers your preference using `localStorage`.
- **Responsive Design:** Fixed sidebar layout on desktop that adapts smoothly for mobile screens.
- **Topics & Tags:** Automatic organization of Markdown posts by category and tag.
- **Syntax Highlighting:** Clean code block styling powered by `rouge` and `kramdown`.
- **Fast & Free Hosting:** Automatically built and deployed via GitHub Pages on every push to `main`.

---

## 📂 Project Structure

```text
AruhiKashyap.github.io/
├── _config.yml              # Site metadata, author info, and Jekyll settings
├── _layouts/
│   ├── default.html         # Base two-column layout (sidebar + theme toggle)
│   └── post.html            # Individual blog post template
├── _posts/                  # Markdown articles (YYYY-MM-DD-title.md)
├── assets/
│   ├── css/
│   │   └── style.css        # Custom dark/light theme and responsive styling
│   └── img/
│       └── avatar_web.png       # Sidebar profile avatar
├── about.md                 # About page
├── index.html               # Home page displaying recent posts
├── topics.md                # Category-wise post archive
└── README.md                # Project documentation
```

---

## ✍️ Writing a New Post

To publish a new article, create a Markdown file inside the `_posts/` folder using the naming format `YYYY-MM-DD-your-title.md` with the following front matter:

```yaml
---
layout: post
title: "Your Post Title"
date: YYYY-MM-DD
categories: [Category 1, Category 2]
tags: [tag1, tag2]
---

Write your content here in Markdown...
```

Once committed to `main`, GitHub Pages automatically rebuilds and publishes the site.

---

## 👩‍💻 Author

**Aruhi Kashyap**
- Website: [AruhiKashyap.github.io](https://AruhiKashyap.github.io)
- GitHub: [@AruhiKashyap](https://github.com/AruhiKashyap)
- LinkedIn: [linkedin.com/in/aruhi-kashyap](https://www.linkedin.com/in/aruhi-kashyap)
- X (Twitter): [@Aruhi_1123](https://x.com/Aruhi_1123)

---

## 📄 Copyright

© 2026 Aruhi Kashyap. All rights reserved.  
All articles, notes, and original content published on this site belong to the author. Please credit and link back to the original post if referencing any material.
