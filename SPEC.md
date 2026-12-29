# SPEC: blog infrastructure
Problem: Phantom needs a public place to post write-ups; content is his, this repo is only the plumbing.
Stack: Hugo (static site generator) + PaperMod theme (git submodule in themes/PaperMod, pinned to a master commit).
Hosting: GitHub Pages user site, public repo PhantomAxis/PhantomAxis.github.io, URL https://phantomaxis.github.io/.
Deploy: GitHub Actions workflow from Hugo's official guide (.github/workflows/hugo.yaml), Pages source = "GitHub Actions".
Build output (public/, resources/, .hugo_build.lock) is never committed.
In scope v1: skeleton, config, one placeholder post and About stub marked as placeholders, deploy workflow, live site.
Out of scope v1: real posts, About text, custom domain, analytics, comments.
Done when: push to main -> Actions run green -> https://phantomaxis.github.io/ serves the PaperMod site with the placeholder.
Versions: local Hugo v0.170.1 (standard build, not extended; CI pins the version from Hugo's guide); PaperMod requires Hugo >= 0.158.0 (theme.toml min_version).

## 2026-12-29: portfolio
The site is now also a portfolio: someone hiring a security intern should see who I am, what I've done and how to reach me in 30 seconds.
Pages: Home (intro + latest posts), Projects, Posts, About. Same theme and URL, no custom layouts or CSS.
