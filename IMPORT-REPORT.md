# Import report: The Centerline Collective

Imported from page.zip on 2026-12-03 with `openspace import html`.
Sources: the page's HTML and CSS. 1 requests.

## Summary

- **3** pages, **0** collection items in 0 collection(s)
- **0** media files (0.0 MB) downloaded into `media/`
- **0** redirects so old addresses keep working
- **6** item(s) need your attention (below)

## Pages

| Old address | OpenSpace | Title | Sections | Blocks |
| --- | --- | --- | ---: | ---: |
| `/` | `/` | Come home to your power. | 5 | 11 |
| `/men` | `/men` | Meet the men. | 5 | 5 |
| `/resources` | `/resources` | Listen. Watch. Read. | 8 | 17 |

## Design

The look was recreated with OpenSpace's own design system (Site Styles tokens, section color themes, layouts and section presets), not by copying the original site's CSS or code.

- Brand color #d2692a (the site's accent color).
- Fonts on the original site: Oswald / Source Sans 3 → pairing "Playfair Display & Source Sans 3" (Playfair Display / Source Sans 3), same family for Source Sans 3. Licensed fonts can be uploaded in Site Styles → Fonts.
- Type scale on the original site: Heading 1 is 2.3× body text. Density "comfortable" from the section heights.
- The contrast solver adjusted 6 color pairing(s) so every section theme meets WCAG AA (e.g. light accent-hover, light accent-pressed).
- Page background #141412 on the original site → #fef9f5 (text contrast 15.5:1).

Design check: 0 error(s), 7 warning(s).

- warning (site): Your custom text color is hard to read in the light theme: it needs 4.5:1 against surface. It's adjusted automatically when published.
- warning (site): Your custom text-muted color is hard to read in the light theme: it needs 4.5:1 against surface. It's adjusted automatically when published.
- warning (site): Your custom accent color is hard to read in the light theme: it needs 3:1 against surface. It's adjusted automatically when published.
- warning (/): Four sections in a row use the dark color theme, so the page reads as one long block.
- warning (/men): “Meet the men.” has no clear call to action — nothing tells visitors what to do next.
- warning (/men): Four sections in a row use the dark color theme, so the page reads as one long block.
- warning (/resources): Four sections in a row use the dark color theme, so the page reads as one long block.

## Needs attention

### Links

- Link to /resources.html led to a page that wasn't imported; it now points at the home page. Point it at the right page. _(/)_
- Link to /men.html led to a page that wasn't imported; it now points at the home page. Point it at the right page. _(/)_
- Text link to /resources.html led to a page that wasn't imported; the link was removed. _(/men)_

## Not moved by the importer

- Scripts, animations and anything rendered only by JavaScript (try `--render` for script-built pages).
- Server-side features: shops, logins, search, comments.
- Form submissions, newsletter subscribers, member accounts and comments.
- Analytics and SEO history (search engines follow the redirects).

## Next steps

1. `npm install`, then `npx openspace check` (it should report no errors) and `npx openspace dev` to look around.
2. Bring it to visual parity with Claude: in this folder run `claude`, then `/openspace:migrate https://site.openspace.invalid` (or ask Claude to compare each page with the original). It screenshots both sites at desktop and mobile and adjusts presets, Site Styles and sections — never raw HTML.
3. Fix the items under **Needs attention**, then publish (push to GitHub, or `publish` with Claude).
4. Move the domain only after the new site is live and checked:
   - add the custom domain in OpenSpace (`deploy.customDomain` in `openspace.json`, or the Hub);
   - at your DNS provider (your registrar or elsewhere), point the records at the new host as the domain guide says (GitHub Pages: `A`/`CNAME` records; Cloudflare: the Pages project's records);
   - keep the old hosting until the new site serves your domain over HTTPS and the redirects work; then cancel it (and transfer the domain if you like).


## Designed sections

No sections were made into designer components.

Sections that use OpenSpace's own section designs instead:

- /: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s4" isn't a CSS property
- /: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s4" isn't a CSS property
- /: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s5" isn't a CSS property
- /: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s4" isn't a CSS property
- /: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s5" isn't a CSS property
- /men: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s5" isn't a CSS property
- /men: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s5" isn't a CSS property
- /men: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s5" isn't a CSS property
- /men: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s5" isn't a CSS property
- /men: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s4" isn't a CSS property
- /resources: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s5" isn't a CSS property
- /resources: CSS line 1: "--s1" isn't a CSS property; CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property
- /resources: CSS line 1: "--s1" isn't a CSS property; CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property
- /resources: CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property; CSS line 1: "--s5" isn't a CSS property
- /resources: CSS line 1: "--s1" isn't a CSS property; CSS line 1: "--s2" isn't a CSS property; CSS line 1: "--s3" isn't a CSS property
