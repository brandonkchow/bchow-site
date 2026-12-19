# bchow.dev

Single-file AMOLED CRT portfolio for Brandon Chow, data and AI engineer in Edmonton. Live at [bchow.dev](https://bchow.dev).

Everything you see on the page is text. There are no images on the site itself. The bust, the colliding logos, the fluid-mechanics gas pipe, the meshed gears, and the sharingan morph are character grids drawn on HTML5 Canvas and recomputed every frame, so the art animates, ripples, and stays sharp at any size instead of sitting there as a picture. The one image file in this repo, `og-image.jpg`, never appears on the page. It exists only so link previews render properly when the site is shared.

The whole site is one static `index.html`, about 2.2 MB, most of it packed ASCII art data. Seven sections (home, about, stack, philosophy, commandments, resume, portfolio) live in that file with hash routing, so `bchow.dev/#resume` deep-links and browser back/forward works. Carousel and simple views stay in sync. CRT scanlines, a true-black `#000000` background, Instrument Serif paired with monospace, and lowercase type carry the look. Keyboard shortcuts and reduced-motion support are built in, and canvas animation pauses when it is not visible.

No build step, no framework, no server, no database. Push to `main` and Cloudflare Pages deploys it. The head carries the discoverability work: canonical URL, Open Graph and Twitter cards, Person structured data tying the site to my GitHub and LinkedIn, plus `robots.txt` and `sitemap.xml`. Security headers in `_headers` set a content security policy, nosniff, a strict referrer policy, and frame denial.

Open source. Read the code, fork the techniques, build your own version.

## License

Code is MIT licensed, see [LICENSE](LICENSE). Site content, copy, and ASCII artwork are all rights reserved.
