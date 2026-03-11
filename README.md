# Evernorth — Care Navigator

A React demo showcasing clinical triage connected to virtual care pathways.

---

## Run locally

```bash
npm install
npm run dev
```

Open **http://localhost:5173** in your browser.

---

## Deploy to Vercel (GitHub)

### 1. Create a GitHub repo

On [github.com](https://github.com) → **New repository** → name it `evernorth-care-navigator` (or your preferred name).

### 2. Push this project

```bash
cd evernorth-care-navigator
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/evernorth-care-navigator.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

### 3. Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with **GitHub**
2. Click **Add New** → **Project**
3. Import `evernorth-care-navigator` from your GitHub
4. Vercel auto-detects Vite — click **Deploy**

Your app will be live at `https://evernorth-care-navigator.vercel.app` (or similar).

---

## Build for production

```bash
npm run build
```

Output goes to `dist/`.
