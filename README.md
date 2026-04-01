# Retiro Terra Nova World 2 — Calendari

Pàgina estàtica amb l’horari del retiro (`retiro_tnw2_final.html`), favicon i dades a `Sources/`.

---

## Why nothing appeared on GitHub or Vercel

This folder only existed **on your PC**. There was **no Git repository** and **no push to GitHub**, and **no Vercel deploy** (login was never completed).

**Now this folder is a Git repo** with an initial commit on branch `main`. You still need to **create the GitHub repo** and **push**, then **connect Vercel**.

---

## 1. Create the repository on GitHub

1. Open [github.com/new](https://github.com/new).
2. **Repository name:** e.g. `retiro-tnw2` (any name you like).
3. Choose **Private** or **Public**.
4. **Do not** add README, .gitignore, or license (this project already has them).
5. Click **Create repository**.

---

## 2. Push this folder to GitHub

In PowerShell (adjust `YOUR_USER` and `YOUR_REPO`):

```powershell
cd "c:\Users\xaviv\Documents\Cursor\06-Retiro_2_TNW"
git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
git push -u origin main
```

If GitHub shows SSH instead:

```powershell
git remote add origin git@github.com:YOUR_USER/YOUR_REPO.git
git push -u origin main
```

After this, the project will show on **GitHub**.

---

## 3. Deploy on Vercel (from GitHub)

1. Log in at [vercel.com](https://vercel.com) (Sign up with GitHub is easiest).
2. **Add New…** → **Project**.
3. **Import** the repository you just pushed.
4. Leave defaults: **Framework Preset** “Other” or static, **Root Directory** `./`, no build command.
5. Click **Deploy**.

`vercel.json` already maps `/` to `retiro_tnw2_final.html`. Your site will get a URL like `https://YOUR_PROJECT.vercel.app`.

---

## Alternative: deploy without GitHub (CLI only)

```powershell
cd "c:\Users\xaviv\Documents\Cursor\06-Retiro_2_TNW"
npx vercel login
npx vercel --prod
```

This uploads from your machine; the project still won’t appear on GitHub unless you also do steps 1–2.

---

## Local notes

- `.vercel` is gitignored (created after `vercel` CLI runs).
- Branch: `main`.
