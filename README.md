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
- Replace `static/images/practice.svg` with your own image if you like; update
  the image path and alternative text in `data/home.yaml`. The included
  illustration is original and can be freely modified.
- Add a page with `hugo new content/about.md`, then add it to the menu in
  `hugo.toml` if desired. Markdown pages use the default single-page template.
- Add journal entries with `hugo new content/journal/my-post.md`. Set `draft`
  to `false` when ready to publish. The journal index lists published entries
  newest first.
- Adjust the colors and typography in `assets/css/main.css`.

The site uses system fonts and ships without analytics, forms, deployment
configuration, or external image requests.
