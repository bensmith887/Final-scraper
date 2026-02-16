# Railway Deployment Guide

## Quick Start (5 minutes)

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com/new)
2. Create a new repository (e.g., `multi-site-scraper`)
3. Make it **Public** or **Private** (your choice)
4. **Don't** initialize with README (we have our own files)
5. Click "Create repository"

### Step 2: Upload Files to GitHub

You have two options:

**Option A: Upload via GitHub Web Interface (Easiest)**

1. On your new repository page, click "uploading an existing file"
2. Drag and drop ALL files from the `multi-site-scraper-fresh` folder:
   - `server.js`
   - `scraper.js`
   - `package.json`
   - `railway.json`
   - `Dockerfile`
   - `README.md`
   - `.gitignore`
3. Add commit message: "Initial commit - Multi-site scraper"
4. Click "Commit changes"

**Option B: Upload via Git Command Line**

```bash
cd multi-site-scraper-fresh
git init
git add .
git commit -m "Initial commit - Multi-site scraper"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/multi-site-scraper.git
git push -u origin main
```

### Step 3: Deploy to Railway

1. Go to [Railway.app](https://railway.app)
2. Click "New Project"
3. Select "Deploy from GitHub repo"
4. Authorize Railway to access your GitHub (if first time)
5. Select your `multi-site-scraper` repository
6. Railway will start deploying automatically

### Step 4: Add Environment Variable

1. In Railway dashboard, click on your project
2. Go to "Variables" tab
3. Click "New Variable"
4. Add:
   - **Key**: `API_KEY`
   - **Value**: Generate a secure key (or use this one):
     ```
     ms_scraper_b068d82c580c157d0b23a256c8e092385e67fb061f564c5df71c3b22440904a6
     ```
5. Click "Add"
6. Railway will automatically redeploy

### Step 5: Get Your API URL

1. In Railway dashboard, go to "Settings" tab
2. Scroll to "Domains" section
3. Click "Generate Domain"
4. Copy your Railway URL (e.g., `https://multi-site-scraper-production.up.railway.app`)

### Step 6: Test Your API

```bash
# Replace YOUR_RAILWAY_URL with your actual Railway URL
# Replace YOUR_API_KEY with your actual API key

# Test health check
curl https://YOUR_RAILWAY_URL/

# Test Tool Station search
curl -X POST https://YOUR_RAILWAY_URL/api/search \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"drill","page":1}'

# Test multi-site scraper
curl -X POST https://YOUR_RAILWAY_URL/api/scrape \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "siteConfig": {
      "name": "Tool Station",
      "searchUrl": "https://www.toolstation.com/search?q={query}",
      "selectors": {
        "productCard": ".product-card",
        "title": ".product-title, h3",
        "price": ".price",
        "image": "img",
        "link": "a"
      }
    },
    "query": "drill"
  }'
```

## Troubleshooting

### Build Timeout

If Railway build times out (common with Puppeteer):

1. Railway will retry automatically
2. Usually succeeds on 2nd or 3rd attempt
3. If it keeps failing, check the logs for specific errors

### API Returns 403

- Check that you're sending the correct API key in `x-api-key` header
- Verify the API_KEY environment variable is set in Railway

### No Products Returned

- The scraper is working, but CSS selectors might need adjustment
- Test the site manually to verify the selectors
- Some sites may block scraping (use different selectors or wait times)

## Cost

Railway pricing:
- **Free tier**: $5 credit/month (usually enough for testing)
- **Hobby plan**: $5/month for 500 hours
- **Pro plan**: $20/month for unlimited usage

Typical usage: ~$5-10/month for moderate scraping

## Updating Your Deployment

To update your code:

1. Make changes to your files
2. Commit and push to GitHub:
   ```bash
   git add .
   git commit -m "Update scraper"
   git push
   ```
3. Railway automatically detects changes and redeploys

## For Lovable Integration

Once deployed, use these details in Lovable:

**API Base URL**: `https://YOUR_RAILWAY_URL` (from Step 5)
**API Key**: `YOUR_API_KEY` (from Step 4)

**Endpoints:**
- `POST /api/search` - Tool Station search
- `GET /api/product/:code` - Tool Station product details
- `POST /api/scrape` - Multi-site scraper

See README.md for detailed API documentation and examples.
