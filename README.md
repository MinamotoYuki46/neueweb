# 🖤 CV Web — Personal Portfolio

A minimal, modern CV/portfolio site built with **HTML + CSS + Tailwind CDN**.  
No build step. No framework. Deploy directly to Vercel in under 2 minutes.

---

## 📁 File Structure

```
cv-web/
├── index.html    ← Main page & content
├── style.css     ← Custom styles
├── vercel.json   ← Vercel config
└── README.md
```

---

## ✏️ How to Edit Content

Everything is in **`index.html`**. Look for comment blocks like:

```html
<!-- ============================================================
  SKILLS — Add, edit, or remove skill groups and items freely.
============================================================ -->
```

### Adding a skill
Inside a `skill-group`, add a new `<span>`:
```html
<span class="skill-tag">New Skill</span>
```
For a gold/highlighted skill:
```html
<span class="skill-tag skill-tag--gold">Important Skill</span>
```

### Adding a skill group
Copy and paste this block inside the `#skills` section:
```html
<div class="skill-group">
  <h3 class="skill-group-title">Group Name</h3>
  <div class="skill-tags">
    <span class="skill-tag">Skill A</span>
    <span class="skill-tag">Skill B</span>
  </div>
</div>
```

### Adding an experience entry
Copy and paste this inside `#experience`:
```html
<div class="exp-item">
  <div class="exp-dot"></div>
  <div class="exp-content">
    <div class="exp-header">
      <div>
        <h3 class="exp-role">Your Role</h3>
        <p class="exp-org">Company / Organization</p>
      </div>
      <div class="text-right">
        <span class="exp-period">2024 — Present</span>
        <p class="exp-location">City, Country</p>
      </div>
    </div>
    <ul class="exp-list">
      <li>What you did here.</li>
      <li>Another achievement.</li>
    </ul>
  </div>
</div>
```

### Adding a project card
Copy and paste inside `#projects`:
```html
<div class="project-card">
  <span class="project-tag">Category</span>
  <h3 class="project-title">Project Name</h3>
  <p class="project-desc">
    Short description of what this project does.
  </p>
  <div class="project-tech">
    <span class="tech-chip">Tech 1</span>
    <span class="tech-chip">Tech 2</span>
  </div>
</div>
```

---

## 🚀 Deploy to Vercel

### Option A — Vercel CLI (recommended)

1. Install Vercel CLI (one-time):
   ```bash
   npm install -g vercel
   ```

2. Inside the `cv-web/` folder, run:
   ```bash
   vercel
   ```

3. Follow the prompts:
   - **Set up and deploy** → Yes
   - **Link to existing project?** → No (first time)
   - **Project name** → `cv-web` (or anything)
   - **Directory** → `./` (current directory)
   - It will auto-detect as a static site ✅

4. After deploy, you get a live URL like:
   ```
   https://cv-web-abc123.vercel.app
   ```

5. For future updates:
   ```bash
   # Edit index.html or style.css
   vercel --prod
   ```

---

### Option B — GitHub + Vercel (auto-deploy on push)

1. Push the `cv-web/` folder to a GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "initial cv"
   git remote add origin https://github.com/yourusername/cv-web.git
   git push -u origin main
   ```

2. Go to [vercel.com](https://vercel.com) → **Add New Project**

3. Import your GitHub repo → Vercel auto-detects it as static HTML

4. Click **Deploy** — done! 🎉

5. Every `git push` to `main` will auto-redeploy your site.

---

## 🏠 Local Preview

No server needed — just open the file:

```bash
# Windows
start index.html

# Or in VS Code, use Live Server extension (recommended)
# Right-click index.html → "Open with Live Server"
```

---

## 🎨 Customization Quick Reference

| What                | Where in `index.html`              |
|---------------------|------------------------------------|
| Your name & title   | `<!-- HERO —` comment block        |
| Nav initials        | `<!-- NAV LOGO —` comment block    |
| Status card info    | `<!-- STATUS CARD —` comment block |
| About bio           | `<!-- ABOUT —` comment block       |
| Skills              | `<!-- SKILLS —` comment block      |
| Experience          | `<!-- EXPERIENCE —` comment block  |
| Projects            | `<!-- PROJECTS —` comment block    |
| Contact links       | `<!-- CONTACT —` comment block     |
| Color accent        | `gold: '#c9a84c'` in tailwind.config (top of HTML) |

---

*Built with HTML · Tailwind CDN · IBM Plex Mono · Cormorant Garamond · Deployed on Vercel*
