# How to Deploy This to GitHub Pages

## Step 1: Create a GitHub Account (if you don't have one)

Go to https://github.com and sign up. Use your work email (jsullivan@sondermind.com) or personal email.

---

## Step 2: Create a New Repository

1. Go to https://github.com/new
2. **Repository name:** `lockton-pitch` (must match exactly for the URL to work)
3. **Description:** "Lockton Total Brain Solutions pitch deck (PMM rewrite)"
4. **Public** (so it can be published to GitHub Pages)
5. **DO NOT** initialize with README, .gitignore, or license
6. Click **Create repository**

---

## Step 3: Connect Your Local Repo to GitHub

GitHub will show you commands. Run these in your terminal:

```bash
cd ~/claude/lockton-pitch-rewrite

# Set your GitHub username (replace YOUR_USERNAME with your actual username)
git remote add origin https://github.com/YOUR_USERNAME/lockton-pitch.git

# Push your code
git branch -M main
git push -u origin main
```

**Example:** If your GitHub username is `jensullivan`, the command would be:
```bash
git remote add origin https://github.com/jensullivan/lockton-pitch.git
```

---

## Step 4: Enable GitHub Pages

1. Go to your repo: `https://github.com/YOUR_USERNAME/lockton-pitch`
2. Click **Settings** (top right)
3. Click **Pages** (left sidebar)
4. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**

---

## Step 5: Wait 1-2 Minutes

GitHub will build and deploy your site. Refresh the Settings > Pages page and you'll see:

> **Your site is live at `https://YOUR_USERNAME.github.io/lockton-pitch/`**

---

## Your Live URL Will Be:

```
https://YOUR_USERNAME.github.io/lockton-pitch/
```

**Example:** If your username is `jensullivan`, your deck will be at:
```
https://jensullivan.github.io/lockton-pitch/
```

---

## Troubleshooting

### "Permission denied (publickey)"
You need to authenticate with GitHub. Two options:

**Option A: Use HTTPS with Personal Access Token**
1. Go to https://github.com/settings/tokens
2. Click **Generate new token (classic)**
3. Give it a name: "Lockton pitch deploy"
4. Check **repo** scope
5. Click **Generate token**
6. Copy the token (starts with `ghp_...`)
7. When you push, use:
   ```bash
   git push -u origin main
   ```
8. Enter your GitHub username
9. For password, paste your token (not your actual password)

**Option B: Use GitHub CLI**
```bash
brew install gh
gh auth login
```

---

### "Repository not found"
Make sure you created the repo on GitHub first (Step 2) and that you're using the correct username in the remote URL.

---

### "Site not showing up"
- Wait 2-3 minutes after enabling Pages
- Make sure your repo is Public (not Private)
- Make sure the file is named `index.html` (not `index-rewrite.html`)

---

## What Gets Published

Only these files will be visible at your GitHub Pages URL:
- `index.html` (the deck itself)
- Any images/assets referenced in the HTML

Files like `CHANGES.md`, `DEPLOY.md`, `original-index.html` are in the repo but won't be publicly accessible unless someone navigates directly to them.

---

## Updating the Deck Later

If you make changes to `index.html`:

```bash
cd ~/claude/lockton-pitch-rewrite
git add index.html
git commit -m "Update copy"
git push
```

GitHub Pages will auto-rebuild in 1-2 minutes.

---

## Need Help?

Ask me! I can walk you through any of these steps or troubleshoot errors.
