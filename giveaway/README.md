# $1,000 Dining Credit Giveaway — landing page

A self-contained, mobile-first landing page for the monthly **inKind × Real Housewives of Austin**
giveaway: enter to win a **$1,000 inKind dining credit**, new winner every month, announced on
**First Thursday**.

## Use it

It's a single file — no build step, no dependencies. Open `index.html` locally, or host the
`giveaway/` folder anywhere static (Vercel, Netlify, Cloudflare Pages, S3, GitHub Pages).

## Wire up the form

By default the form validates and shows a success state without a backend. To actually collect
entries, set one constant near the bottom of `index.html`:

```js
const FORM_ENDPOINT = "https://formspree.io/f/xxxxxxx"; // or your own API / Supabase REST insert
```

It POSTs JSON with: `firstName`, `email`, `phone`, `instagram`, `source`, `enteredAt`.

## Branding notes

Direct sites (inkind.com, the inKind press kit, the Instagram account) block automated fetches,
so the palette is an *approximation* of inKind's editorial dining aesthetic plus a Real Housewives
of Austin disco-ball accent. Swap in the exact brand hex codes from
[inkind.com/press-kit](https://inkind.com/press-kit) via the CSS variables in the `:root` block at
the top of `index.html` (`--ink`, `--cream`, `--accent`, `--accent-2`).
