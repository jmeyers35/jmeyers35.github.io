# Personal Blog

A static personal website built with [Zola](https://www.getzola.org/), a fast Rust-based static site generator.

## Setup

1. Install Zola: `brew install zola` (macOS) or see [installation docs](https://www.getzola.org/documentation/getting-started/installation/)

2. Run locally:
   ```bash
   zola serve
   ```
   Open http://127.0.0.1:1111

## Deployment

This site automatically deploys to GitHub Pages on push to `main`.

### First-time setup:

1. Update `base_url` in `config.toml` to your GitHub Pages URL
2. Go to repo Settings → Pages → Source → select "GitHub Actions"
3. Push to `main`

## Structure

```
├── config.toml          # Site configuration
├── content/             # Markdown content
│   ├── blog/            # Blog posts
│   └── about.md         # Static pages
├── static/              # Static assets (CSS, images)
└── templates/           # HTML templates
```

## Writing Posts

Create a new file in `content/blog/`:

```markdown
+++
title = "Post Title"
date = 2024-12-27
description = "Brief description"
+++

Your content here...
```
