# Tim McDonald Woodworks: putting the site online

Everything in the `site` folder goes up as is. `index.html` must sit at the top level, with the `img` folder next to it.

## 0. Before you upload
Tim's phone, email and TikTok are already filled in. Optional: delete the "Crown molding and trim photos coming soon." line once those photos are added.
Double-click `index.html` to check it in your browser before uploading.

## Option A: GitHub Pages (free hosting) + GoDaddy domain
1. On github.com, create a new **public** repository, for example `mcdonald-woodworks`.
2. "uploading an existing file": drag in everything inside `site` (index.html, 404.html, .nojekyll, and the img folder). Commit.
   - Windows hides `.nojekyll`; it's harmless if it doesn't come along.
3. Repository **Settings > Pages**: Source = "Deploy from a branch", Branch = `main`, folder = `/ (root)`. Save.
   After a minute it's live at `https://YOURNAME.github.io/mcdonald-woodworks/`.
4. Custom domain, same Pages screen: type `www.yourdomain.com` and Save (GitHub adds a CNAME file itself).
5. GoDaddy > My Products > the domain > **DNS**:
   - Edit the `www` CNAME record to point to `YOURNAME.github.io`.
   - Delete the GoDaddy "Parked" A record for `@`, then add four A records for `@`:
     185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - If GoDaddy has a "Website forwarding" or Website Builder site on the domain, turn it off first or it fights these records.
6. Back in GitHub Pages, once the domain check goes green (minutes to a few hours), tick **Enforce HTTPS**.

## Option B: GoDaddy hosting only (cPanel / Web Hosting plan)
1. GoDaddy > My Products > Web Hosting > **cPanel Admin** > **File Manager**.
2. Open `public_html`, delete any GoDaddy placeholder `index.html`, then **Upload** the zip `tim-website-site.zip` and use **Extract**.
   Make sure `index.html` ends up directly in `public_html`, not in a subfolder.
3. Visit the domain. Done.
Note: GoDaddy *Website Builder* plans can't take uploaded HTML; that needs Option A or a Web Hosting plan.

## Later changes
Edit `index.html`, upload it again over the old one. To add a photo: drop the .jpg into `img/` and add a line to the matching list near the bottom of `index.html` (thrones, carvings or jobs), copying the format of the lines already there.
