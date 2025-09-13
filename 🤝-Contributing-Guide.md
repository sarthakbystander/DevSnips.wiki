# 🤝 Contributing Guide

We’re excited that you want to contribute to **DevSnips**!  
This guide will help you get started step by step. 🚀  

---

## 🛠️ How to Contribute (Step by Step)

1. **Fork the repo** → Click the **Fork** button on the top-right of the [DevSnips GitHub repo](https://github.com/developer8sarthak/DevSnips).  
2. **Clone your fork** →  

   ```bash
   git clone https://github.com/YOUR-USERNAME/DevSnips.git
   cd DevSnips
Create a branch →

bash
Copy code
git checkout -b add-new-snippet
Add your snippet → Follow the naming rules and template below.

Commit changes →

bash
Copy code
git add .
git commit -m "Added new snippet: responsive nav"
Push changes →

bash
Copy code
git push origin add-new-snippet
Open a Pull Request (PR) → Go to your fork on GitHub and click New Pull Request.

🧾 Coding Standards
Readability → Keep code clean, well-indented, and commented where necessary.

Device-Optimized → Snippets should be responsive (work across mobile, tablet, desktop).

Minimal Dependencies → Avoid heavy libraries unless essential.

Consistency → Match the style of existing snippets.

📂 File & Folder Naming Rules
Folders → Use categories like buttons, forms, animations.

Files → Use kebab-case with descriptive names.

✅ responsive-nav.html

✅ glowing-button.css

✅ scroll-to-top.js

❌ ResponsiveNav.html

❌ Button1.css

🧩 Template for New Snippets
When adding a new snippet, use this structure:

html
Copy code
<!-- snippet-name.html -->
<!-- Description: Brief explanation of the snippet -->
<div class="example">
  <!-- Your code here -->
</div>
css
Copy code
/* snippet-name.css */
/* Description: Styling for the snippet */
.example {
  /* Your styles here */
}
js
Copy code
// snippet-name.js
// Description: Functionality for the snippet
document.querySelector(".example").addEventListener("click", () => {
  console.log("Snippet working!");
});