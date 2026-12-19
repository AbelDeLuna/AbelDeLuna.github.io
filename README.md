# deluna.dev

One-page personal site for Abel de Luna, hosted free on GitHub Pages.

- `index.html`: the whole site. Resume content is in the `jobs`, `langs` and `tools` lists near the bottom; edit those to update it.
- `CNAME`: tells GitHub Pages to serve this site at deluna.dev.

## Put it live
1. GitHub: create a public repository named `AbelDeLuna.github.io`, then "uploading an existing file" and add `index.html`, `CNAME` and this README. Commit.
2. Repo Settings > Pages: Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save. Custom domain should read `deluna.dev`.
3. Namecheap > Domain List > deluna.dev > Manage > Advanced DNS. Delete the parking records, then add:
   - A Record, host `@`, value `185.199.108.153`
   - A Record, host `@`, value `185.199.109.153`
   - A Record, host `@`, value `185.199.110.153`
   - A Record, host `@`, value `185.199.111.153`
   - CNAME Record, host `www`, value `abeldeluna.github.io.`
4. Back in Settings > Pages, tick "Enforce HTTPS" once it's offered (can take up to 24 hours). .dev sites only open over HTTPS, so deluna.dev shows an error until then.
5. Namecheap > deluna.space > Manage > Redirect Domain: source `deluna.space`, destination `https://deluna.dev`; add the same for `www.deluna.space`. Remove other A, CNAME or URL redirect records for those hosts.
