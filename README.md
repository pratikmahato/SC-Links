# SC-Links

A simple link page for a small business. It puts your shop, directions, phone number, reviews and social pages behind one link that you can share in a bio, on a card or as a QR code.

It is plain HTML and CSS with nothing to install or build, so you can copy it, change the text and links, and host it for free.

**Live example:** [links.sarjina.com.np](https://links.sarjina.com.np), made for Sarjina Collection, a flower, gift and custom dress shop in Bharatpur, Nepal.

<img src="docs/screenshot.png" alt="The link page on a phone, with buttons for the shop, stamp card, directions, phone, Google review and social pages" width="300">

## What you get

- Large buttons for your main links, with smaller ones for directions and calls
- Sections for reviews and social pages
- A layout that fits phones, tablets and computers
- A preview image and text for when the link is shared
- Icons for the browser tab and the phone home screen
- A matching "page not found" page
- No cookies, analytics or tracking code. The only outside request is for Google Fonts.

## Make it yours

1. Click **Fork** on GitHub, or download the code.
2. Open `index.html` and change the shop name, tagline, button text and links.
3. Replace every `links.sarjina.com.np` and `sarjina.com.np` address with your own. They appear in `index.html`, `404.html` and `CNAME`.
4. Change the name in `404.html` and `site.webmanifest`.
5. Replace the images with your own, keeping the same file names:

| File | Size | Used for |
| --- | --- | --- |
| `logo.webp` | 560 × 560 | Logo on the page |
| `og-image.jpg` | 1200 × 630 | Preview when the link is shared |
| `favicon.ico`, `favicon-32.png` | 16 to 48, 32 × 32 | Browser tab |
| `apple-touch-icon.png` | 180 × 180 | iPhone home screen |
| `icon-192.png`, `icon-512.png` | 192 × 192, 512 × 512 | Android home screen |

### Change the colors

The colors are at the top of the `<style>` block in `index.html`, and again in `404.html`:

```css
--green: #364e3a;  /* text and main buttons */
--rose:  #b85069;  /* headings and highlights */
--gold:  #a77931;  /* thin lines */
--cream: #fff8ef;  /* background */
--dim:   #5d705f;  /* small text */
```

If you change the background, also update `theme-color` in both pages and the two colors in `site.webmanifest`.

### Add a button

Copy an existing button in `index.html` and change its link, icon and text:

```html
<a class="btn" href="https://example.com" target="_blank" rel="noopener">
  <span class="ico"><!-- your SVG icon --></span>
  <span class="t"><b>Button name</b><small>Short description</small></span>
</a>
```

Use `class="btn wide"` inside the first group for a full-width main button.

### If you edit the script

The page has one small script that keeps the footer year current. A security rule (the `Content-Security-Policy` tag) only allows that exact script. If you change it, or add another one, update the `sha256` value in that tag or the browser will block it.

## Preview it on your computer

Run this in the project folder, then open <http://localhost:8000>:

```sh
python3 -m http.server 8000
```

Opening `index.html` directly will not show the logo, because the image paths start from the site's root.

## Put it online

Any static host works. For GitHub Pages:

1. Put your own domain in `CNAME` and point its DNS to GitHub Pages.
2. In your repository, open **Settings > Pages**.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`.

No custom domain? Delete `CNAME` and name the repository `your-username.github.io`. At an address like `your-username.github.io/SC-Links/`, the logo and icons will not load, because their paths start from the site's root.

## License

The code is under the [MIT License](LICENSE), so you can use, change and share it, including for business. Keep the copyright notice in your copy.

The Sarjina Collection name, logo and brand images are not part of that license. Please replace them with your own.
