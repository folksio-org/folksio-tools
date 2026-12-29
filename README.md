# Folksio Tools

A scalable, zero-build GitHub Pages hub for hosting simple browser-based business tools under one clean URL.

## Structure

```text
.
├── .nojekyll
├── README.md
├── index.html                        # Tools directory / homepage
└── tools/
    └── business-calculators/
        └── index.html                # 7-in-1 Business Health Calculators
```

## Live URLs (once GitHub Pages is enabled)

- **Hub:** `https://<your-username>.github.io/<repo-name>/`
- **Business Health Calculators:** `https://<your-username>.github.io/<repo-name>/tools/business-calculators/`

## Adding a new tool (30 seconds)

1. Create a folder for your new tool: `tools/<tool-slug>/index.html`.
2. Open the root `index.html` and add one object to the `TOOLS` array:
   ```js
   {
     title: 'Your Tool Name',
     description: 'One-line explanation for non-tech-savvy users.',
     category: 'Finance',
     href: './tools/<tool-slug>/',
     icon: 'calculator', // any Lucide icon name
     status: 'live',
   }
   ```
3. Commit and push to `main`. GitHub Pages publishes it automatically.

## Hosting on GitHub Pages

1. Create a new **Public** repo at https://github.com/new (leave README unchecked).
2. Push this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial Folksio Tools hub with Business Health Calculators"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In GitHub, open **Settings → Pages**, pick **Deploy from a branch** → **`main`** → **`/ (root)`**, and click **Save**.
