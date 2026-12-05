# GreenCaps Foundation — Operations Portal

Static web app (HTML + CSS + JS, no build step).

```
index.html
assets/css/styles.css   base layout
assets/css/glossy.css   glossy theme
assets/js/app.js        application logic
```

## Host it
- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root.
- **Vercel:** Import this repo → Framework: Other → Deploy.

## Important
- Data is stored in each user's own browser (localStorage). Use Backup & Settings → JSON backup regularly.
- Passwords are stored as salted hashes, but login runs in the browser, so treat it as a light gate, not real security.
- Change all default passwords after first login (Users & Permissions).
