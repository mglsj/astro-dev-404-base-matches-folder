# Astro dev 404 when `base` matches a project folder

Minimal example for a bug in `astro dev` (tested with Astro 7.5.4).

`base` is `/docs/`, and the project root also has an unrelated file at `docs/guide.pdf`. The page at `/docs/guide.pdf` exists, but opening it directly returns 404.

## Steps

1. Run `npm install`.
2. Run `npm run dev`.
3. Open `http://localhost:4321/docs/guide.pdf` in a browser, or run:

   ```sh
   curl -i -H "Accept: text/html" http://localhost:4321/docs/guide.pdf
   ```

| Request with `Accept: text/html` | Windows | Linux |
| --- | --- | --- |
| `/docs/other.pdf/` | 200 | 200 |
| `/docs/other.pdf` | 200 | 200 |
| `/docs/guide.pdf/` | **404** | 200 |
| `/docs/guide.pdf` | **404** | **404** |

All of them should return 200, as they do with `Accept: */*`. The built site (`npm run build`, then `npm run preview`) has the page too.
