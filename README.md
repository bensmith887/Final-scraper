# Multi-Site E-Commerce Scraper API

A flexible, multi-site e-commerce scraper API built with Node.js, Express, and Puppeteer. Supports Tool Station out of the box and can be configured to scrape any e-commerce website.

## Features

- ✅ Tool Station search and product details
- ✅ Dynamic multi-site scraping with custom CSS selectors
- ✅ API key authentication
- ✅ In-memory caching (1 hour)
- ✅ CORS enabled
- ✅ Railway deployment ready

## API Endpoints

### 1. Health Check
```
GET /
```

Returns API status and available endpoints.

### 2. Tool Station Search
```
POST /api/search
Headers: { "x-api-key": "your_api_key" }
Body: { "query": "drill", "page": 1 }
```

### 3. Tool Station Product Details
```
GET /api/product/:productCode
Headers: { "x-api-key": "your_api_key" }
```

### 4. Multi-Site Scraper
```
POST /api/scrape
Headers: { 
  "x-api-key": "your_api_key",
  "Content-Type": "application/json"
}
Body: {
  "siteConfig": {
    "name": "Site Name",
    "searchUrl": "https://example.com/search?q={query}",
    "selectors": {
      "productCard": ".product",
      "title": ".title",
      "price": ".price",
      "image": "img",
      "link": "a"
    }
  },
  "query": "search term"
}
```

## Deployment to Railway

### Option 1: Deploy from GitHub

1. Push this code to a GitHub repository
2. Go to [Railway](https://railway.app)
3. Click "New Project" → "Deploy from GitHub repo"
4. Select your repository
5. Add environment variable:
   - `API_KEY`: Your API key (generate a secure random string)
6. Railway will automatically detect and deploy

### Option 2: Deploy with Railway CLI

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Initialize project
railway init

# Add environment variable
railway variables set API_KEY=your_api_key_here

# Deploy
railway up
```

## Environment Variables

- `API_KEY`: Required. Your API key for authentication
- `PORT`: Optional. Defaults to 3000

## Local Development

```bash
# Install dependencies
npm install

# Create .env file
echo "API_KEY=test_key_123" > .env

# Start server
npm start
```

## Testing

```bash
# Health check
curl http://localhost:3000/

# Tool Station search
curl -X POST http://localhost:3000/api/search \
  -H "x-api-key: test_key_123" \
  -H "Content-Type: application/json" \
  -d '{"query":"drill","page":1}'

# Multi-site scraper
curl -X POST http://localhost:3000/api/scrape \
  -H "x-api-key: test_key_123" \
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

## Site Configuration Examples

### Tool Station
```json
{
  "name": "Tool Station",
  "searchUrl": "https://www.toolstation.com/search?q={query}",
  "selectors": {
    "productCard": ".product-card",
    "title": ".product-title, h3",
    "price": ".price",
    "image": "img",
    "link": "a"
  }
}
```

### Screwfix
```json
{
  "name": "Screwfix",
  "searchUrl": "https://www.screwfix.com/search?search={query}",
  "selectors": {
    "productCard": ".product",
    "title": ".product__name",
    "price": ".product__price",
    "image": ".product__image img",
    "link": ".product__link"
  }
}
```

## Cache Management

```bash
# Clear cache
curl -X POST http://localhost:3000/api/cache/clear \
  -H "x-api-key: test_key_123"

# Get cache stats
curl http://localhost:3000/api/cache/stats \
  -H "x-api-key: test_key_123"
```

## Tech Stack

- **Node.js 18+**: Runtime
- **Express**: Web framework
- **Puppeteer**: Headless browser for scraping
- **CORS**: Cross-origin resource sharing
- **Railway**: Hosting platform

## License

MIT
