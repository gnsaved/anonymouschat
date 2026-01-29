# Deployment Guide

This guide covers various ways to deploy your Anonymous Chat application.

## Table of Contents

1. [GitHub Pages (Recommended)](#github-pages)
2. [Netlify](#netlify)
3. [Vercel](#vercel)
4. [Firebase Hosting](#firebase-hosting)
5. [Traditional Web Server](#traditional-web-server)
6. [Docker](#docker)

---

## GitHub Pages

**Best for**: Free hosting, automatic deployment, version control

### Initial Setup

1. **Fork or clone this repository**
   ```bash
   git clone https://github.com/yourusername/anonymous-chat-app.git
   cd anonymous-chat-app
   ```

2. **Push to your GitHub repository**
   ```bash
   git remote set-url origin https://github.com/yourusername/anonymous-chat-app.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Click **Settings** → **Pages**
   - Under "Source", select:
     - Branch: `main`
     - Folder: `/ (root)`
   - Click **Save**

4. **Wait for deployment** (2-3 minutes)
   - GitHub will build your site automatically
   - You'll see a green checkmark when ready
   - Your site will be live at: `https://yourusername.github.io/anonymous-chat-app/`

### Automatic Deployment

The included GitHub Actions workflow (`.github/workflows/deploy.yml`) automatically deploys changes:

```bash
# Make changes to your code
git add .
git commit -m "Update chat features"
git push origin main

# GitHub Actions will deploy automatically!
# Check the "Actions" tab to see progress
```

### Custom Domain

1. In Settings → Pages, add your custom domain
2. Create a `CNAME` file:
   ```bash
   echo "chat.yourdomain.com" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push origin main
   ```
3. Update your DNS records (see GitHub's guide)

---

## Netlify

**Best for**: Drag-and-drop deployment, instant previews

### Method 1: Drag and Drop

1. Go to [netlify.com](https://netlify.com)
2. Sign up or log in
3. Drag the entire `anonymous-chat-app` folder onto the deploy zone
4. Get instant URL like: `https://random-name.netlify.app`

### Method 2: Git Integration

1. Push your code to GitHub (see above)
2. Go to Netlify dashboard
3. Click "Add new site" → "Import an existing project"
4. Connect to GitHub and select your repository
5. Build settings:
   - Build command: (leave empty)
   - Publish directory: `/`
6. Click "Deploy site"

### Custom Domain on Netlify

1. Go to Site settings → Domain management
2. Click "Add custom domain"
3. Follow the DNS instructions

---

## Vercel

**Best for**: Fast edge network, GitHub integration

### Deployment Steps

1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "New Project"
4. Import your GitHub repository
5. Configure:
   - Framework Preset: Other
   - Build Command: (leave empty)
   - Output Directory: ./
6. Click "Deploy"

Your app will be live at: `https://your-project.vercel.app`

### Vercel CLI (Alternative)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd anonymous-chat-app
vercel

# Follow the prompts
```

---

## Firebase Hosting

**Best for**: Google Cloud integration, fast CDN

### Setup

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Initialize Firebase in your project
cd anonymous-chat-app
firebase init hosting

# Configure:
# - Public directory: .
# - Single-page app: Yes
# - GitHub integration: Optional

# Deploy
firebase deploy
```

Your app will be at: `https://your-project.firebaseapp.com`

---

## Traditional Web Server

**Best for**: Self-hosting, full control

### Apache

1. Upload `index.html` to your web server
2. Place in `/var/www/html/chat/` or similar
3. Access via: `https://yourdomain.com/chat/`

### Nginx

1. Upload files to `/usr/share/nginx/html/chat/`
2. Optional nginx config:
   ```nginx
   location /chat {
       alias /usr/share/nginx/html/chat;
       try_files $uri $uri/ /chat/index.html;
   }
   ```

### Python HTTP Server (Local Testing)

```bash
cd anonymous-chat-app
python -m http.server 8000
# Visit: http://localhost:8000
```

---

## Docker

**Best for**: Containerized deployment, consistency

### Create Dockerfile

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Build and Run

```bash
# Build image
docker build -t anonymous-chat .

# Run container
docker run -d -p 8080:80 anonymous-chat

# Access at: http://localhost:8080
```

### Docker Compose

```yaml
version: '3'
services:
  chat:
    image: nginx:alpine
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html
    ports:
      - "8080:80"
```

Run with:
```bash
docker-compose up -d
```

---

## Important Notes

### Storage API Consideration

⚠️ **Important**: The app currently uses `window.storage` API provided by Claude.ai. For production deployment, you'll need to:

1. **Implement backend storage** using:
   - Firebase Realtime Database
   - Supabase
   - MongoDB Atlas
   - Your own REST API
   - WebSocket server

2. **Update the JavaScript** to use your chosen storage solution

### Example Firebase Integration

```javascript
// Replace window.storage calls with Firebase
import { getDatabase, ref, set, get } from 'firebase/database';

async function saveMessage(chatId, message) {
    const db = getDatabase();
    const messagesRef = ref(db, `chats/${chatId}/messages`);
    await set(messagesRef, message);
}
```

---

## Troubleshooting

### GitHub Pages 404 Error
- Wait 2-3 minutes after enabling Pages
- Check repository visibility (must be public or have Pages enabled for private)
- Verify branch and folder settings

### Netlify Build Failed
- Ensure `index.html` is in root directory
- Check deploy logs for specific errors

### CORS Issues
- If using a custom backend, ensure CORS is properly configured
- Add appropriate CORS headers on your server

### Messages Not Persisting
- Check browser console for errors
- Verify storage API is available
- Consider implementing backend storage for production

---

## Performance Optimization

### For All Deployments

1. **Enable Compression**
   - Most hosting providers enable gzip automatically
   - Manually enable in Apache/Nginx if self-hosting

2. **CDN Configuration**
   - GitHub Pages, Netlify, and Vercel use CDNs by default
   - Consider Cloudflare for additional caching

3. **Caching Headers**
   ```nginx
   location ~* \.(html|css|js)$ {
       expires 1h;
       add_header Cache-Control "public, must-revalidate";
   }
   ```

---

## Security Considerations

- Always use HTTPS (automatic with GitHub Pages, Netlify, Vercel)
- Consider adding Content Security Policy headers
- Implement rate limiting if using custom backend
- Regular security updates for your server

---

## Getting Help

- Check our [GitHub Issues](https://github.com/yourusername/anonymous-chat-app/issues)
- Review platform-specific documentation:
  - [GitHub Pages Docs](https://docs.github.com/en/pages)
  - [Netlify Docs](https://docs.netlify.com)
  - [Vercel Docs](https://vercel.com/docs)
  - [Firebase Docs](https://firebase.google.com/docs/hosting)

Happy deploying! 🚀
