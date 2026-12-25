# RhiMakes

The source for rhimakes.com: a Hugo site with an old-web journal and image-led project pages.

## Run it on your computer

```sh
sudo snap install hugo        # or the .deb "extended" build from github.com/gohugoio/hugo/releases
cd rhimakes-site
hugo server                   # then open http://localhost:1313
```

The page reloads each time you save a file. Grey boxes mark photos that aren't there yet; the terminal prints a
"picture: ... not found" warning for each one, and both go away once the photo is in place.

## Writing

Every post and project is a folder holding an `index.md` plus its photos.

```sh
hugo new content journal/2027-01-05-spoon-carving/index.md
hugo new content projects/indigo-quilt/index.md
```

New posts start as drafts: `hugo server -D` shows them, and they go live when you change `draft: true` to `false`.

**Journal posts** are plain Markdown in a narrow column. To show a small photo beside the post on the homepage, add it to the
folder and set `thumbnail: "thumb.jpg"` in the front matter.

**Projects** take a `hero` photo (full width), a `details` list (materials, tools…), and three photo shortcodes in the body:

```
{{< pair left="a.jpg" right="b.jpg" alt-left="…" alt-right="…" caption="…" >}}   two tall photos side by side
{{< wide src="detail.jpg" alt="…" caption="…" >}}                                one wide photo
{{< grid src="1.jpg 2.jpg 3.jpg" caption="…" >}}                                 square photos, three across
```

Photos can be any size; Hugo makes smaller copies when it builds. Use JPG or PNG (not HEIC, GIF or SVG).
`topics: ["wood", "textiles"]` in the front matter builds the topic pages and the sidebar list.

Site-wide settings (tagline, About blurb, link colour, email, the "Elsewhere" links) are in `hugo.toml`.
Put a square photo at `static/images/portrait.jpg` for the sidebar. Colours and fonts are in `static/css/site.css`.

## Put it online (Cloudflare Pages, free)

1. Make a GitHub repository and push this folder to it.
2. In the Cloudflare dashboard: **Workers & Pages → Create → Pages → Connect to Git**, and choose the repository.
   - Framework preset: **Hugo**
   - Build command: `hugo --gc --minify`
   - Build output directory: `public`
   - Environment variable: `HUGO_VERSION` = the number `hugo version` prints on your computer (for example `0.152.2`)
3. Deploy. You get a `*.pages.dev` address to check it.
4. Connect rhimakes.com. Cloudflare Pages needs the domain's DNS to be on Cloudflare to use the bare domain:
   - In Cloudflare, **Add a domain → rhimakes.com** (free plan). It shows you two nameservers.
   - In Porkbun, open rhimakes.com → **Authoritative nameservers** and replace Porkbun's with Cloudflare's two.
     Porkbun stays your registrar and keeps billing the renewal; only DNS moves.
   - Back in the Pages project: **Custom domains → add `rhimakes.com` and `www.rhimakes.com`**. HTTPS is set up for you.
5. Leave rhimaking.com at Porkbun and use Porkbun's **URL forwarding** to send it to https://rhimakes.com.

If you want an address like hello@rhimakes.com once DNS is on Cloudflare, set it up with Cloudflare's **Email Routing** (Porkbun's
email forwarding only works while Porkbun runs the DNS).

From then on, `git push` publishes: Cloudflare rebuilds the site in a minute or two.
