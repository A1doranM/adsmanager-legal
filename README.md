# AdsManager Legal Site

Static HTML hosting for the Privacy Policy and Terms of Service. Served
via GitHub Pages at a permanent URL — independent of the AdsManager
application's ngrok tunnel — so Meta's periodic re-checks of the
Privacy URL never see a 404.

## Deploy in 60 seconds

1. Create a new **public** GitHub repo, e.g. `adsmanager-legal`.
2. Drop these files in the root:
   - `index.html` (lists both languages)
   - `privacy.html` (Ukrainian, default)
   - `privacy-en.html`
   - `terms.html` (Ukrainian)
   - `terms-en.html`
   - `data-deletion.html` (Meta's User Data Deletion Instructions URL points here)
3. Push to `main`.
4. Repo → Settings → Pages → Source: `main` / `(root)` → Save.
5. Wait ~30 seconds. Your URLs:
   - `https://<github-username>.github.io/adsmanager-legal/privacy.html`
   - `https://<github-username>.github.io/adsmanager-legal/terms.html`
   - `https://<github-username>.github.io/adsmanager-legal/data-deletion.html`
6. Paste the three URLs into:
   - Meta App Settings → Basic → **URL Политики конфиденциальности** = `.../privacy.html`
   - Meta App Settings → Basic → **URL-адрес Пользовательского соглашения** = `.../terms.html`
   - Meta App Settings → Basic → **URL инструкций для удаления данных** = `.../data-deletion.html`

## Custom domain (optional, ~30s once you have a domain)

If you own a domain, add a `CNAME` file to the repo with the host
(e.g. `legal.adsmanager.example`) and point a CNAME DNS record at
`<github-username>.github.io`. GitHub Pages provisions the SSL cert
automatically.
