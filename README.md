# Podcast Guest Graph

An interactive map of podcast guests: click a person to see every podcast
they have been on; click a podcast to see its guests, and follow the links
between people who share a show.

**Live site:** [Podcast Guest Graph](https://muse.ai/s/podcast-guest-graph-xml6xixzpxkxrxwxmm/7Yn-VFoELlMBmM9-rNIhgJdMEfqPqhMLJ9TnEhLfxu8)

## Files

- `index.html` — the whole site: one self-contained page (markup, styles,
  and the dataset are all in this file). No build step, no server, no database.
- `data.json` — the dataset on its own (people, podcasts, appearances),
  in the same shape the page uses, for reuse in other tools.

## Run it

Open `index.html` in a browser, or serve the folder with any static host
(GitHub Pages, Netlify, Vercel, Cloudflare Pages).

## Add a guest or a show

Edit the `PEOPLE`, `PODCASTS`, and `APPEARANCES` lists near the top of the
script in `index.html`, and add a position for the new node in `POS`.
The graph, directory cards, and counts rebuild from the data.

## License

MIT — fork it, change it, host your own copy.
