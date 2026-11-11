# SEO & Google Search Console Setup Guide

## ✅ Already Done (in your codebase)

- **Meta tags** - Description, keywords, author, canonical URLs on all pages
- **Open Graph** - For sharing on Facebook, LinkedIn, etc.
- **Twitter Cards** - For sharing on Twitter/X
- **JSON-LD** - Structured data (Person schema) on homepage
- **sitemap.xml** - Lists pages for search engines (photos is excluded)
- **robots.txt** - Points crawlers to the sitemap and tells them to ignore `/photos/`

---

## Google Search Console Setup

### 1. Add your property
1. Go to [Google Search Console](https://search.google.com/search-console)
2. Sign in with your Google account
3. Click **Add property**
4. Choose **URL prefix**
5. Enter: `https://sreerajmack.in`

### 2. Verify ownership (pick one)

**Option A: HTML tag (simple)**  
- Choose “HTML tag” verification  
- Copy the meta tag (e.g. `<meta name="google-site-verification" content="xxx">`)  
- Add it to the `<head>` of `index.html`  
- Push changes, then click **Verify**

**Option B: DNS**  
- If your domain is on Cloudflare/Namecheap etc.  
- Add the TXT record they give you to your DNS  
- Click **Verify**

**Option C: GitHub Pages**  
- If using GitHub Pages, use the HTML file method  
- Download their verification file, put in your repo root  
- Push to GitHub

### 3. Submit sitemap
1. After verification, go to **Sitemaps** (left sidebar)
2. Enter: `sitemap.xml`
3. Click **Submit**

Your sitemap URL: `https://sreerajmack.in/sitemap.xml`

### 4. Request indexing (optional)
1. Go to **URL Inspection** (left sidebar)
2. Enter `https://sreerajmack.in`
3. Click **Request indexing**

---

## Updating sitemap.xml

When you add new pages, update `sitemap.xml`:
- Add a new `<url>` block
- Set `<lastmod>` to today’s date (YYYY-MM-DD)
- Adjust `<changefreq>` and `<priority>` as needed

---

## Checklist

- [ ] Deploy site and confirm it’s live at sreerajmack.in
- [ ] Add property in Search Console
- [ ] Complete verification
- [ ] Submit sitemap
- [ ] (Optional) Request indexing for homepage
