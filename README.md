# pdelgado.dev

Source of my personal site: one home page and one page per project write-up. GitHub Pages builds it with Jekyll by itself on every push.

## How it stays fast

- Static HTML, no JavaScript.
- The CSS is inlined into each page from `_includes/style.css`, so there is no stylesheet to wait for.
- The only other request is one font file: Bitter, cut down to Latin characters, about 35 KB, preloaded and cached by the browser after the first visit. Its licence is in `assets/fonts/OFL.txt`.
- The home page is about 11 KB of HTML before the font, and the IPTV write-up about 22 KB.

## Put it online (one-time setup)

1. Create a **public** repository named `PedroPDelgado.github.io` and push these files to its `main` branch.
2. In the repository, go to **Settings → Pages → Build and deployment**. Set Source to *Deploy from a branch*, branch `main`, folder `/ (root)`.
   The site is then live at https://pedropdelgado.github.io after a minute or two.
3. Buy the domain `pdelgado.dev` from any registrar. If you pick another name, change the line in `CNAME` and `url` in `_config.yml`.
4. In the registrar's DNS settings, add:

   | Type  | Name  | Value |
   |-------|-------|-------|
   | A     | @     | 185.199.108.153 |
   | A     | @     | 185.199.109.153 |
   | A     | @     | 185.199.110.153 |
   | A     | @     | 185.199.111.153 |
   | AAAA  | @     | 2606:50c0:8000::153 |
   | AAAA  | @     | 2606:50c0:8001::153 |
   | AAAA  | @     | 2606:50c0:8002::153 |
   | AAAA  | @     | 2606:50c0:8003::153 |
   | CNAME | www   | pedropdelgado.github.io |

5. Back in **Settings → Pages**, enter `pdelgado.dev` as the custom domain. Once GitHub offers it, tick **Enforce HTTPS**. `.dev` addresses only open over HTTPS, so the site appears on the new domain after GitHub issues the certificate, usually within an hour.
6. Verify the domain in your GitHub account's **Settings → Pages**, so nobody else can point it at their site.

If anything here differs from what you see, GitHub's guide is at https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## Write or add a project

Each project is one Markdown file in `projects/`. To add one, copy `_templates/project.md` to `projects/<slug>.md`, follow the note at the top of it, and add a line for it under Projects in `index.html`. You can edit and publish from GitHub's web editor too.

## Update the CV

Replace `assets/Pedro_Delgado_CV.pdf`. The copy on the site leaves out the phone number.

## Preview on your own machine (optional)

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
