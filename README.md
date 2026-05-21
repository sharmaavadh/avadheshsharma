# My GitHub Blog

A clean, editorial-style blog powered by **Jekyll** and hosted on **GitHub Pages**.

---

## 🚀 Setup in 5 Steps

### 1. Create a GitHub Repository
- Go to [github.com/new](https://github.com/new)
- Name it `yourusername.github.io` (replace with your actual username)
- Set it to **Public**
- Click **Create repository**

### 2. Upload These Files
Push all files in this folder to your new repository:
```bash
git init
git add .
git commit -m "Initial blog setup"
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```

### 3. Enable GitHub Pages
- Go to your repo → **Settings** → **Pages**
- Source: `Deploy from a branch`
- Branch: `main` / `(root)`
- Click **Save**

### 4. Update `_config.yml`
Edit `_config.yml` and replace:
```yaml
title: "My Blog"          # → Your blog name
author: "Your Name"       # → Your real name
url: "https://yourusername.github.io"  # → Your GitHub Pages URL
```

### 5. Visit Your Blog
After 1–2 minutes, your blog will be live at:
`https://yourusername.github.io`

---

## ✍️ Writing a New Article

1. Create a new file in `_posts/` with the naming format:
   ```
   YYYY-MM-DD-your-article-title.md
   ```

2. Copy the front matter from the sample post:
   ```yaml
   ---
   layout: post
   title: "Your Title"
   subtitle: "Optional subtitle"
   date: 2026-05-21 10:00:00 +0530
   category: "Technology"
   tags: [ai, software, productivity]
   reading_time: 5
   excerpt: "Brief description for the homepage card."
   ---
   ```

3. Write your content in Markdown below the `---`

4. Commit and push — GitHub Pages will rebuild automatically in ~1 minute.

---

## 📁 File Structure

```
yourusername.github.io/
├── _config.yml          # Site configuration
├── _layouts/
│   ├── default.html     # Base layout (header, footer)
│   └── post.html        # Article layout
├── _posts/
│   └── 2026-05-21-my-first-article.md   # Your articles go here
├── assets/
│   ├── css/
│   │   └── style.css    # All styling
│   └── images/          # Your post images go here
├── index.html           # Homepage
├── Gemfile              # For local development
└── README.md
```

---

## 🖥️ Local Development (Optional)

```bash
# Install dependencies
bundle install

# Run locally at http://localhost:4000
bundle exec jekyll serve --livereload
```

---

## 🎨 Customization Tips

| What to change | Where |
|---|---|
| Blog name & description | `_config.yml` |
| Colors & fonts | `assets/css/style.css` (CSS variables at top) |
| Header navigation links | `_layouts/default.html` |
| Homepage hero text | `index.html` |
| Footer text | `_layouts/default.html` |
