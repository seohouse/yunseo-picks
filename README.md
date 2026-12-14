# yunseo-picks — one link for the bio

A single-page link hub: one URL for Instagram, Threads and YouTube bios that splits traffic
between the English side (AliExpress desk picks, free and paid tools on Gumroad, long-form
guides) and the Korean side (Coupang Partners picks, blog).

`index.html` is the whole site. 36 KB, one file, **no script, no webfont, no image**
(icons are inline SVG), so it renders instantly on a phone and needs no build step.

## Stack

Plain HTML and CSS, one file, no JavaScript at all. Nothing to build and nothing to install;
the page has no logic to test, only markup and links.

## What is on the page

| Section | Contents |
|---|---|
| Desk picks (AliExpress) | 5 items — USB-C hub, keyboard, vertical mouse, charger, light bar |
| Tools & templates | 3 free calculators + 9 paid calculators/planners on Gumroad |
| Guides | index of the long-form articles, plus one article deep link |
| 한국 — 쿠팡 파트너스 & 블로그 | 2 product picks and the blog |

22 cards, all opening in a new tab. Prices are deliberately absent: coupon and sale prices
change daily, so the page sends people to the live listing instead of printing a number
that is wrong by tomorrow.

## Affiliate and advertising disclosure

Two disclosures are part of the page and must stay in it:

- Affiliate links carry `rel="nofollow sponsored noopener"` and sit inside the section they
  belong to. The English disclosure line reads: *Affiliate links — I earn a small commission
  at no extra cost to you.*
- The Korean section carries the Coupang Partners notice required by Korean law:
  *이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.*

`rel="noreferrer"` is intentionally **not** used: it can drop the referrer the affiliate
network needs to attribute a click.

## Run and deploy

```bash
open index.html                        # local preview
python3 -m http.server 8000            # or serve it
```

Upload the folder as a static site — GitHub Pages (`main` / root), Cloudflare Pages (no
build command, output `/`), or Netlify Drop. Nothing else is required.

## Editing

Colour and copy live in the `<style>` block and the three `<section>` elements. To add a
card, copy an existing `<a class="card">` block and keep its inline SVG placeholder, the
`rel` attribute and `target="_blank"`. Keep the page free of scripts and remote assets: that
is what keeps it fast.

## License

No license file, all rights reserved by default. Add one before publishing if the page is
meant to be reusable.
