# A little more space

A calm, responsive Hugo site for a yoga teacher. It includes a single-page
introduction, room for regular pages and a journal, and no JavaScript or
third-party runtime dependencies. The words, name, email address and journal
entries are examples: make them your own before publishing.

## Get started

Install [Hugo](https://gohugo.io/installation/) (version 0.158.0 or newer), then:

```sh
hugo server -D
```

Open the address printed by Hugo. Run `hugo --minify` to build the site into
`public/`. Set `baseURL` in `hugo.toml` to the final site URL before deploying.
The site also works under a subdirectory, for example
`https://example.com/yoga/`.

## Make it yours

- Edit `hugo.toml` for the site name, description, email and navigation.
- Edit `data/home.yaml` for the landing-page text and offerings. The email
  buttons use the address in `hugo.toml`.
- Replace the banners (`sunrise.svg` and `dusk.svg` in `static/images/`) with
  your own images if you like; update the paths and alternative text in
  `data/home.yaml`. The included illustrations are original and can be freely
  modified.
- Offering banner colors are `marigold`, `coral` or `rose`, set per item in
  `data/home.yaml`.
- Add a page with `hugo new content/about.md`, then add it to the menu in
  `hugo.toml` if desired. Markdown pages use the default single-page template.
- Add journal entries with `hugo new content/journal/my-post.md`. Set `draft`
  to `false` when ready to publish. The journal index lists published entries
  newest first.
- Adjust the colors and typography in `assets/css/main.css`.

The site uses system fonts and ships without analytics, forms, deployment
automation, or external image requests.

## GitHub Pages preview

This preview branch includes a generated site in `docs/`. In repository
**Settings → Pages**, select **Deploy from a branch**, choose
`copilot/sunrise-theme` and `/docs`, and save. If GitHub Pages is available
for this private repository, the expected address is
`https://apinter.github.io/wifey-page/`. Check the Pages visibility setting
before enabling it: the published site may be publicly accessible even when
the repository is private.

After changing the source on this branch, rebuild and commit `docs/`:

```sh
hugo --minify --cleanDestinationDir --baseURL https://apinter.github.io/wifey-page/ --destination docs
```

The `docs/` directory is generated output; the command removes stale files
from it. Merge or copy source changes from the main site branch before
rebuilding if you want to update the preview.
