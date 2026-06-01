# Lane Rush - GitHub Pages Support Site

This folder contains a simple, professional single-page website for your App Store Support URL and Privacy Policy.

## Quick Setup (5-10 minutes)

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and create a **new repository**.
2. Recommended name: `lanerush-support` or `lane-rush-support`
3. **Important**: Make the repository **Public** (required for free GitHub Pages).
4. Do **not** initialize with a README (you'll push this folder instead).

### Step 2: Push This Site to GitHub

Open Terminal and run the following commands:

```bash
cd "/Users/caveman/Documents/vibecode projects/LaneRush/support-site"

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial support site for Lane Rush"

# Add your new repository as remote (replace with your actual repo URL)
git remote add origin https://github.com/YOUR_USERNAME/lanerush-support.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub → **Settings** → **Pages** (in the left sidebar).
2. Under **Source**, select:
   - **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`
3. Click **Save**.

GitHub will take about 1 minute to publish. Your site will be live at:

**`https://YOUR_USERNAME.github.io/lanerush-support`**

### Step 4: Customize the Page

Open `index.html` and replace the following placeholders:

- `YOUR_EMAIL_HERE` → Your actual support email address (appears twice)
- Update the email link in the Support section
- (Optional) Change the support repo name in the footer if needed

### Step 5: Use the URLs in App Store Connect

- **Support URL**: `https://YOUR_USERNAME.github.io/lanerush-support`
- **Privacy Policy URL**: `https://YOUR_USERNAME.github.io/lanerush-support#privacy`

---

## Optional: Use a Custom Domain

If you want a nicer URL later (e.g. `support.lanerush.com`), you can add a custom domain in the GitHub Pages settings.

---

## File Structure

```
support-site/
├── index.html       ← Main website (edit this for content)
└── README.md        ← This file
```

---

## Need Changes?

Just edit `index.html` and push again:

```bash
git add .
git commit -m "Update support email and privacy policy"
git push
```

The site will update automatically within a minute.

---

You're all set! This site meets Apple's requirements for Support + Privacy URLs for a simple game like Lane Rush.