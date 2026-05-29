# Hao Cheng — personal website

A clean, minimal academic homepage + blog, built with **[Hugo](https://gohugo.io/)**
and the **[PaperMod](https://github.com/adityatelange/hugo-PaperMod)** theme,
deployed to **GitHub Pages**. Inspired by the layout of clean academic blogs like
`yfhe.net`.

- **Theme:** PaperMod (pinned to tag `v8.0`, added as a git submodule — no Go / no Hugo Modules)
- **Hugo:** extended **v0.162.1** (keep local + CI versions in sync)
- **Hosting:** GitHub Pages via GitHub Actions (`.github/workflows/deploy.yml`)

---

## 1. Local development

You need **Hugo extended** on your `PATH`. It's a single binary — no root required.

```bash
# Install Hugo extended v0.162.1 into ~/.local/bin (x86_64 Linux)
mkdir -p "$HOME/.local/bin"
curl -sSL "https://github.com/gohugoio/hugo/releases/download/v0.162.1/hugo_extended_0.162.1_linux-amd64.tar.gz" -o /tmp/hugo.tar.gz
tar -xzf /tmp/hugo.tar.gz -C "$HOME/.local/bin" hugo
export PATH="$HOME/.local/bin:$PATH"   # add to ~/.bashrc to make permanent
hugo version                            # expect: v0.162.1 ... +extended
```

Then, from the repo root:

```bash
# Live preview (incl. drafts) at http://localhost:1313
hugo server -D

# Production build into ./public
hugo --gc --minify
```

> **Cloning fresh?** The theme lives in a git submodule. Clone with
> `git clone --recurse-submodules <repo>`, or after a plain clone run
> `git submodule update --init --recursive`. Without it the build fails with
> `theme "PaperMod" not found`.

---

## 2. Writing posts

```bash
hugo new posts/my-new-post.md
```

Edit the front matter (set `draft: false` to publish), then drop in Markdown.
Posts live in `content/posts/`. Set `tags` and `categories` in the front matter
— they automatically populate the **Tags**, **Archive**, and category pages.

Other content lives in:

| Page          | File                         |
| ------------- | ---------------------------- |
| Homepage hero | `hugo.yaml` → `homeInfoParams`|
| About         | `content/about.md`           |
| Publications  | `content/publications/_index.md` |
| Projects      | `content/projects/_index.md` |
| CV            | `content/cv.md` (+ `static/cv.pdf`) |
| Profile photo | `static/images/profile.svg`  |

---

## 3. Deploy to GitHub Pages

This repo is set up as a **user site** (`https://larry1995.github.io/`).

1. **Create the repo** on GitHub named exactly **`larry1995.github.io`**
   (a user site must use this name). For a *project* site instead, any repo name
   works — the workflow auto-detects the correct base URL either way.
2. **Push:**
   ```bash
   git add -A
   git commit -m "Initial site"
   git remote add origin https://github.com/larry1995/larry1995.github.io.git
   git push -u origin main
   ```
3. **Enable Pages:** repo **Settings → Pages → Build and deployment → Source →
   “GitHub Actions”** (NOT “Deploy from a branch”). This is required.
4. The `Deploy Hugo site to Pages` workflow runs on every push to `main` and
   publishes the site. Watch it under the repo's **Actions** tab.

> `gh` (GitHub CLI) isn't installed on the build machine, so create the repo via
> the GitHub web UI (or install `gh` and run `gh repo create larry1995.github.io --public --source=. --push`).

### Custom domain (optional)

1. Put your bare domain in `static/CNAME` (e.g. `haocheng.dev`) — committing it
   here means CI re-writes it on every deploy (a domain set only in the web UI
   gets wiped by Actions deploys).
2. Set `baseURL` in `hugo.yaml` to `https://your-domain/`.
3. At your DNS registrar: apex domain → four `A` records to GitHub Pages
   (`185.199.108.153`, `.109.153`, `.110.153`, `.111.153`); a `www`/subdomain →
   `CNAME` to `larry1995.github.io`.
4. **Settings → Pages → Custom domain** → enter the domain, then enable
   **Enforce HTTPS** once the certificate is issued.

---

## 4. ✅ Replace-these checklist (before sharing widely)

Search the repo for `PLACEHOLDER`, `SAMPLE`, `[Your`, and `20XX` to catch
everything. Key items:

- [ ] **Profile photo** — replace `static/images/profile.svg` with a real photo
      (e.g. `profile.jpg`) and update the path in `hugo.yaml` → `homeInfoParams`.
- [ ] **Email** — `hugo.yaml` `socialIcons` (the `mailto:` line) **and**
      `content/about.md` / `content/cv.md`.
- [ ] **About** (`content/about.md`) — current research focus, education
      (school + year), trim the interests list to what's real.
- [ ] **Publications** (`content/publications/_index.md`) — the 3 entries are
      **fake samples**; replace or delete them. Remove the page + menu item if
      you have none yet.
- [ ] **Projects** (`content/projects/_index.md`) — flesh out the U-Net entry,
      add/remove projects.
- [ ] **CV** (`content/cv.md`) — fill experience/education/skills; add
      `static/cv.pdf` to enable the download link.
- [ ] **Blog posts** — the 3 posts in `content/posts/` are starter drafts.
      Edit (fix `[PLACEHOLDER]` bits, verify the code runs) or replace them.
- [ ] **Google Scholar / ORCID** — uncomment + fill the `socialIcons` lines in
      `hugo.yaml` if you have them.
- [ ] **baseURL** — only change if you use a custom domain (CI overrides it for
      the default `*.github.io` URL automatically).

---

## Updating the theme

```bash
git -C themes/PaperMod fetch --tags
git -C themes/PaperMod checkout v8.1   # or a newer tag
git add themes/PaperMod && git commit -m "Bump PaperMod"
```

Built with [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod).
