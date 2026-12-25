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

## Put it online (Porkbun Static Hosting)

Every push to `main` runs a GitHub Action (`.github/workflows/deploy.yml`) that builds the site, without drafts, and puts the
finished files on a branch called `deploy`. Porkbun serves that branch.

One-time setup:

1. Push to `main`, then check the repository's **Actions** tab on GitHub for a green tick. This creates the `deploy` branch.
2. In Porkbun, open **Domain Management** and click the Static Hosting icon for rhimakes.com.
3. Under **GitHub Connect**, click **connect**, choose **Only select repositories**, and pick this one.
4. Back in Porkbun, select the repository, then the **`deploy`** branch (not `main`).
5. Use Porkbun's **URL forwarding** to send rhimaking.com to https://rhimakes.com.

From then on, `git push` publishes. Don't edit the `deploy` branch by hand: it is replaced on every push.

When you update Hugo on your computer, change `HUGO_VERSION` in `deploy.yml` to match `hugo version`.
