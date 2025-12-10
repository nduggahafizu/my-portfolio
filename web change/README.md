# Unruly Movies - Secure Movie Information Platform

A legitimate, secure movie and TV show information website that provides ratings, reviews, and details about entertainment content.

## 🔒 Security Features

This website has been rebuilt with comprehensive security measures to prevent being flagged as dangerous:

### Security Headers Implemented
- ✅ **Content Security Policy (CSP)** - Prevents XSS attacks
- ✅ **X-Frame-Options: DENY** - Prevents clickjacking
- ✅ **X-Content-Type-Options: nosniff** - Prevents MIME type sniffing
- ✅ **Strict-Transport-Security (HSTS)** - Enforces HTTPS
- ✅ **Referrer-Policy** - Controls referrer information
- ✅ **Permissions-Policy** - Restricts browser features
- ✅ **X-XSS-Protection** - Additional XSS protection

### Legal & Ethical Compliance
- ✅ **No Copyright Infringement** - Uses legitimate TMDB API
- ✅ **Information Only** - No streaming or hosting of copyrighted content
- ✅ **Clear Disclaimers** - Transparent about service purpose
- ✅ **Proper Attribution** - Credits TMDB for all data
- ✅ **No Phishing** - No login/payment collection

## 🚀 Deployment Instructions

### Step 1: Get TMDB API Key (Free)
1. Go to [https://www.themoviedb.org/signup](https://www.themoviedb.org/signup)
2. Create a free account
3. Go to Settings → API → Request API Key
4. Choose "Developer" option
5. Fill in the application details
6. Copy your API key

### Step 2: Update API Key
Open `index.html` and replace:
```javascript
const API_KEY = 'YOUR_TMDB_API_KEY_HERE';
```
with your actual API key:
```javascript
const API_KEY = 'your_actual_api_key_here';
```

### Step 3: Deploy to Netlify

#### Option A: Netlify CLI
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

#### Option B: Netlify Web Interface
1. Go to [https://app.netlify.com/](https://app.netlify.com/)
2. Drag and drop the entire folder
3. Your site will be deployed automatically

#### Option C: Git Integration
1. Push this code to GitHub
2. Connect your GitHub repo to Netlify
3. Netlify will auto-deploy on every push

### Step 4: Verify Security Headers
After deployment, check your security headers:
```bash
curl -I https://your-site.netlify.app
```

Or use online tools:
- [Security Headers](https://securityheaders.com/)
- [Mozilla Observatory](https://observatory.mozilla.org/)

## 📁 File Structure

```
/vercel/sandbox/
├── index.html          # Main website file with security meta tags
├── netlify.toml        # Netlify configuration with security headers
├── _headers            # Additional headers file (backup)
└── README.md           # This file
```

## 🎯 What Changed?

### Before (Issues)
- ❌ Appeared to offer pirated streaming content
- ❌ Missing security headers
- ❌ Login/subscription forms (phishing risk)
- ❌ No clear legal disclaimer
- ❌ Flagged by browsers as dangerous

### After (Fixed)
- ✅ Legitimate information/review platform
- ✅ Comprehensive security headers
- ✅ No login or payment collection
- ✅ Clear disclaimers about service purpose
- ✅ Uses legal TMDB API
- ✅ Proper attribution and compliance

## 🛡️ Why This Won't Be Flagged

1. **Legal Content Source**: Uses official TMDB API (free and legal)
2. **No Copyright Violation**: Only displays information, not copyrighted content
3. **Security Best Practices**: Implements all recommended security headers
4. **Transparent Purpose**: Clear disclaimers about being info-only
5. **No Malicious Code**: Clean, auditable JavaScript
6. **HTTPS Enforced**: Strict Transport Security enabled
7. **No Phishing**: No credential or payment collection

## 🔍 Testing Your Site

### Check Security Score
Visit these sites after deployment:
- [https://securityheaders.com/](https://securityheaders.com/)
- [https://observatory.mozilla.org/](https://observatory.mozilla.org/)

Target Score: **A or A+**

### Check for Malware Flags
- [Google Safe Browsing](https://transparencyreport.google.com/safe-browsing/search)
- [VirusTotal](https://www.virustotal.com/)

## 📝 License & Attribution

This website uses the TMDB API but is not endorsed or certified by TMDB.

All movie and TV show data is provided by [The Movie Database (TMDB)](https://www.themoviedb.org/).

## 🆘 Support

If you still see security warnings after deploying:
1. Wait 24-48 hours for browser databases to update
2. Request a review through Google Safe Browsing
3. Ensure HTTPS is properly configured
4. Verify all security headers are present

## 🎉 Features

- 🔍 Search movies and TV shows
- 📊 View ratings and reviews
- 🎬 Discover trending content
- 📺 Browse popular TV shows
- 🔗 Direct links to TMDB for full details
- 📱 Fully responsive design
- 🌙 Modern dark theme
- ⚡ Fast and lightweight

---

**Note**: This is an information platform only. We do not host, stream, or distribute any copyrighted content.
