# Quick Start Guide

Get your Anonymous Chat app running in 60 seconds!

## Method 1: Direct Use (Simplest)

1. Download `index.html`
2. Double-click to open in your browser
3. Done! Share the link that appears

## Method 2: GitHub Pages (Recommended for sharing)

### One-Time Setup (2 minutes)

1. **Fork this repository**
   - Click the "Fork" button at the top right
   - Wait for GitHub to create your copy

2. **Enable GitHub Pages**
   - Go to your fork's Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` / `/root`
   - Click Save

3. **Wait 2-3 minutes**
   - GitHub builds your site
   - You'll see a URL like: `https://yourusername.github.io/anonymous-chat-app/`

4. **Visit your live app!**
   - Click the URL in Settings → Pages
   - Share this URL with anyone

### Making Changes

```bash
# Clone your fork
git clone https://github.com/yourusername/anonymous-chat-app.git

# Make changes to index.html
# Then commit and push
git add .
git commit -m "Update chat app"
git push origin main

# Your changes go live automatically in 1-2 minutes!
```

## Method 3: Other Hosting

### Netlify (Drag & Drop)
1. Go to [netlify.com](https://netlify.com)
2. Drag the folder into the deploy area
3. Get instant URL!

### Vercel
1. Go to [vercel.com](https://vercel.com)
2. Import your GitHub repo
3. Click Deploy!

### Your Own Server
Just upload `index.html` to any web server!

## Common Issues

**Q: The page is blank**  
A: Make sure you're opening the file in a modern browser (Chrome, Firefox, Safari, Edge)

**Q: Messages aren't saving**  
A: This app requires the Claude.ai storage API. For production use, you'll need to implement backend storage.

**Q: Can't access my chat**  
A: Make sure you're using the exact URL with `?chat=` parameter

**Q: GitHub Pages shows 404**  
A: Wait 2-3 minutes after enabling Pages. Check Settings → Pages for deployment status.

## Next Steps

- Read the [full README](README.md) for features and customization
- Check [CONTRIBUTING.md](CONTRIBUTING.md) to add features
- Star the repo if you find it useful! ⭐

## Need Help?

Open an issue on GitHub with:
- What you tried
- What happened
- Your browser version
- Screenshots if relevant

Happy chatting! 💬
