# Deploying Barbers 101 To GitHub Pages

This site is a static GitHub Pages site. Publish it from the repository root on the `main` branch.

## One-Time Setup

1. Create a new GitHub repository, for example `barbers101-site`.
2. In this local folder, connect the remote:

   ```powershell
   git remote add origin https://github.com/YOUR-USERNAME/barbers101-site.git
   ```

3. Make the first commit and push:

   ```powershell
   git add .gitignore .nojekyll DEPLOY.md DESIGN.md assets index.html tailwind.theme.json tokens.json
   git commit -m "Publish static Barbers 101 site"
   git push -u origin main
   ```

4. On GitHub, open the repository settings:
   - Go to **Settings**.
   - Open **Pages**.
   - Under **Build and deployment**, set **Source** to **Deploy from a branch**.
   - Select branch `main` and folder `/root`.
   - Save.

The site will publish at:

```text
https://YOUR-USERNAME.github.io/barbers101-site/
```

## Notes

- Keep `index.html` at the repository root.
- Keep `.nojekyll` at the repository root.
- Do not commit `node_modules/`.
- GitHub Pages may take several minutes to publish after a push.

