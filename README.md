# Srushti Dharmale - Creative Portfolio

A minimal, elegant portfolio website showcasing styling, art direction, branding, and product design work.

## Quick Start

### Run Locally

Double-click `index.html` to open in your browser, or use a local server:

```bash
cd portfolio
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

## Deploy to GitHub Pages

Follow these steps to make your portfolio live on the web.

### Step 1: Initialize a Git Repository

From your terminal, navigate to your portfolio folder and initialize Git:

```bash
cd /path/to/portfolio
git init
git add .
git commit -m "Initial portfolio site"
```

### Step 2: Create a Repository on GitHub

1. Go to https://github.com/new
2. Create a new repository named `portfolio`
3. Do NOT initialize it with README, .gitignore, or license files (you already have content locally)
4. Click "Create repository"

### Step 3: Connect and Push to GitHub

Copy the commands GitHub shows and run them in your terminal:

```bash
git remote add origin https://github.com/srushtidharmale/portfolio.git
git branch -M main
git push -u origin main
```

(Replace `srushtidharmale` with your GitHub username if different.)

### Step 4: Enable GitHub Pages

1. On GitHub, open your repository at https://github.com/srushtidharmale/portfolio
2. Go to **Settings** (top right)
3. Scroll to **Pages** (left sidebar)
4. Under "Source," select **main** branch and **/root** folder
5. Click **Save**

GitHub will process for 30 seconds to 2 minutes, then show your live URL:
`https://srushtidharmale.github.io/portfolio/`

Your portfolio is now live!

## Making Changes

After deployment, any updates are simple:

```bash
git add .
git commit -m "Update portfolio"
git push
```

GitHub Pages will refresh your site automatically within a minute.

## File Structure

```
portfolio/
  index.html       (All HTML, CSS, and SVGs in one file)
  README.md        (This file)
  .gitignore       (Optional, to exclude system files)
```

## Contact

Email: srushtd1@umbc.edu
GitHub: https://github.com/srushtidharmale
