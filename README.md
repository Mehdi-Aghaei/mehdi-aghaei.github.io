# Mehdi Aghaei's website

A short introduction and a blog built with Astro.

Run `npm ci`, then `npm run astro -- dev --background` and open http://localhost:4321/my-blog/.

## Writing a post

Add a `.md` or `.mdx` file to `src/content/blog/`. The filename becomes the post URL. Use this frontmatter and put the body below it.

```markdown
---
title: Your post title
description: A short description
pubDate: 2026-12-06
---

Write your post here.
```

`npm run build` generates the site, blog index, and RSS feed. GitHub Actions uses Node.js 26 to deploy pushes to `master` to GitHub Pages.
