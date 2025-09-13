# 🚀 Getting Started with DevSnips

## ✂️ How to Use Snippets

- **Browse the snippet library – Online** → [Snippets (Online)](https://devsnips.biz/snippets)  
- **Browse the snippet library – GitHub (better)** → [Snippets (GitHub)](https://github.com/developer8sarthak/DevSnips/tree/main/devsnips/snippets)

1. **Choose a snippet** → Find the HTML, CSS, or JavaScript snippet you need.  
2. **Copy the code** → Use the **“Copy” button** provided with each snippet.  
3. **Paste & adapt** → Insert the snippet into your project and adjust styles or logic to fit your needs.  
4. **Test in your browser** → Make sure it looks and works as expected in your project.  

---

## 🧭 Navigating the Docs

- **Categories** → Snippets are grouped by type: HTML, CSS, and JavaScript.  
- **Search** → Use the search bar (coming soon 🚧) to quickly find what you need.  
- **Show More** → Expand snippets with extra variations or advanced examples.  
- **Copy Button** → Instantly copy code to your clipboard.  

---

## 💻 System Requirements

You don’t need any complex setup:

- **Browser** → Any modern browser (Chrome, Firefox, Edge, Safari).  
- **Editor** → A code editor like VS Code, Sublime Text, or even Notepad works.  
- **Internet** → Access the docs site or GitHub repo for the latest snippets.  

✅ That’s it — copy, paste, and start building! 🚀  

---

# 📂 Snippets Library Structure

DevSnips is organized into a **clean and predictable folder system**, making it easy to find and contribute snippets.  

## 🗂️ Folder Layout

devsnips/
│
├── snippets/
│ ├── html-snippets/
│ │
│ ├── css-snippets/
│ │
│ └── js-snippets/
│
└── docs/ (documentation site)

php-template
Copy code

---

## 📌 Naming Conventions

- **Folders** → Grouped by category (e.g., `buttons`, `forms`, `animations`).  
- **Files** → Named descriptively in `kebab-case`.  
  - Example: `responsive-nav.html`, `glowing-button.css`, `scroll-to-top.js`  

---

## 🧩 Example Snippet File

```html
<!-- responsive-nav.html -->
<nav class="nav">
  <ul>
    <li><a href="#">Home</a></li>
    <li><a href="#">About</a></li>
    <li><a href="#">Contact</a></li>
  </ul>
</nav>
css
Copy code
/* glowing-button.css */
.button-glow {
  padding: 10px 20px;
  border-radius: 6px;
  background: #4a90e2;
  color: white;
  transition: 0.3s;
}
.button-glow:hover {
  box-shadow: 0 0 10px #4a90e2;
}
js
Copy code
// scroll-to-top.js
const scrollBtn = document.querySelector("#scrollTop");
scrollBtn.addEventListener("click", () => {
  window.scrollTo({ top: 0, behavior: "smooth" });
});
🔑 Key Idea
Each snippet is:

Independent → Works on its own.

Reusable → Can be adapted to different projects.

Optimized → Lightweight and responsive.